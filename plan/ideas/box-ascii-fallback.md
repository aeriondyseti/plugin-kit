---
title: Box ASCII fallback
raised-by: Kevin
date: 2026-04-22
trigger: hook output is piped to a plain-text log
---
# Box ASCII fallback

Box-drawing characters render fine in Claude Code's UI, but a
`theme.unicode = false` path that swaps to `+`, `-`, `|` corners would help
if hook output is ever piped to a plain-text log.

The same omission is tracked as debt:
[no ASCII fallback for box and table drawing](../debt/no-ascii-box-fallback.md).
