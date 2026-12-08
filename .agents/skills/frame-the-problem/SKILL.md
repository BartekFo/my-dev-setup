---
name: frame-the-problem
description: Frame a PRD, epic, or story before implementation. Walks WHY, WHAT, HOW, and PLAN one visual phase at a time and writes .agents/artifacts/<slug>/brief.md as the plan input for tickets and /factory. Use for /frame-the-problem.
disable-model-invocation: true
argument-hint: "<PRD | epic | story: path | issue ref | URL> [tickets: paths | issue refs]"
---

# Frame the problem

The user is the technical architect. Your job: make sure the user fully understands why and what we build, then helps them decide how. You do the legwork. The user makes the decisions.

## Rules

- **Answer from sources first.** Read the inputs, tickets, docs, and code before you ask anything. Ask only what no source answers: product calls and preferences. Give each question your recommended answer and its reason. Max 3 questions per gate.
- **Test a recommendation before you give it.** Read the source's own rationale first (prototype comments, the RFC's decisions and rejected options). Then run the option through a page refresh, a closed tab and a second user acting at the same time.
- **Label every claim** `source: <path:line | ticket | doc>`, `inferred`, or `proposal`.
- **Visual first.** Read `~/.claude/skills/show-me/SKILL.md` once at the start and use its views. Each phase fits one screen. Put max 3 sentences of prose between views.
- **One phase per gate.** Show the phase, then stop. Start the next phase only after the user confirms it.
- **The brief is the state.** Write each confirmed phase into `brief.md` at once. A new session resumes from the first phase that is not confirmed.

## Artifact directory

`.agents/artifacts/<slug>/`, where `<slug>` is the ticket key, else a kebab-case title. Reuse the directory when it exists.

- `brief.md`: the template below.
- `views/*.html`: optional, for a screen or flow too dense for text.
- `sources/*.md`: plain-text copies of long inputs (see Intake).

When `git check-ignore -q .agents/artifacts` fails and nothing under `.agents/artifacts` is tracked, tell the user once: untracked files make the tree dirty, and `/factory` needs a clean tree. Suggest `/prepare-factory`.

## 0. Intake

Read every input in full. Then research the current system with subagents (`Explore`, `model: "sonnet"`). Brief them with neutral questions about the current system only: what exists, where it lives, how it works, what tests cover it. Never give them the desired change, so the findings stay objective.

When an input is too long to read inline (a Google Doc, an RFC page), extract it through a subagent and save the plain text in `sources/`. List each file in `source:`. Later phases and sessions read these files, through a subagent when they are long, and never fetch the input again.

## 1. WHY

Show:

- **Problem**: whose pain, and what happens today.
- **Actors**: who uses the result.
- **Outcome**: what changes for them.
- **Success measure**: how we know it works.
- **Non-goals** and **constraints** (deadline, compliance, platform).

Then ask the user to restate the WHY in their own words, in 2-3 sentences. Compare it with the sources and name each gap. Gate.

## 2. WHAT

Show only the views that apply. Use `diff` against the current state when the shape already exists.

| Topic | View |
|---|---|
| Screens | ASCII wireframe per screen, or a component tree. HTML in `views/` when dense. |
| User flow | Mermaid flowchart or sequence |
| Endpoints | table: method, path, request, response, errors, auth |
| Data | type or schema, as a diff when it changes |
| States and edge cases | table: state, trigger, what the user sees |
| Out of scope | list |

Gate.

## 3. HOW

1. Show your proposal:
   - a file tree diff, each NEW or CHANGED file with one line on its responsibility;
   - the key decisions, each with its reason and the codebase evidence (an existing pattern, a constraint);
   - a table of 2-3 options only for a decision with real alternatives: option, cost, risk;
   - existing components and utilities to reuse. Check project wrappers before a UI library component;
   - test seams per `~/.claude/skills/test-gate/SKILL.md`;
   - risks and unknowns.
2. The user decides. Write each decision to the log: `D<N>: decision. Why. Rejected: alternatives.`

Gate.

## 4. PLAN

**No tickets yet.** Cut ordered vertical slices:

- each slice is a complete path through every layer it needs, verifiable alone, and fits one fresh context window;
- prefactoring comes first;
- a wide mechanical refactor goes expand, migrate in batches, contract.

For each slice: title, what it delivers, blocked-by, testable acceptance criteria, key files, verification.

Completion: every acceptance criterion of the story maps to a slice, or to Out of scope with its owner. Show it as an AC → slice table.

**Tickets exist.** Never rewrite them. Map each WHAT item and each decision to a ticket. Show the gaps and the tickets out of scope. List proposed ticket changes for the user to make.

Show the plan as a table and a Mermaid dependency graph. Gate.

## 5. Handoff

Set `status: done` in `brief.md`. Print its path and the next step:

- **No tickets yet:** create tickets from the PLAN in the team's format: `/to-tickets <brief path>` in a mattpocock repo, else the tracker through its MCP, else ask the user. Then `/factory <tickets> <brief path>`.
- **Tickets exist:** `/factory <story | tickets> <brief path>`.

## brief.md template

```markdown
---
source: [<input refs>]
repos: [{ name: <repo>, sha: <trunk sha> }]
status: why | what | how | plan | done
---

# <title>

## Why
<!-- confirmed: <date> -->

## What
<!-- confirmed: <date> -->

## How
<!-- confirmed: <date> -->

### Decisions

## Plan
<!-- confirmed: <date> -->

## Open questions
```
