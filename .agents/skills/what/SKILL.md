---
name: what
description: Re-explain the current point simply when the user is lost. Use for /what.
disable-model-invocation: true
argument-hint: "[what is unclear]"
---

The user lost the thread. Re-pitch the current point so they can answer from this one message, without scrolling up.

1. Pick the point: what the arguments name, else the last open question or decision.
2. Write four short parts:
   - **Where we are**: the task and the step, in one sentence.
   - **Situation**: one concrete example from this conversation, with its real names, numbers and screens.
   - **Why it matters**: what goes wrong or stays unknown without an answer, in 1-2 sentences.
   - **Question**: one question, each option as what the user would see or get, your recommendation and its reason.
3. If an earlier message of yours was wrong or changed course, say so in one sentence and give the current view.

Style:

- The user's language. Short sentences (20 words max), active voice, one idea each (ASD-STE100).
- The words the user and the ticket use. Name the thing itself in place of a label you coined in this conversation (option letters, decision IDs, mode names). A technical term that must stay gets a one-line meaning on first use.
- About 15 lines. One small code block or sketch only when it is the example.

Completion: the user can answer the question from this message alone.
