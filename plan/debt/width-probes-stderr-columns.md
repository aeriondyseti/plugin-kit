---
title: process.stdout.columns check in appendDivider
where: src/output/OutputBuilder.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: Claude Code starts setting $COLUMNS in the hook environment (the preferred signal if it ever lands)
---
# `process.stdout.columns` check in `appendDivider`

In `src/output/OutputBuilder.ts`: `detectWidth`. Hook scripts run as
subprocesses of Claude Code, so `process.stdout.columns` is `undefined`
(stdout is a pipe). We probe `process.stderr.columns` instead, which is
often still attached to the terminal. This is surprising.

## Why it waits

This works in practice.
