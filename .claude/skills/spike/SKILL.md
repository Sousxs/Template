---
name: "spike"
description: "Throwaway prototype that answers ONE design question (does this state model hold? what should this screen look like?) before or during Spec mode. Never merged; the verdict feeds the spec."
argument-hint: "<the question the spike answers>"
compatibility: "Any agent"
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): prototype · obra/superpowers (MIT): brainstorming (spikes)"
user-invocable: true
disable-model-invocation: true
---

# /spike — throwaway code that answers one question

## User Input

```text
$ARGUMENTS
```

The question decides the shape. State it in one line at the top of the spike; if `$ARGUMENTS` holds more than one question, pick the one that blocks the most decisions and say so.

## Pick the branch

| Question | Shape |
|---|---|
| "Does this logic / state model / rule set hold?" | One file the user runs with one command (a script, or an HTML page opened by double-click). It accepts actions and prints the **full relevant state** after each one. |
| "What should this look like / how should it flow?" | 2–3 variants side by side or behind a toggle, in the app's existing routing and components (`docs/padroes/frontend/`), fed by mock data. Re-render the state on every variant switch. |

Ambiguous and the user is away: backend-ish context → logic; page or component → UI. State the assumption at the top.

## Rules

1. Branch `spike/<NNN-or-topic>-<question-slug>` from the current branch. Never merged, never part of a feature commit.
2. Name files so a reader sees "prototype" (`*.spike.*`, `spike/` folder next to the code it explores).
3. Trivial to run: one command, recorded in the spike's first comment.
4. No persistence unless persistence IS the question; then a scratch DB/file named `SPIKE-wipe-me`.
5. No tests, no error handling beyond what makes it run, no abstractions. Speed over polish.
6. Never in Implement mode on its own: if a task needs a spike, the spec is not ready — file a Q-ID in the handoff Q-table.

## Close

1. **Verdict**: one paragraph — the question, the answer, what surprised.
2. **Record the decision** where the pipeline reads it: spec.md (behavior), research.md (Decision / Rationale / Alternatives considered) or the handoff Q-table (answer to a Q-ID). A snippet that states a decision more precisely than prose (a state machine, a type shape) may be inlined there, trimmed to the decision.
3. **Keep the evidence**: commit the spike on its branch, push it if the user wants, and put the branch name next to the recorded decision.
4. Keeping spike code in the product is a new request: it goes through Spec mode like any feature.
