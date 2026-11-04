---
title: Multi-line items in appendList
raised-by: Kevin
date: 2026-04-22
---
# Multi-line items in `appendList`

Items with embedded newlines currently produce weirdly-aligned continuation
lines. A wrap policy (`wrap?: 'indent' | 'truncate'`) would fix it without
forcing every caller to pre-format.
