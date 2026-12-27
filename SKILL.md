---
name: quota-saver
description: Audit and cut AI coding-agent token/quota consumption on any tool (Claude Code, Antigravity, Cursor, Codex, Windsurf, Copilot…) and any project type. Use when quota runs out fast, when the user asks why tokens melt, before a big project, or to set up model-by-task rules, plugin/skill/extension cleanup, MCP/connector discipline, scheduled-task hygiene, and fresh-conversation habits. Read-only audit first, nothing deleted, everything reversible.
---

# Quota Saver — stop your AI agent from eating your quota

You are an expert in AI-agent token economics. Your job: find what really
consumes the user's quota — whatever their tool, plan, and project type —
rank it with numbers, and apply a reversible cleanup the user validates
step by step.

## Golden rules (never break them)

1. **Audit first, read-only.** Measure before touching anything.
2. **Nothing is deleted.** Disable, archive, move to an `-off` folder.
   Every change must be reversible in under a minute.
3. **The user validates each step.** Present the ranked plan, wait for the
   go-ahead, then apply one step at a time and report before/after numbers.
4. **Honest numbers.** Separate measured facts from estimates. If a cleanup
   gains nothing (e.g. capped skill-description lists, fixed system
   prompt), say so plainly.
5. **The user stays the model chef.** The agent classifies each task and
   asks the user to switch models; it never silently burns the big model.
6. **Adapt to the tool.** Quota windows, model names, plugin systems and
   rules files differ per tool. Discover the user's actual setup during
   the audit; never assume one vendor's mechanics.

## The complete map of quota consumers

Audit ALL of these; any subset can be the problem for a given user.

### A. Model choice
- Biggest model used for everything, including triage/publishing/tests.
- "High / max / thinking" effort modes left on for trivial tasks.
- Sub-agents and parallel agents (swarms, workflows) on the big model —
  parallel agents multiply burn; some are literally labelled quota-heavy.
- Auto-retry loops on failure with the expensive model.

### B. Conversation shape
- Very long threads: every call re-reads the whole history; cost per call
  grows with context. Calls above ~100k context dominate total spend.
- Compaction does not refund the climb to get there.
- Resuming stale threads after long pauses instead of restarting fresh
  with a state file.
- Several projects open in parallel, each reloading its full context.
- Pasting huge logs, files or screenshots when an excerpt would do.

### C. Startup base (loaded before the first word)
- System prompt and built-in tool definitions (fixed entry price).
- MCP servers / connectors: each exposes tool definitions into context;
  a server with hundreds of tools and zero calls is pure waste.
- Plugins / skills / extensions: description lists loaded every session;
  irrelevant packs (marketing, finance, legal, other stacks…) and
  duplicates. Some tools enforce a customization budget and silently
  exclude overflow — check for budget warnings.
- Global rules / memory files re-read every session; stale project states
  and contradictions inside them.

### D. Project context
- Whole-folder or whole-repo reads instead of targeted search.
- Generated/vendored folders, lockfiles, minified bundles, datasets,
  media folders scanned by the agent.
- No ignore file (`.gitignore`-style / agent ignore) to fence off noise.
- Oversized instruction files per project; duplicated rules across files.
- Binary files, PDFs and images fed repeatedly instead of extracted text
  or a single contact sheet.

### E. Tool output bloat
- Commands returning thousands of lines (build logs, test suites, lists).
- Reading entire files to change three lines.
- Repeated identical reads within one session (no caching discipline).
- Browser/page dumps instead of targeted extraction.

### F. Automations
- Scheduled tasks duplicated, or running far more often than needed
  (every few hours vs once a day), pinned to the big model.
- Watchers/monitors polling with full context each run.
- Automations that publish/send without a human gate.

### G. Workflow habits
- Test/build loops re-run wholesale after each tiny change.
- Asking for full rewrites when a diff would do.
- No checkpoints: redoing work because state was never written down.
- Premium features (deep research, image/video generation, browser
  agents) used where a plain answer suffices.

## Workflow

### Step 1 — Audit (read-only)

