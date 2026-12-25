# Quota hygiene checklist (one page)

## Every task
- [ ] Agent classified it: LIGHT TASK or BIG JOB, and asked me to switch
- [ ] Light model for triage, publishing, tests, small fixes
- [ ] Big model only for hard bugs, architecture, complex features
- [ ] One task at a time, one project per session
- [ ] No swarm / parallel agents without my explicit approval

## Every conversation
- [ ] Fresh start + state file proposed at 100k context, mandatory at 150k
- [ ] Targeted search before reading; partial file reads
- [ ] Command output filtered; big outputs to files, read excerpts
- [ ] No giant pastes: excerpt, summary, or file reference instead

## Every week
- [ ] Plugins/skills: only what current projects use is enabled
- [ ] Connectors/MCP/plugins: off unless a task needs them; agent reminded me to deactivate after
- [ ] New pack? Installed only the parts my projects need, not the whole pack
- [ ] Finished project? Agent asked before cleaning its caches, with sizes
- [ ] Scheduled tasks: no duplicates, lowest useful frequency, light model
- [ ] Rules files: no stale states, no contradictions, ~10–15 KB max
- [ ] Ignore rules cover generated, vendored, media, dataset folders

## Golden rules
- Disable, never delete. Archive, never erase.
- Measure before/after. Honest numbers over vibes.
- Nothing publishes or sends without my explicit yes.
