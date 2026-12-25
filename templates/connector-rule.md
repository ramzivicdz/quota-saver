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
