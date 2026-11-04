# 001 Remove the own-marketplace code

Promoted 2026-11-03 on Kevin's word: he added it to ROADMAP's "Cleanup" section that day as committed work,
parked "until the repo moves to the new docs workflow". The gate's seventh answer, the decomposition into tasks, is
the `001.NN_slug.md` files beside this one, each with testable Done-when lines; their status is in their
frontmatter. Answers the old text does not support are left empty with a note; the first task fills them in before
any code, and Kevin confirms them.

## 1. The problem, and the evidence

Kevin, 2026-11-03: plugin-kit is no longer served by a marketplace of its own; it is part of the
`aeriondyseti-plugins` marketplace. Code that only existed for its own marketplace is still in the tree.

## 2. The narrowest behaviour that relieves it

Remove what only existed for its own marketplace, and keep what plugins in `aeriondyseti-plugins` still need.

## 3. Out of scope

The old text says `doctor`'s cross-marketplace dependency checks and `add-kit`'s `KIT_DEPENDENCY` point at
`aeriondyseti-plugins` and "likely stay". Not settled beyond that: the first task confirms it.

## 4. Decisions it touches or supersedes

ADR-0001 (proposed: `plugin/` ships with the package), which pins the plugin's `aeriondyseti-plugins` entry
to the package's tag; today `AGENTS.md`'s release steps do that with `release --plugin --marketplace`. The old
text keeps
`release --marketplace` "unless releases still pin their `aeriondyseti-plugins` entry through it"; this task
settles which, against that record.

## 5. New invariants

Empty: the old text names none.

## 6. Interaction semantics and failure behaviour

Empty: the old text does not say. Note for the first task: the `plugin-kit` CLI's flags are part of the public
API (`docs/reference/design.md`), and the package is past 1.0.0, so removing a flag such as
`release --marketplace` is a Removed entry and a MAJOR release.
