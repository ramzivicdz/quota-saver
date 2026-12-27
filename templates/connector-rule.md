# Permanent rule: plugins & connectors on/off discipline

Applies to EVERY plugin, skill pack, MCP server and connector — not just
publishing tools. Anything heavy that is only needed sometimes stays off
by default, and the agent reminds the user in both directions, because
users forget.

```
Permanent rule: plugin and connector management.
Every plugin, skill pack, MCP server and connector that is not needed
for the current task stays disabled by default.
- Before a task that needs one: stop and write
  "Activate [NAME], then tell me go". Wait for my confirmation,
  never start without it.
- As soon as the task using it is finished: write
  "Done, deactivate [NAME]". Every time, without exception, even if
  the next task follows immediately.
- If several are needed, name them all in one request, and remind me
  to deactivate all of them at the end.
- Never leave something activated "just in case" between tasks.
Scheduled tasks run without me: if a needed connector is disabled,
prepare the files locally and note the pending items instead of failing
or publishing. Never publish or send without my explicit yes.
```

## One-click activation / deactivation (added 2026-12-26)

The user should never hunt through settings menus. Whenever a plugin,
MCP server or connector must be activated or deactivated:
- If the tool lets the agent toggle it directly (config file, CLI,
  settings the agent can edit), the agent does it itself after a
  one-click approval from the user, then confirms the new state.
- If the tool only allows a manual toggle, the agent presents a
  clickable option in the chat ("Activate [NAME] for me" /
  "Deactivate [NAME] for me") whenever the interface supports
  options/buttons, and otherwise gives the exact click path, one
  line, no menu hunting.
- Never just write "deactivate [NAME]" and leave the user to find it.
  Offer the click, do the work, confirm it is done.
- Same in both directions: activation before the task, deactivation
  the moment it ends.

## Minimum authorisations (added 2026-12-27)

The user should click as little as possible. For any action that needs
user authorisations, approval cards or permission prompts:
- First find the route that needs the fewest authorisations. Group
  calls, compress assets and prepare everything before starting, so
  one approval covers the whole batch.
- Announce the exact number of authorisations before starting, with
  the chosen route, and wait for the user's go on that number.
- If the count would exceed what was announced, or a route needs many
  authorisations for one job (for example 10 cards for one deploy),
  stop and propose a route with fewer authorisations before continuing.
- Never a surprise click, never deploy or publish beyond the announced
  count without a new explicit go.
