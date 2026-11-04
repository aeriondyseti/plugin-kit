---
title: Subprocess runner for hook tests
raised-by: Kevin
date: 2026-04-22
---
# Subprocess runner

`runHookScript(path, input)` that spawns the real script file, feeds
stdin, collects stdout and exit code. Useful for integration tests that
want to verify the full script wiring (shebang, imports, emit). Costs a
subprocess per test, so it's opt-in on top of the in-process `testHook`.
