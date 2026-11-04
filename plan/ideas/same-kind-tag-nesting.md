---
title: Same-kind tag nesting
raised-by: Kevin
date: 2026-04-22
---
# Same-kind tag nesting

`<color:"red">..<color:"blue">..</color>..</color>` doesn't restore the
outer color after the inner close — the renderer always emits the default
foreground on `</color>`. A stack-based parser would fix it; today it's
called out in `tags.ts` and cross-kind nesting (`<bold><color>`) works
fine.

The same shortcut is tracked as debt:
[same-kind tag nesting loses the outer state](../debt/tag-nesting-loses-outer-state.md).
