# Agent Skills

These are some of my favourite agent skills. I wrote some for my own
workflow and borrowed others from people whose work I love. This is a snapshot
of what I like to use, not an exhaustive list or a claim that I wrote them all.

Use it as inspiration for your own collection. If a skill catches your eye,
browse its original repository for more from the author.

## Install and update

Use the [Vercel skills CLI](https://github.com/vercel-labs/skills) via
`npx skills` to install these skills. Let the CLI handle the agent directories
and symlinks rather than copying files or linking them by hand. You'll need
Git and Node.js 22.20 or later for the checkout workflow below.

### Install the collection on a new machine

Reuse your local checkout if you already have one. Otherwise, clone this repo
somewhere you want to keep it:

```sh
git clone https://github.com/jacobtomlinson/skills.git
cd skills
```

From the checkout root, preview the collection and install it globally:

```sh
npx skills add . --list
npx skills add . --global --agent codex claude-code openclaw --skill '*'
npx skills list --global
```

Keep only the agents you use in `--agent`. Review any existing skills with
the same names before confirming the install. If an agent was already running,
start a fresh session before checking that it sees the new skills.

### Install just a few skills

You can install directly from GitHub if you don't want a checkout. For
example, install `retro` and the `writing-for-agents` skill it calls:

```sh
npx skills add jacobtomlinson/skills --global --agent codex --skill retro writing-for-agents
```

Omit `--global` to install into the current project instead.

### Update an install made from a checkout

Run `git pull --ff-only` from the checkout, then rerun the same
`npx skills add .` command with your original scope, agents, and skill names.
The CLI links agents to its shared installed copy, not to the Git checkout;
pulling alone doesn't update the installed skills.

## Skills by source

### My skills

- [`brain-dump-blog-post`](skills/brain-dump-blog-post/) — Write a blog post by talking it through, then assemble it from your own words.
- [`forking`](skills/forking/) — Fork and clone GitHub repositories using the preferred GitHub Flow.
- [`issue-writer`](skills/issue-writer/) — Draft and revise concise, human-focused GitHub issues.

### [Matt Pocock’s skills](https://github.com/mattpocock/skills)

- [`domain-modeling`](skills/domain-modeling/) — Sharpen domain terminology and record decisions in a glossary and ADRs.
- [`grill-with-docs`](skills/grill-with-docs/) — Stress-test a design and capture the decisions. Install it alongside `grilling` and `domain-modeling`.
- [`grilling`](skills/grilling/) — Work through the decisions in a plan or design.
- [`handoff`](skills/handoff/) — Package the context another agent needs to pick up the work.
- [`retro`](skills/retro/) — Review a coding session and suggest what to improve for the next run.
- [`tdd`](skills/tdd/) — Build and fix software in test-first, red–green–refactor loops.
- [`to-tickets`](skills/to-tickets/) — Turn a plan into small, buildable tickets with explicit dependencies.
- [`wayfinder`](skills/wayfinder/) — Map a large effort as decision tickets and work through them one at a time.
- [`writing-for-agents`](skills/writing-for-agents/) — Write skills and instructions that agents can follow reliably.

Before using `to-tickets`, configure the target project’s tracker and triage
labels with Matt’s [setup skill](https://github.com/mattpocock/skills/blob/main/docs/engineering/setup-matt-pocock-skills.md).
`wayfinder` uses that tracker setup too, but falls back to local Markdown
if none is configured. For its research and prototype ticket types, install
the corresponding `research` and `prototype` skills from Matt’s repo.

### [Lauren Tan’s pstack plugin](https://github.com/cursor/plugins/tree/main/pstack)

- [`unslop`](skills/unslop/) — Edit prose to remove AI-writing tells without changing the meaning.

My skills are [MIT-licensed](LICENSE). For a copied skill, its `SKILL.md`
links to the exact upstream file and licence. The original licence and notices
stay with each copied skill.
