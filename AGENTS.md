# plugin-kit

## What this is

A typed toolkit for Claude Code plugins, published on npm as `@aeriondyseti/plugin-kit` (2.x, public on GitHub),
plus the plugin-kit Claude Code plugin in `plugin/`, listed in the `aeriondyseti-plugins` marketplace. For people
writing hook scripts, mods and status lines. The full picture is in `docs/reference/design.md`.

## Docs

| Doc | Role | Path |
| --- | --- | --- |
| README | For people: the quick tour | `README.md` |
| User docs | One page per topic, published to the GitHub wiki | `docs/*.md` (top level only), sidebar `docs/_Sidebar.md` |
| Agents | This file: docs, folder tree, commands, rules, release, git | `AGENTS.md` |
| Changelog | Every release, Keep a Changelog, newest first | `CHANGELOG.md` |
| Ideas | New features not committed, one file per idea | `plan/ideas/` |
| Debt | Problems in what exists, one file per problem | `plan/debt/` |
| Chores | Kevin's own acts and live checks, one file each | `plan/chores/` |
| Roadmap | Committed milestones not started, no order | `plan/roadmap/` |
| Milestones | Started, not released: `milestone.md` plus one file per task | `plan/milestones/` |
| Decisions in force | The rules in force, plus "Awaiting Kevin" | `docs/decisions/index.md` |
| Decision history | Superseded, rejected and deprecated records | `docs/decisions/history.md` |
| Design | Purpose, scope, public API, architecture, what is built | `docs/reference/design.md` |
| Glossary | The domain terms, and the words not to use | `docs/reference/glossary.md` |
| Release workflow | Publishes a pushed tag to npm and creates the GitHub release | `.github/workflows/release.yml` |
| Docs check | Checks ids, statuses, cited paths, the decision index | `tools/docs-check.ts` |
| Release | This repo's own release command, `plugin-kit release` (see "Versions and release"); not the shared `tools/release.ts` | `src/release/` |
| Owner | Accepts proposed records; docs-check names the index section after it | `Kevin` |

## Folder tree

```
src/             the package: events, output, widgets, adapter, statusline, CLI (add-kit, new, doctor, release …)
plugin/          the plugin-kit Claude Code plugin; plugin/hooks/kit/ is generated from src/widgets/
examples/        runnable example hooks with tests
scripts/         plugin copy sync, wiki sync, release notes, contract check, hook-types drift check
docs/            user docs (top level, the wiki's source); decisions/ and reference/ (not published)
plan/            work that comes and goes; an item leaves when it finishes
tools/           docs-check.ts, changelog-links.ts, release.ts (shared copies)
.github/         the release workflow
```

## Commands

The full check (needs no keys, model calls, outside services or live sessions; a superset of what the release
workflow runs):

```
npm ci
npm run build
npm test                           # unit tests, incl. stale plugin/hooks/kit copies and broken doc links
npm run typecheck                  # source, plus the $.kit contract against src/widgets
npx tsc -p examples/tsconfig.json
bun tools/docs-check.ts
```

Checks that need Claude Code installed on the machine (opt-in; CI has none; each run is recorded as an Evidence
row in its task):

```
npm run plugin:check               # claude plugin validate + claude plugin test on plugin/
npm run hooktypes:check            # our hook input types against Claude Code's own declarations
```

Other commands:

```
npm run plugin:sync                # regenerate plugin/hooks/kit/ after changing src/widgets/
npm run docs:wiki -- --dry-run     # what publishing docs/ to the wiki would change
npm run docs:wiki                  # publish docs/ to the wiki (pushes: only on Kevin's word)
```

## Rules for working here

### Development loop

For anything bigger than a one-line fix:

1. **Propose the shape** in prose before writing code. Name the inputs, outputs, and the 2–3 decisions that could
   go either way. Get Kevin's sign-off.
2. **Implement**: source file first, then the colocated `*.test.ts`.
3. **Run `npm test` and `npx tsc --noEmit`**: green before moving on.
4. **Run the simplify analysis** (below). Fix anything it turns up.

Don't batch several features into one task. One at a time keeps the review surface small and surfaces bad
designs while they're cheap to change.

### The simplify analysis

After each major component, read the diff with fresh eyes and answer:

