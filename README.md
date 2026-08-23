# clear-technical-writing

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that calibrates Claude's technical prose for an informed non-specialist — a competent technical reader who sits one step outside the subfield.

## The problem

Ask a model to write about technical work and it tends to land in one of two bad places.

It writes **down** to the reader: analogies replacing mechanisms, no numbers, "in simple terms" as a preamble. A specialist skims it and learns nothing, and an outsider learns only that something vaguely impressive happened.

Or it writes **past** them: five undefined terms in one sentence, abstraction chains, the methods-section register applied to a document nobody in that room is reading.

Both failures come from the same root cause — no explicit model of who is reading. This skill supplies one.

## The reader it targets

One person: technically trained, and unfamiliar with *this particular* subfield. A hydrologist reading about a segmentation model. An ML engineer reading about environmental flow regulation. A reviewer assigned your paper because nobody closer was available.

They know what a model, a dataset, and a confounder are. They don't know your acronyms. They will not look anything up — they will either follow you or stop.

## What it does

**Triages jargon instead of purging it.** Terms sort into three buckets: load-bearing (keep, gloss once in ten words or fewer, then use freely), substitutable (swap for the plain word), and decorative (delete). Stripping *all* technical vocabulary is the most common way this writing goes wrong — a precise word gets traded for a vague paragraph, and the domain reader ends up worse served than the outsider.

**Treats abstraction, not detail, as the thing that loses readers.** Technical readers rarely drop out because content is too specific. They drop out when it's described at a level of generality where they can't picture what is happening. The skill enforces concrete-before-general, and states plainly that clear is not the same as short.

**Keeps the numbers.** Actual figures are what separate this register from popular science. Cut derivations, not results.

**Ships a calibration ladder.** The same content written three ways — too lay, target, too dense — with commentary on why each fails or works. Examples teach calibration better than rules do.

**Gives a diagnostic pass.** Named signals for having drifted in either direction, and a six-question self-check before delivering.

## Installation

**Claude.ai / Claude Desktop** — download `clear-technical-writing.skill` from the [releases](../../releases) and use the Save skill button, or upload it in Settings → Capabilities → Skills.

**Claude Code** — drop the folder into your skills directory:

```bash
git clone https://github.com/<you>/clear-technical-writing.git ~/.claude/skills/clear-technical-writing
```

**Any other agent harness** — the skill is a single `SKILL.md` with YAML frontmatter and no dependencies. Point your loader at it.

## When it triggers

Reports, write-ups, summaries, READMEs, abstracts, proposals, methods sections, project descriptions — and any request phrased as wanting something "clear," "readable," "accessible," or "not dumbed down." It also fires when editing existing technical text for clarity.

It deliberately does *not* apply to code comments, to expert-to-expert artifacts you've asked to keep dense, or to genuinely lay audiences. If you name a different audience, the skill defers to you.

## License

MIT
