---
title: The plugin has no typecheck in npm run typecheck
where:
  - plugin/hooks/
  - plugin/tests/
source: TECH-DEBT.md, 03c42ef
date: 2026-10-05
revisit-when: Claude Code publishes its plugin types as a package
---
# The plugin has no typecheck in `npm run typecheck`

`plugin/hooks/` and `plugin/tests/` are not type-checked by
`npm run typecheck`.

## Why it waits

They type against `claude-code`, whose declarations Claude Code
writes into `plugin/.claude-plugin/types/` only when it loads the plugin
(`claude --plugin-dir plugin`, then `npx tsc -p plugin`). CI has no
Claude Code. `npm run plugin:check` validates and tests it locally.
