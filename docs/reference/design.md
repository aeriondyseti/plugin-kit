# plugin-kit: design

What is true now, edited in place. Invariants are rules: they live in AGENTS.md, not here. The user documentation
is the top level of `docs/` (published to the GitHub wiki); this file is for working on the repo.

## Purpose

A typed toolkit for Claude Code plugins, for people writing hook scripts, mods and status lines: typed hook
events, styled output, and widgets that mods share through the plugin-kit plugin. Formerly
`@aeriondyseti/hook-kit`.

## Scope

- Hook scripts: one class per hook event (all 33 as of Claude Code 2.1.283) with `parse()` and `emitOutput()`,
  `OutputBuilder` for styled text, and a testing subpath.
- Widgets: validated, drawn the same way in hook output, in mods (through `$.kit` or a vendored copy) and in
  status lines.
- Mods: an adapter that runs hook logic written for scripts inside a mod.
- Tooling for plugin authors: the `plugin-kit` CLI (scaffold, check, CI types, fixtures, release).

Deliberately left out for now: a schema of Claude Code's tools (`tool_input` and `tool_response` stay loosely
typed).

## Public API

One released component (ADR-0001, proposed): the npm package `@aeriondyseti/plugin-kit`, with the plugin
in `plugin/` shipping beside it. Breaking any of these surfaces is MAJOR:

- The package's exports: `.`, `/testing`, `/widgets`, `/adapter`, `/statusline` (`package.json` `exports`), and
  the vendored sources it ships for `vendor` and `add-kit` (`src/widgets/hydrate.ts`, `plugin/hooks/kit/`,
  `src/adapter/index.ts`, `src/mod-testing/index.ts`).
- The `plugin-kit` command: its commands and flags (`docs/CLI.md`), and the files they write.
- The plugin-kit plugin: the `$.kit` contract (`plugin/types/index.d.ts`), its `userConfig` settings
  (`plugin/.claude-plugin/plugin.json`), and its name in the `aeriondyseti-plugins` marketplace.

## Architecture

| Path | Holds |
| --- | --- |
| `src/events/` | one class per hook event: input types, `parse()`, `emitOutput()` |
| `src/output/`, `src/formatting/` | `OutputBuilder`, tag markup, icons, theme |
| `src/widgets/` | the widgets subpath; pure (no Node), so it can be copied into mods |
| `src/adapter/` | command hook to mod adapter; pure, vendored |
| `src/statusline/` | the statusline subpath |
| `src/mod-testing/` | mod test helpers, vendored into a mod's tests |
| `src/cli/`, `src/scaffold/`, `src/doctor/`, `src/release/` | the `plugin-kit` command: `add-kit`, `vendor`, `new`, `doctor`, `release` and the rest |
| `src/testing.ts`, `src/fixtures.ts` | the `/testing` subpath; fixture record and load |
| `plugin/` | the plugin-kit Claude Code plugin; `plugin/hooks/kit/` is generated from `src/widgets/` |
| `scripts/` | plugin copy sync, wiki sync, release notes, the `$.kit` contract check, the hook-types drift check |
| `examples/hooks/` | runnable example hooks with tests |

A mod imports only files in its own folder, and functions can't cross between plugins: so the widget code is
copied into the plugin and into vendoring mods, and `hydrate` (which adds the `onPress` closures) runs in the
drawing plugin.

## What is built

Every hook event Claude Code fires, typed and testable; `OutputBuilder` (lists, boxes, tables, dividers, icons,
tags); six widget types with a catalog and JSON schema; the plugin-kit plugin (`$.kit.render/line/parse/catalog`,
kit-owned list folding, user settings); the hook adapter; the status line with 25 sources; fixture record and
replay; mod test helpers; and the `new`, `doctor`, `types`, `release` commands. CHANGELOG has the detail.
