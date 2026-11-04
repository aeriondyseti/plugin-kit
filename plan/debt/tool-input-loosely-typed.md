---
title: tool_input / tool_response typed as Record<string, unknown> / unknown
where:
  - src/events/PreToolUse.ts
  - src/events/PostToolUse.ts
  - src/events/PostToolUseFailure.ts
  - src/events/PostToolBatch.ts
  - src/events/PermissionRequest.ts
  - src/events/PermissionDenied.ts
source: TECH-DEBT.md, d7e6f66
date: 2026-04-22
revisit-when: Claude Code publishes an official schema, or a small subset (Bash, Read, Write, Edit) becomes worth hand-maintaining
---
# `tool_input` / `tool_response` typed as `Record<string, unknown>` / `unknown`

In `src/events/PreToolUse.ts`, `src/events/PostToolUse.ts`, and
every other tool event (`PostToolUseFailure`, `PostToolBatch`,
`PermissionRequest`, `PermissionDenied`).

The feature is an idea: [tool input typing](../ideas/tool-input-typing.md).

## Why it waits

Fully-typed variants keyed on `tool_name` would need a
maintained registry of Claude Code tool schemas, which drifts. The loose
shape is honest about what we actually know.
