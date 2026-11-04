---
title: Table alignment
raised-by: Kevin
date: 2026-04-22
trigger: someone needs right-aligned numbers or centered headers
---
# Table alignment

`appendTable` is left-aligned only. If someone needs right-aligned numbers
or centered headers, add:

```ts
type Alignment = 'left' | 'right' | 'center';
builder.appendTable(rows, { align: ['left', 'right', 'right'] });
```

The same omission is tracked as debt:
[tables are left-aligned only](../debt/tables-left-aligned-only.md).
