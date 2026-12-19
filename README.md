# Gaming Channel Creator Skills

Two reusable instruction-based skills for a gaming entertainment channel across different
games, features, audiences, and creator voices.

| Cheat Channel Studio | Gaming Thumbnail Prompts |
| --- | --- |
| ![Cheat Channel Studio – workflow](docs/bilder/cheat-channel-studio.png) | ![Gaming Thumbnail Prompts – layout and prompt structure](docs/bilder/gaming-thumbnail-prompts.png) |

## What is in the package

- `cheat-channel-studio/` — long-form scripts, hook-focused Shorts, titles, footage-aware
  story development, and complete video packages.
- `gaming-thumbnail-prompts/` — an independently usable thumbnail concept and image-prompt
  maker. It keeps a supplied prompt's section structure while changing the visual idea for
  each video.
- `validation/` — realistic acceptance scenarios and the package validation report.

Each skill folder contains a `SKILL.md` entry point, reference files, optional brief
templates, and worked examples. The skills can be installed separately.

## Install and use

Copy either or both complete skill folders into the skills directory of your agent runtime.
The folder name is the skill name, and `SKILL.md` is the entry point. No global settings or
channel configuration are changed.

Example requests:

> Use $cheat-channel-studio in long-form mode. My game is [game], the feature is [feature],
> and these are my actual session notes: [notes]. Make an eight-minute hybrid script in my
> voice. My best clip is [clip].

> Use $cheat-channel-studio in short-form mode. Turn this clip into a 25-second Short. Give
> me different hook angles and one finished, spoken script. Do not invent reactions.

> Use $gaming-thumbnail-prompts. My video is about [specific event]. Use this title: [title].
> Keep the supplied prompt section structure. Explore three different concepts and finish the
> strongest prompt.

> Use $cheat-channel-studio for a complete package: title options, long-form script, one
> standalone Short, and thumbnail prompt. The video facts are [facts].

The brief templates in each skill's `assets/` folder are optional; a plain-language request
works. If no footage exists, the skills produce a clearly labeled production concept instead
of pretending a session happened.

## How the skills work

**Cheat Channel Studio** picks a story engine that fits the session — a breakthrough, an
escalating challenge, a rivalry, a discovery, a funny mistake, or a reversal. It separates
supplied facts, planned footage, and fiction; keeps spoken lines separate from production
notes; avoids invented quotes, player counts, outcomes, or guarantees; and checks the draft
for specificity, payoff, and speakable voice.

**Gaming Thumbnail Prompts** treats references as data, explores several genuinely different
concepts, then returns one copy-ready prompt in the requested structure (or several when
asked). It plans for 16:9 composition, readable text, mobile reduction checks, and honest
promises tied to the actual event. It never claims a generated image or predicted CTR when
none was produced or tested.

## Research and validation

The package was informed by public YouTube guidance on titles, thumbnails, audience
retention, and testing, plus publisher-hosted interview transcripts. Research dates, links,
and scope limits live in the relevant skill's `references/` folder. Raw third-party
transcripts, creator names, product names, and recognizable source scenes are not bundled.

See [`validation/package-report.md`](validation/package-report.md) for the review scope and
[`validation/behavior-checks.md`](validation/behavior-checks.md) for acceptance scenarios.
These are instruction-based skills, not a fine-tuned model; they support a creative process
but do not guarantee reach, retention, or virality.
