---
name: nightly-run-triage
description: Use when an unattended scheduled job (nightly content run, cron/launchd/systemd pipeline) failed, or fails repeatedly at different points. Finds the real failing host/module, fixes it so the same class of failure cannot stop the run again, re-runs, and verifies the output.
---

# Nightly run triage

Unattended pipelines fail for boring reasons: a source answers slowly, an API rate-limits, a model returns
something odd. The aim is not to fix tonight's error. It is to make sure **one optional thing can never cost the
whole night again**.

## 1. Find the real cause, not the last line

The alert usually carries the last exception line (`TimeoutError: The read operation timed out`). That line names
neither the service nor the caller. Before changing anything:

```bash
grep -n -B40 "Error" logs/<date>.log | grep -E 'File ".*/<your_pkg>/|host=|Error' | tail -20
```

Write down three things: the **host** (which external service), the **module/function** in your code that called it,
and whether the failure is **transient** (timeout, 429, 5xx, usage limit) or a **bug** (IndexError,
ZeroDivisionError on an edge case).

Before blaming the newest commit, check whether its code is on the stack at all. In our case an alert came the
night after a change to topic selection, but the crash was in image review and rendering, which that change never
touched.

## 2. Classify every external call: required or optional

Make a list of every network call the run makes. In a typical content pipeline:

| Call | Required? | Safe fallback when it fails |
|---|---|---|
| Source listing (papers, feeds) | yes | retry with backoff; skip a failing category |
| Licence/metadata lookup | no | treat as "unknown" and take the conservative path (e.g. "figures not reusable") |
| Trending headlines (HN, news RSS) | no | skip the trending item tonight |
| Stock/archival image search | no | fall back to a generated image |
| LLM calls | yes | retry; fall back to a second account/model on usage limits |

The rule: **an optional source retries, then degrades; it never raises.** A required source retries with backoff
and raises only after that.

```python
def get_optional(url, tries=3, **kw):
    for i in range(tries):
        try:
            r = requests.get(url, timeout=30, **kw)
            if r.status_code == 200:
                return r
            log(f"{url[:60]}: HTTP {r.status_code}")      # 429 is a normal answer, not an exception
        except requests.RequestException as e:
            log(f"{url[:60]}: {type(e).__name__}")
        time.sleep(5 * (i + 1))
    return None                                            # caller degrades
```

Note the trap: a 429 does not raise unless you call `raise_for_status()`. Code that regex-parses `r.text` silently
treats a rate-limit page as "no data". Decide on purpose which one you want.

## 3. Isolate items from each other

If the run produces N items (videos, posts), one item's failure must not cost the others:

```python
failed = []
for item in picks:
    try:
        produce(item)
    except Exception as e:
        traceback.print_exc()
        failed.append(f"{item.id}: {type(e).__name__}: {str(e)[:120]}")
if failed:
    print("ItemFailedError: " + " | ".join(failed))   # one clear last line for the alert
    sys.exit(1)
```

## 4. Retry the whole run once, automatically

If the steps are resumable (each item's script, images and audio are cached on disk, and a re-run skips what
exists), most transient failures fix themselves 20 minutes later. Let the scheduler do it before a human gets
woken up:

```zsh
produce() { run_pipeline >> "$LOG" 2>&1; }
retry()   { echo "=== auto-retry in 20 min ===" >> "$LOG"; sleep 1200; produce; }
if ! produce && ! retry; then
  send_alert "$(grep -E '^[A-Za-z_.]*(Error|Exception)' "$LOG" | tail -1)"
fi
```

In our log over 15 nights, 7 runs stopped. 5 of the 7 were transient, and each later manual re-run succeeded. An
automatic retry would have handled most of them without anyone noticing.

If you edit the scheduler script while a run is executing, write the new file and `mv` it into place. Shells read
scripts incrementally, so editing the file in place can corrupt the running job.

## 5. Re-run and verify the output, not the exit code

After the fix, re-run the day in the background, then check the outputs themselves: every expected item has its
final file, and the downstream step (approval queue, upload) picked it up. Also count the items. "Exit 0 but 2 of 3
items" is a separate bug. Ours: the source listing overlapped previous days, already-made items filled the top-k
ranking, and only one new item passed the threshold. See the `topic-dedup` skill.

Mind trivial non-zero exits. A script whose last line is `[ "$(date +%u)" = 1 ] && weekly_report` returns 1 on every
day but Monday.

## 6. Write it down

Add a dated entry to your decisions log: the symptom, the host and module, the fix, and which class of failure it
now covers. The next agent will need it when the run "fails every other night" again: from the dates you can tell
whether this is one bug or a whack-a-mole pattern that needs a structural fix (sections 2–4).
