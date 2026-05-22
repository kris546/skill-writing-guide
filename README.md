# Skill Writing Guide

> Stop writing prompts that ask AI to "act like an expert".  
> Start writing skills that make AI execute reliably.

`Skill Writing Guide` is a practical framework for writing high-quality Codex / Agent skills.

The core idea is simple:

```text
Good skill =
stable trigger
+ clear responsibility boundary
+ explicit inputs
+ explicit outputs
+ source-of-truth files
+ conflict priority
+ stop / confirmation points
+ optional scripts or references
```

## Why This Exists

Many agent instructions still start like this:

```text
You are a senior expert in...
```

That is usually not enough.

Modern AI is already capable. What it needs is not more theatrical roleplay, but sharper operating boundaries:

- What are you responsible for?
- What are you not responsible for?
- What files must you read first?
- What should the output look like?
- When must you stop and ask the user?
- Which file wins when rules conflict?

This repo turns that philosophy into a reusable skill, templates, and a review checklist.

## The Rule

First principle:

```text
It must run.
It must be recognized.
It must trigger reliably.
```

Second principle:

```text
Humans should understand it at a glance.
```

That means:

- Use English hyphen-case for the folder / technical ID.
- Use a clear human-facing name in `frontmatter`.
- Prefer a local-language title if that helps the user scan the skill list.

Example:

```text
folder: skill-writing-guide
frontmatter name: Skill写作指南
markdown title: # Skill写作指南
```

## Install

Copy the skill folder into your Codex skills directory:

```bash
cp -R skill-writing-guide ~/.codex/skills/
```

Then start a new Codex session and ask:

```text
用 Skill写作指南 帮我审查这个 skill
```

or:

```text
用 Skill写作指南 帮我写一个新的 skill
```

## What Is Included

```text
skill-writing-guide/
├── SKILL.md
├── templates/
│   └── SKILL.template.md
├── CHECKLIST.md
├── LICENSE
└── README.md
```

## Use It For

- Writing a new skill from scratch.
- Refactoring an old prompt-like skill into an executable workflow.
- Auditing whether a skill has clear boundaries.
- Removing vague roleplay from agent instructions.
- Designing skills that read source-of-truth files instead of duplicating rules everywhere.

## The Anti-Pattern

Avoid this:

```text
You are a world-class expert. Please analyze deeply.
```

Prefer this:

```text
You are responsible for X.
You are not responsible for Y.
Your output is Z.
Read A before doing anything.
If B conflicts with C, follow C.
Stop and ask the user when D happens.
```

## Quick Checklist

A good skill should answer:

- What triggers it?
- What does it own?
- What does it refuse or delegate?
- What does it read first?
- What does it produce?
- Where does it write?
- When does it stop?
- Which rule source wins in a conflict?

If it cannot answer these, it is probably still a prompt, not a skill.

## Philosophy

Skills are not costumes for AI.

They are operating contracts.

The best skill does not make the model sound smarter. It makes the work harder to mess up.
