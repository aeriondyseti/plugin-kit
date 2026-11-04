# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.3.0] - 2026-10-06

### Added

- `plugin-kit new hook <Event>`: a command hook with a pure `handle()`, a
  run guard and a test, plus its `settings.json` entry; templates for all
  33 events. `plugin-kit new mod <name> [--kit|--vendor-kit]`: a mod whose
  slash command opens a pane, with a tsconfig, test helpers and a passing
  `claude plugin test`.
- `plugin-kit doctor [dir]`: checks a plugin, or a project's settings
  hooks, for what breaks it (dynamic and npm imports, a noun of `$` used as
  a value, a `Button` without `onPress`, tsconfig, the kit dependency,
  stale vendored copies, and how each command hook launches), with
  `claude plugin validate` folded in.
- `plugin-kit types`: copies the declarations Claude Code writes for a mod
  into `.claude-ci/types/` with a `tsconfig.ci.json`, so CI can type-check
  it.
- `plugin-kit release <patch|minor|major|x.y.z>`: bumps versions, cuts the
  CHANGELOG, commits and tags, and pins a marketplace entry; never pushes.
- `npm run hooktypes:check` (for maintainers): compares the hook input
  types with Claude Code's own declarations.
- Docs: a Tooling page.

### Fixed

- The example hooks' "run when executed" guard compared `import.meta.url`
  with a hand-built `file://` URL, which never matches on Windows; they use
  `pathToFileURL`.

## [2.2.0] - 2026-10-06

Fixtures, hooks in mods, the status line, and mod test helpers.

### Added

