---
name: prepare-factory
description: Prepare a repository for /factory. Writes and verifies how-to-run-app.md and coding-standards.md, in .agents/ or the repository root, and asks whether they are committed, gitignored, or kept local in .git/info/exclude.
disable-model-invocation: true
---

# Prepare factory

Set up once per repository what `/factory` needs. Run it again when the run recipe or the standards change.

The output is two files in `<dir>`, which is `.agents/` or the repository root:

- `how-to-run-app.md`: a recipe that a subagent follows to start, log in to, and stop the app.
- `coding-standards.md`: the standards sources, the check commands, and the repository conventions.

## 1. Preconditions

- `git rev-parse --show-toplevel` succeeds. Work from that root.
- `gh auth status` succeeds.
- `gh extension list` shows `github/gh-stack`. Otherwise tell the user to run `gh extension install github/gh-stack` and continue.

## 2. Location and storage mode

Look for the files in `.agents/` and in the repository root. When they exist, detect the mode with `git ls-files <path>` and `git check-ignore -v <path>`. Show the location and the mode, and ask whether to keep them. When files exist in both places, ask which pair to keep and delete the other pair.

Otherwise ask both questions in one `AskUserQuestion` call.

**Location:**

| Option | `<dir>` | Ignore patterns |
|---|---|---|
| `.agents/` | `.agents/` | `/.agents/` |
| Repository root | `./` | `/how-to-run-app.md` and `/coding-standards.md` |

**Storage mode:**

| Option | Effect | Visible to |
|---|---|---|
| Commit | The files are tracked. Tell the user to commit them and merge to trunk. | everyone |
| `.gitignore` | Append the ignore patterns to the root `.gitignore`. The `.gitignore` change is tracked, so the user commits it. | the team sees the ignore lines only |
| `.git/info/exclude` | Append the ignore patterns to `$(git rev-parse --git-common-dir)/info/exclude`. | only this clone |

Apply the mode before you write the files. Do not commit or push anything.

## 3. <dir>/coding-standards.md

Follow step 3 of mattpocock `code-review` to find the standards sources. Write these sections:

- **Sources**: paths of `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING*`, lint, format, and type configs, each with one line on what it governs.
- **Smell baseline**: the rules a reviewer checks first, with the source path of each.
- **Checks**: the exact commands for typecheck, lint, one test file, and the full test suite. Run each command once on trunk and record pass or fail. A check that fails on trunk is a known failure: list it, so that `/factory` does not treat it as a regression.
- **Conventions**: the branch name pattern (from `git branch -r` and the docs), the commit format (from `git log` and the docs), and the PR template path.

## 4. <dir>/how-to-run-app.md

Find how to start the app: first a run doc that `CLAUDE.md` or `AGENTS.md` points to, else `README`, `package.json` scripts, the lockfile's package manager, and `docker-compose` files.

Run the recipe from a clean start and verify it:

1. Start every service the app needs.
2. Open the app URL with `agent-browser` and log in.
3. Open one screen behind the login.
4. Stop every process you started.

Write the working recipe: prerequisites, env setup, start command, URL, seed, login, prototype or design access, stop command. Add `verified: <date> <trunk sha>` at the top.

Never write secret values into the file. Write the env var name or the secret store path for each credential. When the login needs a credential you cannot find, ask the user where it lives.

When the app does not start or the login fails, stop and show the user the step and the error. Do not write a recipe that you did not run.

When the repository has no runnable app (a library, a CLI with no UI), write `live: n/a, <reason>` and the command that exercises it, if one exists.

## 5. Report

Print the storage mode, the two file paths, the check results with known failures, and what the user must do next: commit the files, commit `.gitignore`, or nothing.
