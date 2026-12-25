# Permanent rule: model by task

Paste into your global rules (CLAUDE.md, AGENTS.md, global skill…).
Adapt model names to your tool (Sonnet/Opus, light/Neon High, …).

```
Permanent rule: model management by task.
Before starting each task, classify the work and stop to tell me:
- LIGHT TASK (publishing, watch/monitoring, triage, extraction,
  reformulation, small bug, test, capture, report): write
  "LIGHT TASK: switch to the light model" and wait for my confirmation
  before working.
- BIG JOB (hard bug, architecture, complex gameplay, new system,
  big refactor, online/multiplayer): write
  "BIG JOB: switch to the big model" and wait for my confirmation.
Never start a task without telling me its category. If I give you a task
without specifying, classify it yourself by this rule. Sub-agents run on
the light model by default. One task at a time, never two jobs in
parallel, never a swarm without my explicit approval.
Exception: scheduled tasks do not wait for confirmation (nobody is there
to switch); they are pinned to the light model.
At the end of each task, tell me the next proposed task with its category.
Fresh conversation rule: at ~100k context, write STATE.md (goal, done,
decisions, files, next step) and propose opening a fresh conversation
that reads it. If I decline, insist at 150k: the switch is mandatory
there, every message beyond re-reads a huge history.
```
