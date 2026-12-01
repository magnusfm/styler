# Styler

Styler is a user-invoked Codex skill for developing and comparing design directions for websites and software interfaces. It grounds each direction in what the audience needs to do, understand, or remember.

## Install

Clone this repository into your Codex user skills directory.

```sh
git clone https://github.com/magnusfm/styler.git ~/.agents/skills/styler
```

Open a Codex chat and invoke the skill with a design brief, for example:

> $styler I want a portfolio concept page to showcase my UX/UI work.

## Workflow

For a new surface or major redesign, Styler recommends an archetype and proposes three design directions. Your first approval starts the browser prototype. After you pick or combine options, your final approval starts the design handoff. The handoff captures the approved direction, asset requirements, and observable acceptance criteria.

Scoped edits and reviews follow shorter workflows. Styler can use the separate `prototype` skill when available and includes a self-contained prototype guide.

Read the [skill instructions](SKILL.md) or try the [evaluation pilots](evaluation/pilots.md).
