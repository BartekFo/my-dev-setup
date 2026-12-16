---
name: factory
description: Turn a user story with existing tickets, or a list of tickets, into a GitHub stacked PR (gh stack), one reviewed layer per implementation ticket and a report per verification ticket.
disable-model-invocation: true
---

# Factory

Autonomous shipping of one story as a **GitHub stacked PR**, one layer per implementation ticket, managed with the `gh stack` extension. The human gate is the PR review before merge, not the session. The main thread main task is to orchestrate: most of the times it dont writes code. The ledger is the only state; after any compaction, re-read it before the next action.

## Models

Dispatch every subagent with an explicit model. An omitted model inherits the session's — usually the most capable and most expensive available.

| Model    | Runs                                                                     |
| -------- | ------------------------------------------------------------------------ |
| `opus`   | the Spec and Standards review axes; complicated and big tasks; live axes |
| `sonnet` | everything else: ticket import, implementer, fixer, the Simplify, Tests  |

## Context rules

- Reviewers never see the implementer's report. They get the ticket and the diff command only.
- Every subagent ends with the report below and nothing else.

```
status: done | blocked | findings
files: <touched paths>
checks: <command → pass/fail>
findings: <each `path:line — problem → fix`, tagged hard | judgement>
notes: <max 3 lines a later ticket needs>
```

## Run directory

```
${TMPDIR:-/tmp}/factory/<repo-name>/<story-slug>/
  ledger.md        # one row per ticket
  tickets/NN-<slug>.md
  how-to-run-app.md   # copy of the prepared file
  coding-standards.md # copy of the prepared file
```

The run uses the copies, because stack branches start from `trunk` and do not always contain the prepared files.

## Workflow

### 1. Intake

The input is a story with tickets, or a list of tickets and technical spec. Read every input in full.

Stop and ask when an imported ticket has no testable acceptance criteria. For any other gap, pick the option the plan, the tickets, and the codebase support best and record it as an assumption.

Start with a clean tree and run `git fetch --prune origin`. Resolve `trunk` from the brief's `baseBranch` when present. Only when absent, use `git symbolic-ref --short refs/remotes/origin/HEAD` and strip the leading `origin/`. Validate the short name with `git check-ref-format --branch "$trunk"` and resolve the commit with `git rev-parse --verify "refs/remotes/origin/$trunk^{commit}"`. If the name is invalid or the remote branch is missing, stop and report it. Record the short name and fetched SHA in the ledger. Use that base for the first layer even when another branch is checked out.

Find the prepared files in `.agents/` first, else in the repository root. Stop and tell the user to run `/prepare-factory` first when one of these is missing:

- `how-to-run-app.md`.
- `coding-standards.md`.

Copy both files into the run directory.

### 2. Tickets

Factory never creates, drafts, splits, or merges tickets. It ships only tickets that already exist.

Collect the tickets: the given ticket list, or the story's tracker sub-issues, linked issues, and ticket files the story or plan points to.

Read each ticket's `kind` from the plan. For older plans or standalone tickets, infer `verification` only when the deliverable is evidence alone. Repository changes, including automated tests, are `implementation`. Record inferred kinds as assumptions.

If any row is `implementation`, check for `github/gh-stack` in `gh extension list`. If missing, stop and suggest `/prepare-factory`.

When the input is a story, list each story acceptance criterion that no ticket owns. Verification alone cannot own a required product change. When the list is not empty, stop and show it. The user adds tickets or marks the criteria out of scope.

Order the tickets in one linear sequence that respects every blocking edge, keeping plan order on ties. Only implementation rows form the stack. Write the ledger:

```
| NN | title | kind | blocked-by | status | branch | base | sha | pr | notes |
```

`status` is one of `todo`, `in-progress`, `done`, `draft`, `blocked`. `base` is the commit the layer starts from.

### 3. Loop per ticket

Take the first `todo` row whose `blocked-by` rows are all `done`, in ledger order. Dispatch by `kind` in the main checkout. Repeat until no eligible row remains or a stop rule fires.

- **Implementation** — run 3a–3f.
- **Verification** — set the row to `in-progress`. Verify the latest completed implementation SHA. Before the first layer, use the recorded trunk SHA. If HEAD differs, check out the target SHA detached on a clean tree and restore the original checkout after verification. Follow the ticket and the Live recipe in 3c. Record the tested SHA, each criterion's result, evidence and blockers in the ledger. Leave branch, base and PR empty. Skip layer creation, edits, commits, fixes and PR submission. Mark `done` only when all required checks pass. Otherwise mark `blocked`, stop and report the failed or inconclusive checks.

#### 3a. Layer

Name the branch per the repo's branch convention, else `factory/<story-slug>/<NN>-<slug>`.

- First implementation row: ensure the local trunk matches the recorded SHA. Create it from the fetched ref if missing, fast-forward if behind, and stop on local-only commits. Run `gh stack init --base <trunk> <branch>`.
- Later implementation rows: from the top branch of the stack, `gh stack add <branch>`.

Record the intended parent SHA as `base` (trunk for the first layer, previous implementation SHA thereafter). Confirm the layer starts there before editing. Set the row to `in-progress`.

#### 3b. Implement (subagent)

