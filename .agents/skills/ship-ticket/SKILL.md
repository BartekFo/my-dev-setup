---
name: ship-ticket
description: Ship the next ready ticket of an epic produced by /to-tickets. Implement, review on independent axes, human gate, commit. One ticket per session.
disable-model-invocation: true
argument-hint: "<epic: .scratch/<feature>/issues dir or parent issue ref>"
---

# Ship Ticket

Human-gated shipping of **one ticket per session**. The main thread **orchestrates only**: it never writes code and never reads full diffs. The ledger is the only state that crosses tickets and sessions.

## Models

Dispatch every subagent with an explicit model. An omitted model inherits the session's — usually the most capable and most expensive available.

| Tier       | Class                        | Dispatched for                                                               |
| ---------- | ---------------------------- | ---------------------------------------------------------------------------- |
| `fast`     | cheapest usable coding model | the tweak applier (5b)                                                       |
| `standard` | mid-tier workhorse           | the implementer (default); every review axis; the fixer                      |
| `deep`     | most capable available       | the implementer when a ticket spans 3+ modules or turns on a design decision |

## Context rules

- Briefs carry paths, never pasted file contents or diffs.
- Every subagent ends with the report below and nothing else. No diffs, no logs, no narration.
- Reviewers never see the implementer's report. They get the ticket and the diff command only.
- The main thread inspects changes with `git diff HEAD --stat` only.

```
status: done | blocked | findings
files: <touched paths>
checks: <command → pass/fail>
findings: <max 10, each `path:line — problem → fix`, tagged hard | judgement>
notes: <max 3 lines a later ticket needs>
```

## Workflow

### 1. Open the ledger

```
${TMPDIR:-/tmp}/ship-ticket/<repo-name>/<epic-slug>.md
```

`<repo-name>` is the basename of `git rev-parse --show-toplevel`. `<epic-slug>` is the feature slug of the tickets dir, or the parent issue number.

If the ledger is missing, create it from the epic: one row per ticket in dependency order.

```
| NN | title | blocked by | status | base | sha | notes |
```

`status` is one of `todo`, `in-progress`, `done`, `skipped`. Read the ledger, not the conversation, for state.

A row in `in-progress` means an earlier session stopped mid-ticket. Show `git status --short` to the user and ask whether to resume it or skip it.

### 2. Pick the ticket

Take the first `todo` row whose blockers are all `done`. If none is left, go to step 6.

The working tree must be clean (`git status --porcelain` empty). Otherwise stop and ask the user.

Set the row to `in-progress` and record `base` = `git rev-parse HEAD`.

### 3. Implement (subagent)

Brief: the ticket path or issue ref, the `notes` of done rows, and the rules below. Pick the tier per **Models**.

- Implement exactly the ticket's acceptance criteria. Nothing else.
- Use /tdd where possible, at pre-agreed seams. Avoid tdd for frontend components.
- Run typechecking and single test files regularly, and the full test suite once at the end.
- Do not commit.

On return, run `git add -N` on new untracked files so `git diff HEAD` shows them. On `blocked`, write the reason to the row's `notes` and ask the user.

### 4. Review + auto-fix

Load the `code-review` skill (mattpocock-skills) and follow its steps 1–4 with these inputs: diff command `git diff HEAD`, commit list empty, spec = the ticket. In the same message as its two sub-agents, spawn:

- **Simplify** (`standard`): read `~/.claude/skills/simplify/SKILL.md` and apply it to `git diff HEAD`. Report only, edit nothing.
- **Tests** (`standard`): read `~/.claude/skills/test-gate/SKILL.md`. For each test the diff adds or changes, answer the four gate questions and name every tautology form it matches. Also list acceptance criteria of the ticket with no owner test. Report only, edit nothing.

All four axes run in parallel, each in a fresh context. Collect their findings without reranking across axes.

- **No hard findings** → go to 5.
- **Hard findings** → dispatch one fixer (`standard`) with the ticket path and the hard findings verbatim. No commit. Then rerun only the axes that had hard findings, once. Do not loop further.

Carry every remaining finding, hard or judgement, to step 5.

### 5. Human gate

Run the `show-me` skill on the changes, list the remaining findings per axis, and state: "Awaiting code review."

STOP HERE. Do not auto-commit. Wait for the user's reply.

#### 5a. On user response

- **approve** → read and follow `~/.claude/skills/commit/SKILL.md`. Never use `--no-verify`. If a pre-commit hook fails, surface the error, do NOT amend, do NOT bypass. Set the row to `done`, record `sha`, and write `notes` that later tickets need.
- **big change** → back to 3 with the user's comments added to the brief.
- **small tweak** → 5b.
- **reject** → set the row to `skipped` with the reason. Leave the working tree for the user.

#### 5b. Tweak (fast path)

Dispatch one `fast` subagent with the instruction verbatim, the paths it may touch, and the brief: apply exactly this, change nothing else, no commit. On return, run only the test file covering the touched code, plus typecheck. Then back to 5.

#### 5c. End the session

After `done` or `skipped`, name the next frontier ticket and tell the user: "Run /clear, then /ship-ticket <epic>." STOP. Never start the next ticket in this context.

### 6. Epic done

Report from the ledger: committed N, skipped M, with the skip reasons. Mention any uncommitted changes in the working tree.

Then delete the ledger — git history is the record now.
