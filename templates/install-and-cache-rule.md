# Permanent rules: install only what you need + cache cleanup

## Install a la carte, never the whole pack by default

Skill/plugin packs often bundle hundreds of skills (marketing, finance,
legal, other stacks…) when a project needs three of them. Installing
everything loads descriptions into every conversation, blows
customization budgets, and silently excludes the skills that matter.

```
Permanent rule: installing skills and plugins.
Before installing any skill pack or plugin, list what it contains and
tell me which parts actually serve my current projects. Install or
enable only those parts. Never install or enable a whole pack by
default, and never enable a pack "just in case".
If the tool only allows whole-pack activation, warn me of the token
cost first and let me decide.
When a project ends or changes direction, remind me to disable the
packs and skills that no longer serve anything.
```

## Cache cleanup, with permission

Build caches, dependency caches, model caches, browser caches, temp
folders and old artifacts pile up across projects. They waste disk,
slow scans, and agents sometimes re-read them as context.

```
Permanent rule: caches.
When a project is finished, shelved, or a cache grows large, stop and
ask me: "Clean the caches of [PROJECT]? [list with sizes]".
Never delete a cache without my explicit yes, and never touch caches
of projects still in progress.
List exactly what would be removed and its size before asking.
Prefer the tool's own clean command over manual deletion.
```
