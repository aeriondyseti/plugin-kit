---
title: The wiki sync pushes on any argument but --dry-run
where: scripts/sync-wiki.mjs
source: Kevin, 2026-11-04 (after the docs migration's accidental wiki push)
date: 2026-11-04
confidence: 95
revisit-when: the next change to the wiki sync, or before any agent runs docs scripts unattended
---
# The wiki sync pushes on any argument but --dry-run

`scripts/sync-wiki.mjs` treats every argument other than `--dry-run` as "go": `npm run docs:wiki -- --help`
published `docs/` to the public GitHub wiki (wiki commit `835097b`, 2026-11-03, from the unmerged docs-migration
branch). A script that pushes should refuse unknown arguments, print usage for `--help`, and default to a dry run
unless told `--push`.

## Why it waits

A code change, made in its own task.
