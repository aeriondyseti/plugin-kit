---
title: classifierContext on PostToolUse
raised-by: Kevin
date: 2026-09-27
trigger: someone needs it
---
# `classifierContext` on PostToolUse

Claude Code accepts a `classifierContext` string on PostToolUse that is
shown to the auto-mode permission classifier. It's deliberately left out:
the field carries security caveats (only relay genuine user statements,
shared 2000-char budget, ignored on async hooks) that a one-line option
would hide. Add it with those caveats in the doc comment once someone
needs it.
