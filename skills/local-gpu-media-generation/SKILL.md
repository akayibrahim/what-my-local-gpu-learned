---
name: local-gpu-media-generation
description: Use when building or running image/voice/video generation on a local GPU (Apple Silicon with MLX, or a desktop GPU) instead of cloud APIs - choosing and sizing models, batching generation, scheduling unattended runs, sharing the GPU with other work, and deciding what the model should not draw at all.
---

# Generating short videos on a local GPU

This setup made a vertical 30–45 s explainer video entirely on one laptop: images, voice, captions, sound and encode.
Cloud is used only for the language model that writes and reviews. The numbers below come from that machine. Treat
them as orders of magnitude, not benchmarks.

## Reference setup and real numbers

| Stage | Tool (all local) | Measured |
|---|---|---|
| Images | Z-Image-Turbo via **mflux** (MLX), 8 steps, 720×1280 | **~73 s per image** on an M4 Pro / 48 GB (mean of 334 images) |
| Voice | **Kokoro** TTS (82M), word timestamps | seconds per video; free |
| Compose | Pillow frames → raw pipe → **ffmpeg** libx264, CRF 18, 1080×1920, 30 fps | a few minutes per video, CPU |
| One night | 3 videos ≈ 9 shots each, plus regenerations after review | **~45–50 min** |

Generation time is dominated by images. Plan the shot count from it: 9 shots × 73 s ≈ 11 min per video before any
rejections, and every review round that rejects 3 shots adds ~4 min.

## Choosing and sizing the image model

- **Check the licence first.** A video that might ever be monetised needs a model whose weights allow commercial
  use, such as Apache-2.0. Read the actual model card; "open weights" does not mean commercial use is allowed.
- **Use a quantised build.** The 8-bit community build of the image model needed ~11 GB instead of ~33 GB at full
  precision, and its output was good enough for phone-sized video (we did not run a side-by-side comparison). That is the difference between "runs alongside
  everything else" and "the machine swaps".
- **Generate small, upscale in the composer.** Generating at 720×1280 and scaling to 1080×1920 while compositing
  was fine for phone viewing, with Ken Burns motion and captions on top. Native 1080×1920 has 2.25× the pixels;
  expect generation time to grow at least that much.
- **Few-step "turbo" models** (8 steps) are what make a nightly batch practical on a laptop.

## Running generation

- **Load the model once per batch.** A worker reads a jobs file (`[{"prompt", "out", "seed", "w", "h"}]`), loads the
  model once and writes each image. Loading per image adds a large fixed cost every time.
- **Skip jobs whose output already exists.** Then a crashed or interrupted run resumes where it stopped, which makes
  the automatic retry in the `nightly-run-triage` skill cheap.
- **Fix seeds per shot** (e.g. `100 + scene*10 + shot`, and a different base for each regeneration round) so a
  re-run reproduces the same image unless the prompt changed.
- **Isolate the generator's dependencies.** Run the image worker from its own tool environment (here a `uv tool`
  install of mflux) and call it as a subprocess. The ML stack's pinned versions then never fight the pipeline's.
- **Run the composer on CPU in parallel.** ffmpeg encoding doesn't need the GPU. Pipe raw RGB frames into ffmpeg's
  stdin and skip writing PNG sequences.

## Unattended runs on a laptop

- **Run GPU work only on AC power.** Before starting, poll `pmset -g ps` for "AC Power". Wait up to a few hours,
  then skip that night's production with a notice, but still run the cheap steps such as publishing. An hour of
  image generation on battery is a quick way to wake up to a dead laptop.
- **Keep the machine awake** for the run (`caffeinate -i <command>`). launchd runs a missed calendar job when the
  machine wakes. To guarantee a fixed time, schedule a wake, e.g. `pmset repeat wakeorpoweron`.
- **macOS privacy (TCC) blocks background jobs from ~/Documents, ~/Desktop and ~/Downloads.** A launchd job
  touching a repo there fails with "can't open file" errors that look unrelated. Options: move the repo, grant Full
  Disk Access, or the narrowest one: a tiny signed app that only execs your job scripts, granted just "Documents
  folder" access, set as the launchd program.
- **The GPU is shared with your other work.** Another project's model, a local LLM, or even a test runner can hold
  the GPU or memory and slow a batch several times over. Before blaming the pipeline, look:
  `ps -Ao pid,pcpu,etime,command -r | head`.
- **Shared cloud quotas too.** The writer/reviewer LLM may share a usage limit with your daytime work. Have the
  client parse the "resets at" time and sleep until then, or fall back to a second account, instead of failing.

## Don't make the model draw what it can't

Most quality problems came from asking the image model for things it cannot do reliably. Route those elsewhere:

| Content | The model's failure | Do instead |
|---|---|---|
| Text, screens, papers, UI | fake letters, every time | draw text/UI in code (chat bubbles, labels) |
| Numbers and comparisons | wrong counts, decorative nonsense | bar charts drawn in code from the source's numbers |
| Named planets, Moon, Sun | wrong in 34 of 34 tries for one planet | a small library of public-domain spacecraft photos, verified by eye |
| Orbits, diagrams | pretty and wrong | draw in code with real ratios |
| Metaphors and negations ("an empty chair", "no star") | literal or opposite images | describe a concrete, positive scene |
| A single star | often a spiral galaxy or a cartoon ★ | prompt for a point of light; review for it (see `generated-image-fact-check`) |

Leave the model the job it is good at: atmospheric, concrete scenes that illustrate a sentence without having to be
exact.

## Voice

- A local TTS with **word-level timestamps** gives word-synced captions for free. That matters for short-form, where
  many people watch with the sound off.
- Speed ~1.1× and short pauses between scenes suited short-form. Store scene boundaries next to the audio so the
  renderer can time shots to the narration.
- Keep one voice per language in a table. Adding a language is then mostly a config change.
- Hosted voices sound better. Switch only if retention data says the voice is the weak point, not on taste.
