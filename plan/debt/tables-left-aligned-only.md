---
title: Tables are left-aligned only
where: src/output/OutputBuilder.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: first user asks, or we ship a monetary/metric table example in examples/
---
# Tables are left-aligned only

In `src/output/OutputBuilder.ts`: `appendTable` / `TableOptions`.

The feature is an idea: [table alignment](../ideas/table-alignment.md).

## Why it waits

Alignment was cut from the v1 MVP (dropped the `align` option
mid-design). Left-align is the 80% case; right/center can ship when
someone has a concrete use.
