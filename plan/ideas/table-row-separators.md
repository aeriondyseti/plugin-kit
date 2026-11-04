---
title: Table row separators
raised-by: Kevin
date: 2026-04-22
---
# Table row separators

Today we only draw a separator below the header. Some datasets read better
with a separator after every row (small, dense tables) or after every N
rows (striped long tables). A `separator?: 'header' | 'all' | number` opt
would cover both.
