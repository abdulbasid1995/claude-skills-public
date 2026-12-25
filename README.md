# claude-skills-public

A collection of Claude Code skills and plugins, mostly third-party work.

- `.claude/skills/` - skills (Claude Code loads them when this folder is open)
- `plugins/` - plugin copies (not loaded automatically; `node_modules` not included)
- `disabled/task-observer/` - a switched-off skill

## Licences

There is no single licence for this repository. Each item stays under its own authors' licence:
see its `LICENSE` file or the `license` field in its `plugin.json`.

- The Ruflo skills (agentdb-*, v3-*, swarm-*, github-*, flow-nexus-*, reasoningbank-* and others) are from
  [ruvnet/ruflo](https://github.com/ruvnet/ruflo) 3.88.0, MIT: see `.claude/RUFLO-LICENSE`.
- The `ponytail*` skills come from `plugins/ponytail` (MIT), `claude-automation-recommender` from
  `plugins/claude-code-setup` (Apache-2.0), `lemo-opuscar` from `plugins/lemo-opuscar` (MIT and CC-BY-NC-4.0).
- `sculta` is GPL-3.0-or-later, `postiz` is AGPL-3.0, `task-observer` is under its own `LICENSE`.

Many skills run `npx` packages at `@latest`, which downloads and runs third-party code.