- **Fixtures.** `plugin-kit record`, a command hook that saves each payload
  Claude Code sends; `plugin-kit run <command> <fixtures>`, which replays
  them through a real hook command and reports its decisions, exit codes
  and timing; `loadFixture` / `loadFixtures` in `/testing`; and
  `plugin-kit fixtures`, which turns them into a TS module for mod tests.
  `summarizeOutput` (what a hook's JSON decided) is exported from
  `/testing`.
- **`@aeriondyseti/plugin-kit/adapter`**: run hook logic in a mod.
  `toClassic(event, options)` turns a policy's emit options into a mod's
  classic answer; `fromCommandOutput` runs an existing script unchanged via
  `$.process.run`; `fromToolCall` and `toCommandInput` translate inputs.
  Checked against every event class.
- **`@aeriondyseti/plugin-kit/statusline`** and `plugin-kit statusline`:
  typed status-line input, 25 sources, items drawn as widgets (meters with
  bars and warn/alert colors), JSON configs checked with fixes named,
  `--check` to preview, `--list` for sources. Never fails the status line.
- **Mod test helpers** (`plugin-kit vendor testing`): `mountTarget` with
  valid default props, `SURFACES`, `kitStub` (a stand-in for the plugin-kit
  plugin) and `replay` / `replayAll` for recorded fixtures.
- `plugin-kit vendor <kit|adapter|testing>` copies code into a plugin;
  `add-kit --vendor` is `vendor kit`.
- Docs: Fixtures, Hooks in Mods, Status Line and CLI pages.

- Each release also gets a GitHub release, created by the release workflow
  with the version's CHANGELOG section as its notes
  (`scripts/release-notes.mjs`). Earlier versions were backfilled.

## [2.1.0] - 2026-10-06

### Added

- `add-kit --vendor`: copies the widget code and `hydrate` into a mod's
  `hooks/kit/` (with an `index.ts` barrel), for mods that should stand alone
  instead of depending on the plugin-kit plugin. The package now ships
  `plugin/hooks/kit/` for it.

### Changed

- `docs/`: full documentation, one page per topic (getting started, hook
  scripts, hook typings, styled output, widgets, widgets in mods, the
  plugin, testing, contributing), published to the GitHub wiki by
  `npm run docs:wiki`. `npm test` fails on a broken link between pages.
- README: a guide to which part to use, a "Hook typings" section (script
  types, and Claude Code's own typings in mods), and both ways to use widgets
  in a mod, `$.kit` and vendored.

## [2.0.1] - 2026-10-06

The first release published by the release workflow under the new name.

### Changed

- ROADMAP no longer lists the rename to plugin-kit as future work.

## [2.0.0] - 2026-10-06

The package is renamed from `@aeriondyseti/hook-kit` to
`@aeriondyseti/plugin-kit`, matching its repository and its Claude Code
plugin. The code is the same as 1.2.1; `@aeriondyseti/hook-kit` is
deprecated and gets no further releases.

### Changed

- **Breaking:** install and import `@aeriondyseti/plugin-kit` (and its
  `/testing` and `/widgets` subpaths) instead of `@aeriondyseti/hook-kit`.
- **Breaking:** the command is `plugin-kit`:
  `npx @aeriondyseti/plugin-kit add-kit`.
- Errors and `runHook`'s stderr messages are prefixed `plugin-kit:`
  instead of `hook-kit:`.
- The package description covers plugins and widgets, not only hook scripts.

### Fixed

- `add-kit` creates the `hooks/` folder for a plugin that has none yet,
  instead of failing with `ENOENT`.

## [1.2.1] - 2026-10-06

### Changed

- The GitHub repository is now `aeriondyseti/plugin-kit`; the package's
  `repository`, `homepage` and `bugs` URLs point there. The npm package
  keeps its name, `@aeriondyseti/hook-kit`.

## [1.2.0] - 2026-10-06

Widgets, and plugin-kit: a Claude Code plugin that draws them for mods.

### Added

- `@aeriondyseti/hook-kit/widgets`: six widget types (`text`, `counter`,
  `meter`, `clock`, `list`, `tags`) with `note`, `color` (named or hex) and
  `group`; `parseWidget` (errors name the widget and the fix) and lenient
  `loadWidgets`; `WIDGET_CATALOG`, `widgetTable()` and `widgetJsonSchema()`
  for prompts and tool inputs; `renderWidgetLine` / `renderWidgetsLine`;
  `describeWidgets`, a plain-JSON UI description for Claude Code mods; and
  `hydrate`, which turns one into elements. Pure: no Node, no dependencies.
- `plugin/`: **plugin-kit**, a Claude Code plugin that adds `$.kit`
  (`render`, `line`, `parse`, `catalog`) to every mod that lists it under
  `dependencies`, and folds long lists behind a button it answers itself.
- plugin-kit is listed in the `aeriondyseti-plugins` marketplace:
  `claude plugin install plugin-kit@aeriondyseti-plugins`.
- `npx @aeriondyseti/hook-kit add-kit [plugin-dir]`: adds the plugin-kit
  dependency to a plugin's `plugin.json` and copies `hydrate.ts` beside its
  hooks module. Idempotent; re-run to refresh the copy.
- plugin-kit settings (`userConfig`): `glyphs` (`unicode` / `ascii`),
  `barWidth` and `listLimit`, applied to every plugin's drawings unless the
  caller overrides them. `describeWidgets` takes the matching `glyphs`
  option.
- `OutputBuilder.appendWidget(name, widget)` / `appendWidgets(widgets)`:
  widgets in hook output, laid out as plugin-kit draws them (lists never
  fold; hex colors are dropped).

## [1.1.0] - 2026-09-27

Synced with the Claude Code 2.1.283 hook schema.

### Added

- 24 new event classes, covering every hook event Claude Code fires:
  `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`,
  `PermissionDenied`, `UserPromptExpansion`, `SubagentStart`,
  `StopFailure`, `PostCompact`, `Setup`, `PreModelSwitch`,
  `PostModelSwitch`, `TeammateIdle`, `TaskCreated`, `TaskCompleted`,
  `Elicitation`, `ElicitationResult`, `ConfigChange`, `WorktreeCreate`,
  `WorktreeRemove`, `InstructionsLoaded`, `CwdChanged`, `FileChanged`,
  `DirectoryAdded`, `MessageDisplay` — each with a `mockXxx` factory in
  `/testing`. `HOOK_EVENT_NAMES` lists all 33.
- `PermissionRequest.emitOutput` options are a discriminated union on
  `decision`, so allow-only / deny-only fields can't be mixed.
- `WorktreeCreate.emitOutput({ worktreePath })` prints the bare path, as
  command hooks for that event require (the one non-JSON reply).
- `PermissionUpdate` and related permission types.
- `TestHookResult.wasDenied` / `wasAllowed` / `toClaude` understand
  PermissionRequest's `decision.behavior` / `decision.message`.
- README: an events table showing what each event can do.
- Common input fields: `prompt_id`, `agent_id`, `agent_type`, `effort`.
  `permission_mode` is now typed as `PermissionMode`.
- `terminalSequence` emit option on every event (OSC desktop notifications).
- `DecisionType` gains `'defer'`; `TestHookResult` gains `wasDeferred`.
- `PreToolUse` / `PostToolUse` inputs: `mcp_server`; `PostToolUse` also
  gets `duration_ms`.
- `PostToolUse.emitOutput({ updatedToolOutput })` — replaces the output of
  any tool, not just MCP tools.
- `UserPromptSubmit`: `source` / `session_title` inputs;
  `suppressOriginalPrompt` / `sessionTitle` emit options.
- `SessionStart`: `session_title` and resume/fork cache-cost inputs;
  `initialUserMessage`, `sessionTitle`, `watchPaths`, `reloadSkills` emit
  options.
- `Stop` / `SubagentStop`: `last_assistant_message`, `background_tasks`,
  `session_crons` inputs, and a `toClaude` emit option (non-blocking
  feedback that keeps the turn going).
- `Notification`: `toClaude` emit option.
- Exported types: `OpenUnion`, `PermissionMode`, `EffortLevel`,
  `McpServerInfo`, `NotificationType`, `BackgroundTask`, `SessionCron`.

### Changed

- `emitOutput`'s `toUser` option now prepends a newline to the emitted
  `systemMessage`, so multi-line formatted output (a box's top border, a
  table header) no longer renders on the same line as Claude Code's hook
  label.
- `Notification.notification_type` is now an open union (known values
  autocomplete; newer ones still type-check). Claude Code has added eight
  values since 1.0.0.

### Deprecated

- `PostToolUse`'s `updatedMCPToolOutput` — use `updatedToolOutput`.

### Fixed

Input types that didn't match what Claude Code sends. These can surface as
new compile errors in code that relied on the old (wrong) shapes:

- `SessionStartInput.model` is optional; `source` includes `'fork'`.
- `SessionEndInput.reason` includes `'resume'`.
- `SubagentStopInput` includes the always-present `agent_id`,
  `agent_type`, and `agent_transcript_path`.
- `PreCompactInput.custom_instructions` is `string | null` and always
  present.

## [1.0.0] - 2026-04-22

### Added

- Nine event classes (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`,
  `SessionStart`, `SessionEnd`, `Stop`, `SubagentStop`, `Notification`,
  `PreCompact`) with `parse()` / `emitOutput()` static methods.
- `OutputBuilder` with `append`, `appendLine`, `appendDivider`,
  `appendList`, `appendBox`, `appendTable` — all chainable, all
  theme-aware at render time.
- Tag markup renderer (`<color:"red">`, `<bg:"yellow">`, `<bold>`,
  `<dim>`, `<italic>`, `<underline>`) with `renderTags`, `stripTags`,
  `visualWidth` primitives.
- `ICONS` constants: `check cross warn info arrow bullet dot star`.
- `HookParseError` for structured parse failures; `runHook(fn)` opt-in
  helper that catches it and writes to stderr + exits(2) per hook
  protocol.
- `@aeriondyseti/hook-kit/testing` subpath with:
  - `testHook(input, runner)` — drives parse → emit against synthetic
    input, captures the emitted payload.
  - Nine `mockXxx(overrides?)` factories, one per event.
  - Normalized `TestHookResult` fields: `wasDenied`, `wasAllowed`,
    `wasAsked`, `toUser`, `toClaude`.
- `examples/hooks/` — five runnable dogfood hooks with colocated tests
  showing deny / allow / ask / `updatedInput` / context-injection
  patterns.

[Unreleased]: https://github.com/aeriondyseti/plugin-kit/compare/v2.3.0...HEAD
[2.3.0]: https://github.com/aeriondyseti/plugin-kit/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/aeriondyseti/plugin-kit/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/aeriondyseti/plugin-kit/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/aeriondyseti/plugin-kit/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/aeriondyseti/plugin-kit/compare/v1.2.1...v2.0.0
[1.2.1]: https://github.com/aeriondyseti/plugin-kit/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/aeriondyseti/plugin-kit/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/aeriondyseti/plugin-kit/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/aeriondyseti/plugin-kit/releases/tag/v1.0.0