> Is this the simplest method of implementing this that actually solves the use case? The goal is to lower the
> bar for a newbie (or an AI agent) to contribute — without sacrificing that it satisfies the requirements.

Concrete checks:

- **Reuse**: does this duplicate something in the codebase? Search before writing new utilities.
- **Redundant state**: any cached value that could be derived, or any state that duplicates existing state?
- **Parameter sprawl**: would a zero-config call work? Are any options unused in the common case?
- **Stringly-typed**: are enum-like strings actual unions? Would a typo be a compile error?
- **Copy-paste**: near-duplicate blocks that want a shared helper?
- **Nested conditionals**: ternary chains or if/else deeper than 2 levels? Flatten with early returns or a lookup.
- **Comments**: every comment explains *why*, not *what*. If removing it wouldn't confuse a future reader, delete
  it.
- **Newbie test**: could someone reading this file for the first time predict the output from the inputs without
  reading the body twice?

Finish with a one-sentence **trade-offs avoided** line in the task's Notes, so the *intentional* omissions are
visible; a real deferral becomes a file in `plan/debt/`.

### Design discipline

- **Surface alternatives, even when requirements feel fixed.** Before building, name at least one other shape and
  why the chosen one wins. Throwing vs returning a discriminated union for parse errors is the classic example —
  both were viable, throw won on Node idioms.
- **YAGNI.** Cut speculative features. A v1 with `left-align-only` tables ships; a v1 with
  alignment/wrap/row-separators/ASCII-fallback doesn't. Deferred work goes in `plan/ideas/` (future features) or
  `plan/debt/` (shortcuts in live code, with `where:` and `revisit-when:`) — never "I'll remember."
- **SRP over convenience.** Pure parser that throws beats a parser that also writes to stderr and exits. If the
  caller needs the exit behavior, give them a thin wrapper (`runHook`) to opt in.
- **Consistency matters more than it looks.** If `appendLine` and `appendDivider` mutate the buffer, then `list` /
  `box` / `table` should wear the same `append` prefix. Spot drift early: the package is past 1.0.0, so renaming a
  public name is a MAJOR release.

### Coding conventions

- **Method signatures**: positional primary input, trailing options bag. `list(items, { bullet, indent })` beats
  `list({ content, bullet, indent })`. Switch to a full option bag only when ≥2 inputs genuinely compete for
  primacy.
- **Exceptional cases throw; expected outcomes return.** `HookParseError` extends `Error`; happy paths return a
  typed result.
- **Constants beat parsers** for inert vocab. `ICONS.check` is better than `<icon:"check">` — typo-proof, no
  grammar to learn, works anywhere.
- **Tests live next to source.** `<dir>/<name>.ts` → `<dir>/<name>.test.ts`. Vitest picks them up from
  `src/**/*.test.ts` and `examples/**/*.test.ts`.
- **Input field names match Claude Code's spec verbatim** (snake_case). Our option names (emit, tests, helpers)
  are camelCase.
- **No `as unknown as T` casts.** They're a code smell — fix the abstraction instead. Use a generic
  (`testHook<P>`), narrow through a well-typed internal, or change the underlying type.
- **4-space indent**, ESM-only, Node 20+. `exactOptionalPropertyTypes` + `noUncheckedIndexedAccess` are on — honor
  them.

### Generated and vendored copies

- `plugin/hooks/kit/` is generated from `src/widgets/` by `npm run plugin:sync`; never edit it by hand. A mod
  imports only its own files, so the plugin carries copies, and `plugin/types/index.d.ts` restates the types.
- `npm test` fails on a stale vendored copy and `npm run typecheck` on a drifted contract: after any change to
  `src/widgets/`, run `npm run plugin:sync` and commit the copies with it.

### Docs and the wiki

