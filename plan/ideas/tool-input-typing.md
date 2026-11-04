---
title: Tool input typing
raised-by: Kevin
date: 2026-09-27
---
# Tool input typing

Richer input typing for `tool_input` / `tool_response` on PreToolUse and
PostToolUse. Today they're `Record<string, unknown>` / `unknown` —
accurate but unhelpful. A `ToolInputs` union keyed on `tool_name` would let
users write `if (input.tool_name === 'Bash') { input.tool_input.command }`
without a cast. Would need ongoing maintenance as Claude Code adds tools.

The same omission is tracked as debt:
[tool input and response are loosely typed](../debt/tool-input-loosely-typed.md).
