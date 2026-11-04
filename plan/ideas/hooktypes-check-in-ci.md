---
title: hooktypes:check in CI
raised-by: Kevin
date: 2026-10-06
---
# `hooktypes:check` in CI

The drift check needs Claude Code's declarations, which only a machine
with Claude Code has. A scheduled job that installs Claude Code, loads a
throwaway mod to lay them, and runs the check would flag a new Claude Code
release's hook changes without anyone running it by hand.

Related debt: [event types are hand-synced](../debt/event-types-hand-synced.md).