- The top level of `docs/` is the user documentation; the
  [wiki](https://github.com/aeriondyseti/plugin-kit/wiki) is a published copy, made by `npm run docs:wiki`. Edit
  `docs/`, never the wiki.
- Links between pages are relative (`Page.md`); links to repository files are full GitHub URLs, so they work in
  both places. Every page has a `_Sidebar.md` entry. `npm test` checks both.
- `docs/decisions/` and `docs/reference/` are subfolders: the wiki sync and the link test read only the top level,
  so they are never published. Keep user pages at the top level and process docs in the subfolders.
- Run `npm run docs:wiki` (Kevin's word first: it pushes) when a release changed `docs/`.

### Plugins and the marketplace

- The plugin is listed in `aeriondyseti-plugins`, pinned to this repo's tag. Push this repo and its tag before
  committing and pushing the updated `marketplace.json` there: the pin points at the tag.
- Never edit a marketplace entry by hand; `plugin-kit release --plugin plugin --marketplace <file>` writes the
  pin (`ref`, `sha`, `version`).

### When you finish something

- Green full check (above).
- User-visible changes → `CHANGELOG.md` under `[Unreleased]`.

### The docs process

- Read at session start: this file and `ls plan/milestones/`. To start a task: its `milestone.md`, the task file
  down to Notes, and `docs/decisions/index.md`. Open everything else by id or path.
- One file per discrete thing; finished things leave the tree. No file holds a count or a status another file
  derives.
- Links point from temporary things to permanent ones: decision records and CHANGELOG never cite plan/.
- An agent's decision is a new record with `status: proposed`. Records are superseded, never amended.
- Run `bun tools/docs-check.ts` before every commit that touches docs; `--write` regenerates the decision index.

## Versions and release

- Semver, tagged `vX.Y.Z`. The package is past 1.0.0, so the bump follows the changelog: Removed or a **BREAKING**
  Changed line is MAJOR, Added or Deprecated MINOR, the rest PATCH. Tasks merge into `[Unreleased]` with no
  version; a release (normally one per milestone) is cut by the release command below.
- One released component (ADR-0001, proposed): the plugin ships with the package. `plugin.json`'s `version` moves
  only when `plugin/` changed, through `--plugin plugin`; there are no `plugin-v…` tags.
- The release gate is this repo's own `plugin-kit release` plus the release workflow, which re-runs the checks on
  the tagged commit before publishing. `tools/release.ts` is the shared release command, copied in with the docs
  tooling; it is not used here.

Release steps:

1. `npm run build && npm test && npm run typecheck && npm run plugin:check`, and `npm pack --dry-run` — review the
   file list.
2. `node dist/cli.js release <patch|minor|major> --dry-run`, then without `--dry-run`. It bumps `package.json`
   and the lockfile, moves `[Unreleased]` to a dated section (adding a `releases/tag` link for it, where
   `tools/changelog-links.ts` writes compare links), commits `Release x.y.z`
   and creates the annotated tag (`--follow-tags` skips lightweight ones). If `plugin/` changed, add
   `--plugin plugin --marketplace <path to aeriondyseti-plugins' .claude-plugin/marketplace.json>`: it bumps the
   plugin's version too and pins its marketplace entry (`ref`, `sha`, `version`) to the new tag.
3. `git push origin main --follow-tags` (Kevin runs this). The tag fires `.github/workflows/release.yml`, which
   re-runs the checks, publishes to npm via trusted publishing, and creates the GitHub release from the version's
   CHANGELOG section. Don't `npm publish` or `gh release create` by hand.
4. If the marketplace was pinned, commit and push that repo after the tag is pushed (the pin points at it).
5. `npm run docs:wiki` if `docs/` changed.

## Git

- Trunk: `main`, on GitHub as `aeriondyseti/plugin-kit`. A task's branch is its id and slug (`<NNN.NN_slug>`); the
  branch is the claim.
- Container layout: `X:\Development\<repo>\` holds the bare repository, the trunk's worktree `main\` and one
  worktree per task in progress, named like its branch. This repo has not moved yet: its checkout is still
  `X:\Development\plugin-kit` itself. Never make a worktree inside a checkout (`.claude/worktrees/` is
  gitignored in case a harness does).
- Integration: local `git merge --no-ff`; never squash. One merge into the trunk at a time; the full check runs
  on the trunk after the merge, before the release.
- Commits: a Conventional Commits subject (`feat:`, `fix:`, `docs:`, `chore:` …) and these trailers; the merge
  subject carries the task id. The release command's own `Release x.y.z` commit is the exception.

  ```
  Task: <NNN.NN>
  Agent: claude-code/<label>
  ```
- Never push, tag a release by hand or delete a branch without Kevin's word.
