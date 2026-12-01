# Agent Skills

Reusable agent skills installable with the
[`skills`](https://www.npmjs.com/package/skills) CLI.

## Install

List the skills available in this repository:

```bash
npx skills add jacobtomlinson/skills --list
```

Install a specific skill:

```bash
npx skills add jacobtomlinson/skills --skill issue-writer
```

Add `--global` to make an installed skill available across projects.

## Skills

- [`domain-modeling`](skills/domain-modeling/) — Sharpen domain terminology and record decisions in a glossary and ADRs.
- [`forking`](skills/forking/) — Fork and clone GitHub repositories using the preferred GitHub Flow.
- [`grill-with-docs`](skills/grill-with-docs/) — Stress-test a design and capture the decisions. Install it alongside `grilling` and `domain-modeling`.
- [`grilling`](skills/grilling/) — Work through the decisions in a plan or design.
- [`handoff`](skills/handoff/) — Package the context another agent needs to pick up the work.
- [`issue-writer`](skills/issue-writer/) — Draft and revise concise, human-focused GitHub issues.
- [`tdd`](skills/tdd/) — Build and fix software in test-first, red–green–refactor loops.
- [`unslop`](skills/unslop/) — Edit prose to remove AI-writing tells without changing the meaning.
- [`writing-for-agents`](skills/writing-for-agents/) — Write skills and instructions that agents can follow reliably.

Each skill lives in `skills/<skill-name>/` and contains a `SKILL.md` file with
the required `name` and `description` frontmatter.
