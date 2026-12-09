---
name: handoff
description: "Write a copy-paste prompt that hands the current conversation or a task to a fresh agent session, so it can investigate, discuss or continue the work."
argument-hint: "What will the next session be used for?"
author: Matt Pocock
upstream: https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/skills/productivity/handoff/SKILL.md
license: MIT
license-url: https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/LICENSE
---

# Handoff

Summarise the current conversation (or a named task) as a standalone prompt the
user pastes into a new agent session. The prompt is the deliverable: return it
in the reply, ready to copy. Do not save it to a file, the workspace or a temp
directory, and do not try to put it on a clipboard.

Use when the user asks for `handoff`, `handoff <task>`, "write a handoff",
"delegate this", "summarise this for a new session", or wants a prompt for
another agent.

If the user passed arguments, treat them as what the next session will focus
on, and tailor the prompt to that.

## Workflow

1. Identify the task and its mode (investigation, discussion or execution) from
   the user's words. If they give only a short label, infer it from the
   conversation, repo, branch, linked issue/PR and nearby context.
2. Gather just enough context to orient a fresh agent: repo, issue/PR/branch,
   modules involved, constraints, symptoms, decisions so far. Don't do the
   receiving agent's work or settle open technical questions for it.
3. Write the prompt using the template below.
4. Reply with one short line naming the task, then the full prompt in a single
   fenced `text` block, so the copy button grabs all of it and nothing else.
   Nothing after the block except, at most, one line of caveats (e.g. "two
   assumptions in the prompt are unverified").

## What the prompt must do

- **Keep the mode.** An execution handoff continues the work; it must not
  reset the task to a proposal.
- **Carry authority, don't grant it.** State what the user has already
  approved and its limits. By default tell the agent not to push, merge,
  close or label issues/PRs, or post public comments unless the handoff
  says it may.
- **Keep what's settled.** List accepted decisions and completed work so the
  agent doesn't redo them or reopen them without new evidence.
- **Link, don't copy.** Don't repeat what's already in specs, plans, ADRs,
  issues, PRs, commits or diffs. Point to them by URL, PR/issue number, branch
  or commit instead.
- **Use portable references.** The agent may start in a different directory or
  on a different machine. Name things by repo `owner/name`, issue/PR URL, branch,
  package, module, public symbol, command, config key, exact error text or
  docs title. Avoid filesystem paths unless the user asks for them.
- **Ask for live checks.** Tell the agent to re-check repo, GitHub and CI state
  and any unverified assumptions, scaled to how uncertain they are.
- **Suggest skills.** Name the skills the agent should load (e.g. `forking`,
  `making-a-pr`, repo `.agents/skills/`), and say why for each.
- **Redact.** No API keys, tokens, passwords or personal data.
- **Stay small.** Give a fresh agent enough to start in the right place.
  Don't paste the whole conversation.

## Template

Adapt the sections to the mode; drop any that would be empty.

```text
<Investigate | Discuss | Continue>: <short task title>

Context:
- <repo / product, and what triggered this>
- <current state: branch, issue/PR URLs, commits>
- <constraints and ownership boundaries>
- <already authorised, decided and done; what's left>

Start by:
- Finding the repo and reading its agent/contributing instructions.
- Loading these skills: <skill — why>, ...
- Checking the live state of <issue/PR/branch/CI>, and verifying <specific unverified assumptions>.
- Flagging stale assumptions or anything that should stop the work.

Task:
- <next step(s)>
- <expected behaviour or decision criteria>
- Not in scope: <non-goals>
- Done when: <completion condition>; stop and report if <stop conditions>.

Validation:
- <tests/checks/evidence expected>; <what's not required>

Report:
- <findings + recommendation | result or precise blocker, with the proof run>
- Do not push, merge, close or label issues/PRs, or comment publicly unless this prompt says so.
```

## Quality bar

- No invented facts. Only call something verified if you checked it.
- No path leaks. Rewrite any path as a symbol, module, command, URL or search term.
- A fresh agent can carry on in the right mode without inventing authority or
  losing authority it already has.

## Credits

Based on Matt Pocock's `handoff` skill
(https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/skills/productivity/handoff/SKILL.md,
MIT, see `LICENSE`), merged with the `handoff` skill from OpenClaw's agent skills
(https://github.com/openclaw/agent-skills/blob/69a4ac55b1edb3414b00cdab75d26bcef6b2340e/skills/handoff/SKILL.md,
MIT, see `LICENSE.openclaw`).
