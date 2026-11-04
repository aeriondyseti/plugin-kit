---
title: Snapshot helpers
raised-by: Kevin
date: 2026-04-22
---
# Snapshot helpers

The rendered `toUser` output is the thing a reviewer actually looks at. A
`stripAnsi(result.toUser)` + snapshot pattern is easy to hand-roll; a
dedicated helper might still be worth it.