Brief: the ticket path, the plan path when it exists, the `notes` of done rows, and the rules below. Model: `sonnet`.

- Implement exactly the ticket's acceptance criteria. Nothing else.
- Use /tdd where possible, at pre-agreed seams. Avoid tdd for frontend components.
- Run typechecking and single test files regularly, and the full test suite once at the end.
- Commit per 3d after each green step. Leave the tree clean on return.

#### 3c. Review + auto-fix

Spawn five axes in one message, each a fresh subagent with its model per **Models**, all on `git diff <base>..HEAD`. Each reports only and edits nothing.

- **Standards**: brief per mattpocock `code-review` step 4, with `<run>/coding-standards.md` as the standards. A check listed there as a known failure is not a finding.
- **Spec**: brief per mattpocock `code-review` step 4, with the ticket as the spec.
- **Simplify**: read `~/.claude/skills/simplify/SKILL.md` and apply it.
- **Tests**: read `~/.claude/skills/test-gate/SKILL.md`. For each test the diff adds or changes, answer the four gate questions and name every tautology form it matches. Also list acceptance criteria with no owner test.
- **Live**: run the app from the checkout under review and walk each acceptance criterion as a user would. Brief rules:
  - Read `<run>/how-to-run-app.md` first and follow its recipe. When it says `live: n/a`, report `n/a` with its reason.
  - Use the `run` skill to start the app and `agent-browser` for web UIs. Stop every process you started before you return.
  - A criterion the app shows as broken is a hard finding, with the steps and a screenshot path under `<run>/live/NN/`.
  - When the story has a prototype or a design, compare each changed screen with it by **measured** values (computed font size, weight, line height, colour, spacing, borders, widths), at desktop and mobile width. A difference in a component the diff adds is a hard finding. A difference that comes from an existing shared component or an existing page is a judgement finding that names the component.
  - When the app does not start, the login fails, or the prototype does not open, report `status: blocked` with the cause. The main thread stops the run per 3f, and tells the user to run `/prepare-factory` again. It does not continue on code review alone.
  - When one criterion cannot be reached for a data reason (no seed data, external service), report `INCONCLUSIVE: <cause>` for it. That is never a hard finding.
  - A ticket with no user-observable criterion (pure refactor, internal library) reports `n/a: <reason>`.

Collect findings without reranking across axes.

- **No hard findings** → 3d.
- **Hard findings** → run a **fix round**: dispatch one fixer (`sonnet`) with the ticket path and the hard findings verbatim. It commits per 3d. Then rerun only the axes that had hard findings. Each rerun brief carries the earlier hard findings of that axis and this scope: verify each one, and report a new finding as hard only when the fix caused it or it breaks an acceptance criterion or a documented rule. Other new findings are judgement.
- Run at most 3 fix rounds per ticket. Stop at the first rerun with no hard findings.

#### 3d. Commit rules

The implementer and the fixer commit their own work. Brief both with these rules:

- Read and follow `~/.claude/skills/commit/SKILL.md`.
- One commit per atomic, green step. Each commit passes the hooks on its own.
- Never use `--no-verify`, never amend, never bypass. If a hook fails, fix the cause and commit again.

After the last fix round, `git status --porcelain` must print nothing. Otherwise dispatch one fixer to commit the rest.

#### 3e. Pull request

Run `gh stack submit --auto`. It pushes every branch, opens this layer's PR as a draft on the correct base, and links it into the stack on GitHub.

Then set the title and body with `gh pr edit <branch> --title <title> --body-file <file>`. Title: a conventional commit summary of the ticket. Body: the repo's `.github/pull_request_template.md` if it exists, else the mattpocock `pr` template. Add a **Ticket** section (the acceptance criteria), the ticket's **Assumptions**, a **Live** section (each criterion as pass, fail, `INCONCLUSIVE: <cause>`, or `n/a`), and the remaining review findings per axis.

Record `sha` and `pr` in the row, and write `notes` that later tickets need.

#### 3f. Stop rule

After the third fix round, the main thread fixes a remaining hard finding itself when the fix is at most 5 lines in one file, commits it per 3d and reruns that axis once. A ticket is `draft` when hard findings or failing checks remain after that, or the implementer or the Live axis returns `blocked`. Commit what remains per 3d, keep its PR as a draft, and put the cause first in the body. Every later layer stacks on it, so stop the loop.

Otherwise run `gh pr ready <branch>` and set the row to `done`.

A `gh stack` exit code other than 0 stops the run. Report the code: 9 means stacked PRs are not enabled for this repository, 8 means another process locks the stack.

### 4. Report

From the ledger: PR URLs bottom to top with their status, every draft cause, every assumption, every `INCONCLUSIVE` Live result with its cause, and the tickets not started. Include verification results, tested SHAs and evidence in the final report before cleanup. Add `gh stack view --short` and merge instructions only if the run created a stack.

For a stack with no blockers, tell the user to merge bottom-up, or to merge the top PR to land the whole stack. GitHub rebases the remaining layers after each merge.

When the stack has 3 or more layers, read `~/.claude/skills/show-me/SKILL.md` and follow it. Build one overview of the stack from the ledger: layers bottom to top, what each changes, draft causes, `INCONCLUSIVE` results.

Then delete the run directory. This also runs when the loop stops early.
