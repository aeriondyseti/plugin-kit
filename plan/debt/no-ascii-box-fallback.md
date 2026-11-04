---
title: No ASCII fallback for box and table drawing
where: src/output/OutputBuilder.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: someone needs hook output piped to a plain-text log or a terminal without unicode support
---
# No ASCII fallback for box and table drawing

In `src/output/OutputBuilder.ts`: `appendBox`, `appendTable`.

The feature is an idea: [box ASCII fallback](../ideas/box-ascii-fallback.md).

## Why it waits

Hook output goes to Claude Code, which renders unicode box
characters correctly. An ASCII path adds a theme flag plus per-char
lookups for zero benefit in the primary use case.
