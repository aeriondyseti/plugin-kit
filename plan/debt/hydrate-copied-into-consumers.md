---
title: hydrate is copied into each consumer
where:
  - src/widgets/hydrate.ts
  - src/cli/addKit.ts
source: TECH-DEBT.md, 33e9fb3
date: 2026-10-05
revisit-when: Claude Code accepts a Button without onPress (its ui.press hooks would then be enough), or a kit change needs a newer hydrate (then $.kit should report the version it expects)
---
# `hydrate` is copied into each consumer

In `src/widgets/hydrate.ts` and `src/cli/addKit.ts`. `add-kit` writes the
copy; a consumer whose copy is older than its kit only refreshes it when
someone re-runs `add-kit`.

## Why it waits

Functions can't cross between plugins, so the step that adds
`onPress` closures has to run in the drawing plugin, and that plugin
can't import ours.
