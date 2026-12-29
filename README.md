![Quota Saver](assets/banner.png)

# Quota Saver 🛟

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/ramzivicdz/quota-saver)](https://github.com/ramzivicdz/quota-saver/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/ramzivicdz/quota-saver)](https://github.com/ramzivicdz/quota-saver/commits/main)

**⬇️ [Download Quota Saver (zip, latest release)](https://github.com/ramzivicdz/quota-saver/releases/latest)** — no code to touch. Unzip, copy the folder into your agent's skills, done.

**Your AI coding agent eats your quota in 2 hours? This skill finds why — with numbers — and fixes it, without deleting anything.**

Works with any agent tool (Claude Code, Antigravity, Cursor, Codex,
Windsurf, Copilot…) and any project type: web apps, games, video,
data, docs, automation. Everyone's quota leak is different; this skill
audits the complete map before touching anything.

## The complete map it audits

- **Model choice** — biggest model for everything, high-effort modes,
  parallel sub-agents/swarms, retry loops
- **Conversation shape** — marathon threads, stale resumes, parallel
  projects, giant pastes
- **Startup base** — system prompt, tool definitions, MCP servers with
  hundreds of unused tools, plugin/skill packs, customization budgets,
  bloated global rules
- **Project context** — whole-repo reads, generated/vendored/media
  folders, missing ignore rules, repeated PDF/image feeding
- **Tool output bloat** — thousand-line logs, full-file reads, re-reads
- **Automations** — duplicated or over-frequent scheduled tasks on the
  big model, publish-without-a-gate
- **Workflow habits** — wholesale test loops, full rewrites vs diffs,
  premium features where a plain answer suffices

![Demo](assets/demo.gif)

![Before / after](assets/before-after.png)

![How it works](assets/how-it-works.png)

## What it installs

1. **Model-by-task rule** — the agent classifies every task (LIGHT vs BIG
   JOB) and asks *you* to switch models before starting. You stay chef.
2. **Fresh-conversation discipline** — state file + restart proposed at 100k
   context, mandatory at 150k, instead of 300k-token threads.
3. **Reversible cleanup** — disable plugin packs, shelve unused skills,
   connectors off by default with activate/deactivate reminders.
   **Nothing is deleted, ever.**
4. **Rules & context diet** — condensed rules with verified archives,
   ignore rules for noise folders, targeted reads.
5. **Automation hygiene** — deduplicated, lowest useful frequency,
   light model, human gate before publishing.
6. **Verification** — before/after numbers, including honest
   "this gained nothing" when a tool caps its lists.

## Is it safe? What it does NOT do

Quota Saver is plain Markdown rules and prompts — no executable, no
installer, no account, no API key, nothing sent anywhere.

- **Audit first, read-only.** It measures and reports before touching
  anything. You validate each step.
- **Nothing is deleted, ever.** Disable, archive, move to an `-off`
  folder. Every change is reversible in under a minute.
- **You stay the model chef.** The agent classifies each task and asks
  you to switch models; it never silently burns the big model.
- **Honest numbers.** Measured facts are separated from estimates,
  including "this cleanup gained nothing" when that is the truth.
- Found a bug or a quota leak it missed?
  [Open an Issue](https://github.com/ramzivicdz/quota-saver/issues) —
  answered and closed in the open.

## Install

### Easiest: download the zip (no code)

1. Go to **[Releases → Latest](https://github.com/ramzivicdz/quota-saver/releases/latest)**
2. In **Assets**, download `quota-saver.zip` (not the source code zip)
3. Unzip it, then copy the `quota-saver/` folder as below for your tool

### Or let your AI install it

Give your agent this repository link and say:
*"Install this skill for me: read the README first, explain what you
will copy where, then install it. Audit read-only first, delete
nothing."*

### Claude Code
Copy `quota-saver/` into `~/.claude/skills/`, then ask:
*"Use quota-saver: audit my token consumption, read-only."*

### Antigravity
Copy the folder into your global skills (`~/.gemini/skills/`), or paste
the audit prompt from `references/audit-prompts.md`.

### Cursor / Codex / Windsurf / other agents
Paste the generic audit prompt from `references/audit-prompts.md`, then
install the rules from `templates/` into your global instructions.

## Files

- `SKILL.md` — the skill: full consumer map, workflow, principles
- `references/audit-prompts.md` — copy-paste audits (Claude, Antigravity,
  generic) + post-cleanup verification prompt
- `references/checklist.md` — one-page quota hygiene checklist
- `templates/model-by-task-rule.md` — permanent model-switch rule
- `templates/connector-rule.md` — plugin/connector on/off discipline, both ways
- `templates/install-and-cache-rule.md` — install a la carte + cache cleanup with permission
- `templates/STATE.md` — state-file template for fresh conversations

## License

MIT — use it, fork it, share it, even in commercial projects (keep the
license notice; no warranty). If it saves your quota, star the repo ⭐
and tell us your before/after numbers in an Issue.
