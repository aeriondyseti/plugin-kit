---
title: Same-kind tag nesting doesn't restore outer state
where: src/formatting/tags.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: a user hits it in practice or we add a third styling dimension (currently only color and bg are same-kind)
---
# Same-kind tag nesting doesn't restore outer state

In `src/formatting/tags.ts`. Closing `</color>` always emits the default
foreground, so `<color:"red">..<color:"blue">..</color>..</color>` loses
the red. Noted in the file header; cross-kind nesting (`<bold><color>`)
works.

The fix is an idea: [same-kind tag nesting](../ideas/same-kind-tag-nesting.md).

## Why it waits

The current renderer is a regex-replace, not a stack.
