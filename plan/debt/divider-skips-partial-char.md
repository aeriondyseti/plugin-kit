---
title: appendDivider doesn't reflow char to fit partial widths
where: src/output/OutputBuilder.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: someone actually asks for trailing partials
---
# `appendDivider` doesn't reflow `char` to fit partial widths

In `src/output/OutputBuilder.ts`: `appendDivider`. For a multi-cell `char`
like `'-='`, we emit as many complete copies as fit and skip the trailing
partial.

## Why it waits

Matching a partial run (e.g. `-=-=-=-`) would need logic to split `char`
at a cell boundary, which isn't trivial for emoji.
