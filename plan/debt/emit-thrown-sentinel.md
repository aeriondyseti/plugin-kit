---
title: Emit uses a thrown sentinel
where: src/events/_emit.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: the testing harness grows enough that the cleverness costs more than the refactor
---
# Emit uses a thrown sentinel

In `src/events/_emit.ts`: `_CAPTURED_SENTINEL`. `emitJson` calls
`process.exit(0)` in production. Tests need to observe the emitted payload
without exiting the test runner. We throw a symbol and let `testHook`
catch it.

## Why it waits

It's clever; it works; it's documented inline. A cleaner alternative
would refactor `emitJson` to accept an explicit sink.
