### Type evidence

Type assertions:

- Never chain assertions. `x as A as B` proves you have no evidence.
- Never widen a known value and assert it back later.
- Never use non-null assertion (`!`) to silence the compiler.

Contracts:

- Never use `unknown`, `any`, or `object` in a parameter type. The only exception is the `cause` field on errors.
- Never return `unknown` or `Promise<unknown>`.
- Never write a type alias that hides `unknown`.
- Never use `unknown`, `any`, `object`, or `{}` as a dictionary value type.

## Commenting style

Comments are rare and short. Default = zero comments.

- Only "why": constraint, trade-off, non-obvious domain rule, workaround for an external bug.
- Hard limit: 1-2 lines, one sentence each. No comment longer than the code it describes.
- Never a comment block with blank lines inside. If it needs a paragraph, it is not a comment. Put it in a PR description, ADR, or commit message.
- Banned: restating what the code does, design rationale essays, provenance ("same reason as X", "this used to be Y"), history, alternatives considered, tutorials, section-divider banners.
- Never add comments to explain your own diff to the reviewer. The diff is not the audience of the code.
- Editing a file does not license adding comments to untouched code.

## Core Principles

Simplicity First: Make every change as simple as possible.

Before writing code, take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for.
2. Already in this codebase (helper, component, pattern)? Reuse it the way surrounding code does.
3. Standard library or platform feature? Use it.
4. Installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works.

Never cut validation at trust boundaries, error handling that prevents data loss, security, or accessibility.

## Minimal Impact

Changes should only touch what's necessary. Avoid introducing bugs

## Tests

Tests: follow test-gate skill.
