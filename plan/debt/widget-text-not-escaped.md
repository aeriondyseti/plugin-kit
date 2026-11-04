---
title: Widget text in hook output isn't escaped
where: src/output/widgetMarkup.ts
source: TECH-DEBT.md, 930266f
date: 2026-10-05
revisit-when: tags gain an escape, or widgets start carrying text a caller doesn't control (e.g. straight from a model's tool call)
---
# Widget text in hook output isn't escaped

In `src/output/widgetMarkup.ts` (via `appendWidgets`). Widget names,
values and notes go into tag markup as-is, like `appendList` items do, so
a value containing `<bold>` is styled rather than shown.

## Why it waits

Tags have no escape syntax yet, and widget text comes from the caller.
