# what-my-local-gpu-learned

**I wanted to learn how to make video on my own laptop's GPU. A few weeks later, it makes short videos on its
own every night while I sleep. These are the lessons, written as skills an AI coding agent can use.**

## How it started

It was meant to be a small experiment. One Apple Silicon laptop, no cloud rendering, open-weights models only:
could it turn a new research paper into a one-minute vertical video? An image model running through MLX would
draw the pictures, a local text-to-speech model would read the script, and ffmpeg and Pillow would stitch it all
together.

The first video took an evening. That was the easy part.

Then I put it on a schedule. Every night the laptop wakes up, reads the day's papers, picks the stories, writes
the scripts, draws about a dozen pictures per video (~73 seconds each), records the voice, renders three videos
for YouTube Shorts, and sends them to my phone for approval. That is when the real lessons started:

- a source that times out every other night, each time for a different reason;
- an image model that draws a star as a galaxy, and one planet wrong 34 times out of 34;
- a review step that threw away every picture in a scene and crashed the render;
- a picker that chose the same discovery twice, from two different papers;
- an approval bot that sent the old version of a video I had already fixed;
- view counts so small that every "trend" was noise.

Each failure became a rule. The rules became these skills.

## The skills

Each one says what to check and why. Every rule comes with the failure behind it, so you can decide whether it
applies to your setup.

| Skill | Reach for it when |
|---|---|
| [`local-gpu-media-generation`](skills/local-gpu-media-generation/SKILL.md) | You generate images, voice and video on a local GPU (Apple Silicon/MLX or similar) instead of a cloud API |
| [`nightly-run-triage`](skills/nightly-run-triage/SKILL.md) | A scheduled run failed, or keeps failing "every other night" |
| [`generated-image-fact-check`](skills/generated-image-fact-check/SKILL.md) | AI images illustrate something factual: science, news, education |
| [`small-sample-analytics`](skills/small-sample-analytics/SKILL.md) | Someone asks "how is the channel doing?" while the numbers are still small |
| [`topic-dedup`](skills/topic-dedup/SKILL.md) | A feed-driven generator keeps covering the same story twice |

They work with AI coding agents that read `SKILL.md` files (Claude Code, OpenCode, Codex and others). They are
plain Markdown, so a person can read them too.

## What this is not

Field notes from one laptop and one small channel, not advice from a media company. The numbers are real but come
from a single machine. Nothing here is a library: there is no code to import, only small sketches to adapt,
because every pipeline is wired differently.

## Install

Each skill is a folder with a `SKILL.md` (YAML front matter with `name` and `description`, then Markdown).

- **Claude Code**: copy a skill folder into `.claude/skills/` (one project) or `~/.claude/skills/` (all projects).
- **Other agents**: put it in your tool's skills folder. If your agent has no skills feature, paste the body into
  its instructions file (`AGENTS.md` or similar).

## License

[MIT](LICENSE)
