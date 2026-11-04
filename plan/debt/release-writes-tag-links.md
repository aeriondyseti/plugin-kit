---
title: The release command writes releases/tag links, not compare links
where: src/release/text.ts
source: docs-migration review, 2026-11-04
date: 2026-11-04
confidence: 40
revisit-when: the next release, or when the release command is next changed
---
# The release command writes releases/tag links, not compare links

`cutChangelog` in `src/release/text.ts` adds `[X.Y.Z]: <repo>/releases/tag/vX.Y.Z` for the new version.
The docs migration ran `tools/changelog-links.ts`, which rewrote every older entry as a compare link
(`<repo>/compare/vPREV...vX.Y.Z`), as Keep a Changelog and the docs process want. After the next release the
CHANGELOG mixes the two styles; `bun tools/changelog-links.ts` after tagging puts it back.

## Why it waits

Changing it is a code change, outside the docs migration.
