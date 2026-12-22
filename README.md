# marad/skills

Personal Claude Code skills.

## Skills

- **`excavate/`** — Top-down, layer-by-layer feature development. Annotated module diagram → signatures-only stubs → signature-fit review → tests → bodies. Cold-context subagents enforce independence between design and verification.
- **`chisel/`** — Lightweight cousin of excavate for changes that fit in 1–3 files. Same discipline (no silent load-bearing decisions, contracts before bodies, tests before bodies, self-review), no formal artifacts.
- **`block-architecture/`** — How to structure a program in any stack: blocks that talk only through facades, dependencies that point down, business logic without side effects and tests that run on fakes. Agents pick it up when they start a new program or work in a repo with a `BLOCKS.md` map.
- **`elicit/`** — Conversational information gathering. When the agent needs several pieces of information from the user, it discusses them one topic at a time — each opened with a card that shows the problem on a concrete scenario (visual when the host renders HTML) plus the agent's opinion, free-form exchange, agent proposes closing but only the user closes a topic — instead of dumping a list of questions.
- **`review-until-clean/`** — Thin wrapper that runs `/loop /code-review --fix` until there are no material findings left in the diff. Saves re-typing the command.
- **`qa-loop/`** — Adversarial manual QA looped until clean. Each round a fresh tester subagent runs the change through its real interface (or a throwaway harness), tries to break it and hunts regressions; the author fixes every bug the tester reproduced.
- **`prune-comments/`** — Prunes the comments an agent left behind in a change: paraphrase of the code, cross-references, ticket numbers, positional narration. Runs on the branch before review, on the comment lines that branch added.
- **`grilling/`** — Alias for `grill-docs`, so skills that call `grilling` (e.g. Matt Pocock's `wayfinder`) get `grill-docs` instead.

## Third-party skills

Skills copied from other people's repos, kept here for convenience. Credit and licence belong to the original authors.

- **`bro/`** — Restate the last message in plain language, no jargon. By [Dillon Mulroy](https://github.com/dmmulroy), from [dmmulroy/skills](https://github.com/dmmulroy/skills/blob/main/bro/SKILL.md) (MIT).
- **`grill-docs/`** — Relentless one-question-at-a-time design interview; each question opens with a visual card (via `elicit`), ADRs and glossary written as decisions land (via `domain-modeling`). Adapted from `grilling` and `grill-with-docs` by [Matt Pocock](https://github.com/mattpocock), [mattpocock/skills](https://github.com/mattpocock/skills) (MIT; see `grill-docs/LICENSE`).
- **`herdr/`** — Control Herdr panes, workspaces, commands, and coding agents. Official [Herdr skill, v0.7.5](https://github.com/herdrdev/herdr/blob/v0.7.5/SKILL.md), matching the installed CLI release (AGPL-3.0-or-later; see `herdr/LICENSE`).

## Install

### With the `skills` CLI

```bash
npx skills@latest add marad/skills
```

[vercel-labs/skills](https://github.com/vercel-labs/skills) asks which skills and which
agents (Claude Code, Codex, Cursor and ~75 others), then installs them. Later:
`npx skills update` / `npx skills remove <name>`.

### From a clone

Clone and run the install script. It symlinks every skill in this repo into
`~/.claude/skills/`, skipping names that are already taken by something else:

```bash
git clone https://github.com/marad/skills ~/dev-personal/skills
~/dev-personal/skills/install.sh
```

Skills are discovered on the next Claude Code session.
