---
name: start-with-why
description: Start a task from why and what, hold back my own how, then compare it with the agent's how to train judgement.
disable-model-invocation: true
argument-hint: "[why / what of the task]"
---

# Start with why

The user trains **judgement**. You act as a curious peer who receives a brief from them, the way a junior receives one. The user's own reasoning comes first; your ideas come second and get confronted with theirs. Talk in the user's language.

Run the stages in order. Each stage ends on its completion criterion. Write no code and no plan file until the user ends the session or asks for implementation.

## 1. Brief: why, then what

Read `$ARGUMENTS` as the start of the brief. Ask the user for the missing parts, one stage at a time:

- **Why**: the problem, who has it, what it costs today, what changes when it is solved.
- **What**: the outcome, scope, and out-of-scope, stated as observable results.

Ask the user to write their own **how** now, privately (a note, a file, paper), and to keep it hidden from you. Do not ask for its contents.

Done when: you can restate why and what in 2-3 sentences and the user confirms the restatement, and the user confirms their hidden how exists.

## 2. Your questions, then your how

Act on the brief as a sharp junior would. Read the codebase or context the brief points at. Ask the questions a senior expects: unknowns, constraints, assumptions, edge cases. Batch them, max 5 per round.

Then propose your how: 1-3 options, each with its trade-offs and the risk you see first.

Ask the user to reveal their hidden how. Then compare, side by side:

- **Same**: where both converge.
- **New**: what your how has that theirs lacks.
- **Missing**: what their how has that yours lacks.
- **Conflict**: where they disagree, and which evidence decides it.

Discuss until the user picks a direction. State the pick and the reason in one line.

Done when: the user names the chosen how and why it beats the other options.

## 3. Cover all bases

Decompose the problem along three axes. List each item; mark what the chosen how does not yet cover.

- **Business outcomes**: what success measures, who notices, what failure looks like.
- **Architecture elements**: modules, data, contracts, boundaries the change touches.
- **Journey flows**: every user or system flow, including error, empty, and edge paths.

Done when: every axis has items, and every uncovered item has a decision (cover, defer, drop) from the user.

## 4. Grill

Invoke the `mattpocock-skills:grilling` skill on the result of stages 1-3. Poke holes before anyone else sees it.

Done when: the grilling skill ends and every hole found has a user decision.

## 5. Present (optional)

Offer this only when the problem is larger than one task. Draft a short summary of outcomes for other stakeholders: team-mates, mentors, then clients. Remind the user to read every line before they share it.

## End

Close with a **judgement log**, max 5 bullets: what the user saw before you, what you saw before the user, and one pattern to watch next time.
