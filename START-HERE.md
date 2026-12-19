# Gaming Channel Creator Skills

Two reusable skills; three creative modes. Built for a cheating-focused gaming
entertainment channel across different games, features, audiences, and creator voices.

See [README.md](README.md) for previews, installation, examples, and scope.

## Contents

- `cheat-channel-studio/`: long-form scripts, Shorts, hooks, titles, footage-aware story
  development, and combined video packages.
- `gaming-thumbnail-prompts/`: independently usable thumbnail concept and image-prompt
  maker. Preserves a supplied prompt's section structure while changing the actual visual
  idea for each video.
- `validation/`: realistic acceptance scenarios and the package validation report.

## Use

Copy either or both complete skill folders into the skills directory of your agent runtime.
The folder name is the skill name, and `SKILL.md` is the entry point. The folders can be
installed independently. Nothing outside the chosen skills directory is changed.

Example requests:

> Use $cheat-channel-studio in long-form mode. My game is [game], the feature is [feature],
> and these are my actual session notes: [notes]. Make an eight-minute hybrid script in my
> voice. My best clip is [clip].

> Use $cheat-channel-studio in short-form mode. Turn this clip into a 25-second Short. Give
> me different hook angles and one finished, spoken script. Do not invent reactions.

> Use $gaming-thumbnail-prompts. My video is about [specific event]. Use this title: [title].
> Keep the supplied prompt section structure. Explore three different concepts and finish
> the strongest prompt.

> Use $cheat-channel-studio for a complete package: title options, long-form script, one
> standalone Short, and thumbnail prompt. The video facts are [facts].

The brief templates in each skill's `assets/` folder are optional. A plain-language request
works. If no footage exists, the skills produce a clearly labeled production concept instead
of pretending a session happened.

## What informed the package

The source material contains two long-form examples (one repeated exactly), a promotional
intro/outro, and a promotional anti-cheat Short. Their useful mechanisms are analyzed in
`cheat-channel-studio/references/source-analysis.md`. Raw transcripts, creator names,
product names, links, and recognizable source scenes are excluded from creative templates.
Public research citations retain attribution to their actual authors.

Research was checked on **2 November 2026**. The package includes YouTube guidance on titles
and thumbnails, audience retention, and testing, plus two original publisher-hosted
interview transcripts. Read the research references for scope and limitations.

These are instruction-based skills, not a newly trained model. They aim for strong, original
work; performance needs testing with your audience. No thumbnail images were attached, so
the visual benchmark comes from the written reference prompt. The prompt maker can analyze
image references when supplied later.
