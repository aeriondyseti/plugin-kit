# Glossary

The only home of the repo's words. A rename keeps its old word in "Not" until the next milestone release.

## The two things named plugin-kit

| Word | Meaning | Not |
| --- | --- | --- |
| the package | The npm package `@aeriondyseti/plugin-kit`: event classes, `OutputBuilder`, the subpaths and the `plugin-kit` command | `hook-kit` (the name before 2.0.0) |
| the plugin-kit plugin | The Claude Code plugin in `plugin/`, `plugin-kit@aeriondyseti-plugins`, which gives every mod a `$.kit` | |
| `$.kit` | What the plugin adds to a mod: `render`, `line`, `parse`, `catalog`; its types are the contract in `plugin/types/index.d.ts` | |
| the marketplace | `aeriondyseti-plugins`, the marketplace that lists the plugin | |

## Claude Code

| Word | Meaning | Not |
| --- | --- | --- |
| hook event | One of the events Claude Code fires hooks on (`PreToolUse`, `SessionStart` …); one class each in `src/events/` | |
| hook script | A `command` hook: a script in `settings.json` or a plugin's `hooks.json`, reading stdin and emitting JSON | |
| mod | A plugin with function hooks, running inside Claude Code | |

## Widgets and output

| Word | Meaning | Not |
| --- | --- | --- |
| widget | A piece of state drawn the same way in hook output, mods and status lines: `text`, `counter`, `meter`, `clock`, `list`, `tags` | |
| `hydrate` | The step that turns a widget description into elements with `onPress` closures; it runs in the drawing plugin | |
| tags | The markup `OutputBuilder` renders: `<color:"red">`, `<bg:"yellow">`, `<bold>` … Also the name of one widget type (`tags`); say "tag markup" where the two could be confused | |
| vendored | Copied into a plugin by `vendor` or `add-kit --vendor`, marked "Do not edit", refreshed by re-running it | |
| adapter | The `/adapter` subpath: runs hook logic written for scripts inside a mod | |
| fixture | A recorded hook payload (`plugin-kit record`), replayed by `run` or turned into a module by `fixtures` | |
| source | What a status line item reads (model, context …); `plugin-kit statusline --list` lists them | |
