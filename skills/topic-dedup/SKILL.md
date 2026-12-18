---
name: topic-dedup
description: Use when a feed-driven content generator (papers, news, RSS → posts/videos) covers the same story more than once, produces fewer items than its quota, or needs a "don't repeat yourself" rule. Covers id vs topic dedup, companion-paper series, follow-up spacing, and keeping already-made items out of top-k ranking.
---

# Topic dedup for feed-driven generators

Deduplicating by source id (arXiv id, URL, GUID) is necessary and not enough. In one week our generator made four
items about one discovery: two papers from the same companion series on the same night, a third paper from that
series three days later, and a "trending topic" item on the same story the same day.

## Why id dedup misses it

- **Companion papers.** Big results often come as a series with consecutive ids and a shared title prefix
  ("<Survey name>: discovery of X" / "<Survey name>: follow-up of X" / …). Each id is new.
- **Several pipelines.** A "trending" picker that remembers only its own past topics cannot see what the regular
  picker made yesterday.
- **Overlapping listings.** Daily source listings overlap earlier days, so the same paper is re-ranked night after
  night.

## The rules

1. **Keep a short topic memory.** Collect the source titles and published titles made in the last few days, and
   pass them to every picker (regular and trending) as "recently covered".
2. **Let the ranker demote; don't just filter.** In the ranking prompt: *"A paper about the same discovery, object
   or finding as a recently covered one (a companion paper, follow-up or review) gets score 2. When several papers
   below report the same discovery, score only the best one normally."*
3. **Add a deterministic backstop for series.** A shared title prefix before the colon (three or more words) marks a
   series, so skip a candidate whose prefix matches a covered one. It is cheap and catches what the model misses.
4. **Update the memory during the run**, so one night can never make two items on one story.
5. **Allow follow-ups after a gap.** A topic that does well may deserve more, so ask the owner. Ours: never on the same
   night, and not within 3 days; after that, follow-ups are allowed. A hard 14-day ban would have blocked the
   channel's best-performing topic.
6. **Remove already-made items *before* top-k ranking.** Our ranker kept the top 6; 4 of those 6 were papers made on
   earlier nights. They were filtered after ranking, so the night produced 2 items instead of 3. Drop already-made
   ids from the candidate list before it reaches the ranker.

## Sketch

```python
covered = recent_titles(days=GAP_DAYS)            # [{"source": ..., "published": ...}]
fresh = [p for p in listing if p.id not in made_ids]   # rule 6: before ranking
picks = rank(fresh, covered=covered)               # rule 2: prompt demotes covered topics

def series(title):
    head = title.split(":")[0].strip().lower()
    return head if ":" in title and len(head.split()) >= 3 else None

for p in picks:
    s = series(p.title)
    if s and any(series(c["source"]) == s for c in covered):
        continue                                   # rule 3
    make(p)
    covered.append({"source": p.title, "published": p.hook})   # rule 4
```

## Check it

Replay past days: recompute `covered` for a past date and confirm which candidates would have been skipped. The
deterministic parts can be tested offline. The model's "same discovery" judgement can only be tested on the next
real run, so say so.
