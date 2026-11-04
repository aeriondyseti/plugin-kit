---
title: Event types are hand-synced to one Claude Code release
where:
  - src/events/
  - src/common.ts
source: TECH-DEBT.md, ea584d5
date: 2026-09-27
revisit-when: hooktypes:check reports drift, or Anthropic publishes an official schema package (then generate from it)
---
# Event types are hand-synced to one Claude Code release

In `src/events/*.ts` and `src/common.ts` (`HOOK_EVENT_NAMES`).

## Why it waits

Claude Code doesn't publish its hook schema as a package. The
types were checked field-by-field against the zod schemas embedded in
Claude Code 2.1.283. Fields Claude Code types as open strings that grow
between releases (`notification_type`, `permission_mode`) use
`OpenUnion` so new values don't break parsing. Closed enums
(`SessionStart.source`, `SessionEnd.reason`, ...) will silently fall
behind when Claude Code adds a value.

## Checked, not generated

`npm run hooktypes:check` compares every
event's input with the declarations Claude Code writes for mods and lists
events and fields we lack (exit 1); clean against 2.1.290 and 2.1.291.
Generating the types instead would lose our narrower unions and docs
(`PermissionMode`, `NotificationType`), and those declarations come with
Claude Code rather than a package, so the sync stays a reviewed edit.

Running the check in CI is an idea: [hooktypes:check in CI](../ideas/hooktypes-check-in-ci.md).
