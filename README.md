# Agent Skills

These are some of my favourite agent skills. I wrote some for my own
workflow and borrowed others from people whose work I love. This is a snapshot
of what I like to use, not an exhaustive list or a claim that I wrote them all.

Use it as inspiration for your own collection. If a skill catches your eye,
browse its original repository for more from the author.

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

## Skills by source

### My skills

- [`forking`](skills/forking/) — Fork and clone GitHub repositories using the preferred GitHub Flow.
- [`issue-writer`](skills/issue-writer/) — Draft and revise concise, human-focused GitHub issues.

### [Matt Pocock’s skills](https://github.com/mattpocock/skills)

- [`domain-modeling`](skills/domain-modeling/) — Sharpen domain terminology and record decisions in a glossary and ADRs.
- [`grill-with-docs`](skills/grill-with-docs/) — Stress-test a design and capture the decisions. Install it alongside `grilling` and `domain-modeling`.
- [`grilling`](skills/grilling/) — Work through the decisions in a plan or design.
- [`handoff`](skills/handoff/) — Package the context another agent needs to pick up the work.
- [`retro`](skills/retro/) — Review a coding session and suggest what to improve for the next run.
- [`tdd`](skills/tdd/) — Build and fix software in test-first, red–green–refactor loops.
- [`writing-for-agents`](skills/writing-for-agents/) — Write skills and instructions that agents can follow reliably.

### [Lauren Tan’s pstack plugin](https://github.com/cursor/plugins/tree/main/pstack)

- [`unslop`](skills/unslop/) — Edit prose to remove AI-writing tells without changing the meaning.

My skills are [MIT-licensed](LICENSE). For a copied skill, its `SKILL.md`
links to the exact upstream file and licence. The original licence and notices
stay with each copied skill.
