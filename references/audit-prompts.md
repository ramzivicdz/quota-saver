# Copy-paste audit prompts

## Claude Code / Claude

```
Full audit of my token consumption on Claude and Claude Code, read-only:
do not modify, delete or disable anything without my approval. I want to
understand what consumes tokens across all my projects and conversations,
and how to reduce it without losing quality.

Check and report point by point, with numbers when you can measure them:
1. Global configuration: global and per-project CLAUDE.md files, their
   size in tokens, permanent rules loaded into every conversation.
2. Installed skills and plugins: how many, which load by default, total
   description size, which never serve my current projects.
3. MCP servers / connectors: which ones, how many tools each exposes,
   definition size in context, which ones I never call.
4. Long conversations: from what length context gets expensive, effect of
   compaction, best practice to restart fresh without losing project state.
5. Costly habits: whole-folder reads, big PDFs/images, test loops,
   parallel sub-agents, biggest model for simple tasks. For each, the
   economical alternative.
6. Models: which model for which task, lightest to strongest, and when
   the big model is really worth its cost.
7. My current projects: minimal sufficient configuration for each —
   which skills, MCP and rules to keep active, which to disable.

Deliverable: a ranked report from biggest consumer to smallest, with the
estimated saving and the exact action for each item. End with a 3-step
cleanup plan, most to least profitable, that I will validate before any
change. Nothing will be deleted: disable, archive, move only.
```

## Antigravity

```
Full audit of my quota consumption on Antigravity, read-only: do not
modify, delete or disable anything without my approval.
Check and report point by point, with numbers when you can measure them:
1. Customization budget: tokens out of 20,000, skills / subagents / MCP
   tools separately, excluded customizations.
2. Installed plugins: which are active, which are disabled, which never
   serve my current project.
3. Active skills: total count, which ones to disable or shelve.
4. MCP servers: connected servers, tools exposed, unused ones.
5. Project rules: size of AGENTS.md and HANDOFF.md, stale or
   contradictory rules, what loads into every conversation.
6. Models: recent usage, High models vs light models.
7. Conversations: recent lengths, quota effect, fresh-start practice.
8. Current quota: 5-hour and weekly windows, reset times, per model pool.
Verdict: what consumes the most, biggest to smallest, and a cleanup plan
in 3 steps maximum, validated by me before any change. Disable, never
delete. Short report, before/after numbers. Then STOP.
```

## Generic (Cursor, Codex, any agent)

```
Audit my token/quota consumption in this tool, read-only. Rank the
consumers from biggest to smallest with numbers: model choice, long
conversations, startup context (system prompt, tools, skills, rules),
plugins/extensions, MCP servers, scheduled automations, rules files,
costly habits (whole-folder reads, parallel agents, big outputs).
For each: estimated saving and exact action. End with a 3-step cleanup
plan I validate before any change. Nothing deleted: disable/archive only.
```

## Verification prompt (after cleanup)

```
Post-cleanup verification, read-only: modify, delete and disable nothing.
1. Connectors: active vs disabled/disconnected, confirm each by name.
2. Skills: active count now, shelved count, total description tokens
   loaded per conversation, compared to before.
3. Rules: current size vs before, confirm the full archive exists.
4. Scheduled tasks: list with schedule and model; confirm no duplicates.
5. Permanent rules: confirm the model-by-task rule, light-model
   sub-agents, fresh conversation proposed at 100k, mandatory at 150k, and connector on/off rule are
   written in my global rules. Quote each in one line.
6. Startup base: tokens loaded at conversation start now vs before.
7. Verdict: total estimated saving, and what still consumes the most,
   biggest to smallest.
Short report, before/after numbers. Then STOP.
```
