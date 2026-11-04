---
id: ADR-0001
status: proposed
date: 2026-11-03
decision-makers: [Kevin]
made-in: trunk
supersedes: []
superseded-by:
tags: [versions, release, plugin]
---
# The plugin-kit plugin ships with the npm package, not as a separately released component

## Context and Problem Statement

The repo holds two things with versions: the npm package `@aeriondyseti/plugin-kit` (`package.json`, 2.3.0,
tags `vX.Y.Z`, published by `.github/workflows/release.yml`) and the Claude Code plugin in `plugin/`
(`plugin/.claude-plugin/plugin.json`, 0.1.1, no tags of its own). The shared versioning rule says a repo of
several released components gives each its own `CHANGELOG.md` and `<component>-vX.Y.Z` tags and has no
unprefixed version tags. Which one is this repo?

Proposed by the docs-migration agent on 2026-11-03; Kevin decides.

## Considered Options

- **One component.** The plugin ships with the package: one `CHANGELOG.md` at the root, one tag series
  `vX.Y.Z`. `plugin.json` keeps its own `version`, bumped by `plugin-kit release --plugin plugin` when `plugin/`
  changed, and the `aeriondyseti-plugins` entry is pinned to the package's tag.
- **One component, versions in lockstep.** As above, but `plugin.json` always carries the package's version.
  Simpler to read, but it would move the plugin from 0.1.1 to the package's 2.x at once, and bump the version
  the marketplace shows users on releases that never touched `plugin/`.
- **Two components.** A changelog of its own in `plugin/` and `plugin-vX.Y.Z` tags for the plugin; the package
  would then also need a prefixed tag series, since such a repo has no unprefixed version tags. This is what the
  docs-process design's survey suggested for plugin-kit ("per-component tags (`plugin-v…`)"); this record departs
  from it for the reasons below.

## Decision Outcome

One component: the plugin ships with the package, as the release flow already does.

- `plugin/hooks/kit/` is generated from `src/widgets/` and the package ships it (`add-kit --vendor`), and a test
  fails when the copy is stale, so the two change together at the source.
- The release command (`src/release/`) and the release workflow tag and check `vX.Y.Z` against
  `package.json`; two components would mean changing both, and the package's tags, which npm users and the
  `aeriondyseti-plugins` pins already cite.
- The marketplace pin is consistent with it: `plugin/` did not change between v2.2.0 and v2.3.0, so the plugin's
  latest release is the one pinned at v2.2.0.

### Consequences

- The plugin's changes are recorded in the root `CHANGELOG.md`, under the package version that carries them.
- `plugin.json`'s `version` is a second version file, not a tag series: it moves only when `plugin/` changes,
  and `plugin-kit release --plugin` bumps it by the same kind as the package (major, minor or patch). It is
  still 0.x, so the first package MAJOR that touches `plugin/` would take it to 1.0.0; whether that is meant
  is open, to be settled in a new record before that release.

## More Information

To undo: a new record superseding this one makes `plugin/` a component with its own changelog in `plugin/` and
`plugin-vX.Y.Z` tags, moves the package to a prefixed tag series too, and changes the release command, the
release workflow's tag trigger and check, and the marketplace pin to match.