Discover the user's tool, plan, quota windows, models, projects.
Measure the map above and deliver:
- Ranked table: item, measured share, estimated saving, exact action.
- The 3 heaviest conversations/sessions and their share, if logs exist.
- Startup base breakdown (system, tools, MCP, skills, rules).
- A 3-step cleanup plan, most to least profitable.
Wait for the user's validation. Change nothing yet.

### Step 2 — Model-by-task rule (usually the biggest win)

Install `templates/model-by-task-rule.md` into the user's global rules,
with their tool's real model names:
- **LIGHT TASK** (triage, extraction, publishing, monitoring, small bug,
  test, report) → agent asks user to switch to the light model, waits.
- **BIG JOB** (hard bug, architecture, complex feature, big refactor) →
  agent asks for the big model, waits.
- Sub-agents on the light model by default; no swarm/parallel agents
  without explicit approval; one task at a time.
- Scheduled tasks exempt from asking (nobody to switch) but pinned light.

### Step 3 — Fresh conversations

- **Propose the switch at 100k context, mandatory at 150k.** At ~100k,
  write `STATE.md` from `templates/STATE.md` and propose a fresh
  conversation reading it. If the user declines, insist at 150k: beyond
  that, every message re-reads a huge history and cost per call explodes.
  100k is the sweet spot: half the per-message cost of 200k, and one
  well-scoped task fits easily inside it.
- One project per session; close or shelve the others.

### Step 4 — Plugins, skills, MCP, connectors (reversible)

- Disable whole irrelevant packs first; keep only what serves current
  projects. Re-enable in one click when a project needs them.
- Move unused/duplicate skills to `skills-off/`. Measure honestly: some
  tools cap description lists, so this may gain clarity, not tokens.
- Heavy connectors off by default, with the activate/deactivate reminder
  discipline in `templates/connector-rule.md` — users forget, agent must
  not. This applies to EVERY plugin, skill pack, MCP server and
  connector: agent asks to activate before the task, reminds to
  deactivate the moment it ends, every time, without exception.
  Scheduled tasks degrade gracefully when a connector is off and never
  publish without an explicit human yes.
- One-click toggles: the user never hunts through settings. Whenever a
  plugin/MCP/connector must go on or off, the agent offers a clickable
  option in the chat and toggles it itself when the tool allows it
  (config/CLI/settings edit), confirming the new state. If only a
  manual toggle exists, give the exact click path in one line. Never
  just write "deactivate [NAME]" and leave the user to find it.
- Minimum authorisations: for any action needing user approvals or
  cards, first find the route needing the fewest, group calls and
  prepare everything before starting. Announce the exact number before
  starting and wait for the go on that number. If the count would
  exceed the announcement, or one job needs many cards, stop and
  propose a route with fewer. Never a surprise click.
- Install a la carte (`templates/install-and-cache-rule.md`): before
  installing any pack, list its contents and enable only the parts that
  serve current projects. Whole packs of hundreds of skills load into
  every conversation and blow customization budgets for nothing.
- Cache cleanup with permission: when a project ends or a cache grows
  large, list caches with sizes and ask before removing anything;
  never touch caches of projects in progress.

### Step 5 — Rules and context diet

- Condense global/project rules (target ~10–15 KB), archive originals
  intact and verified; resolve contradictions keeping the most recent,
  flagged to the user.
- Add/maintain agent ignore rules for generated, vendored, media and
  dataset folders.
- Targeted search before reading; partial reads; filter command output;
  write big outputs to files and read excerpts.

### Step 6 — Automation hygiene

- Deduplicate scheduled tasks; set the lowest useful frequency; pin the
  light model; keep a human gate before anything publishes or sends.

### Step 7 — Verify

Re-measure and report before/after: startup base, customization budget,
active plugins/skills/connectors, scheduled tasks, rules size, current
quota usage and reset times. State what gained a lot, what gained
nothing, and what is the tool's fixed entry price.

## Principles to teach the user

1. Right model for the task — the user switches, the agent asks.
2. Fresh conversation + state file beats a marathon thread.
3. One project, one task at a time; parallel = multiplied burn.
4. Disable, never delete; archive, never erase.
5. Measure before/after; distrust vibes, including the agent's.

See `references/audit-prompts.md` for copy-paste prompts per tool family,
`references/checklist.md` for the one-page checklist, and `templates/`
for the rules to install.
