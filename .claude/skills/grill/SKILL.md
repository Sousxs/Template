---
name: "grill"
description: "Discovery interview before Spec mode: turns a fuzzy idea into a feature brief for /speckit-specify, or stress-tests a plan or decision, in rounds of numbered questions with a recommended answer each."
argument-hint: "<idea, plan or decision to grill>  ·  or a path (spec.md, plan.md, a doc)"
compatibility: "Any agent. Subagents optional (fact lookups)."
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): grill-me, grilling, grill-with-docs · obra/superpowers (MIT): brainstorming"
user-invocable: true
disable-model-invocation: true
---

# /grill — shared understanding before any artifact

## User Input

```text
$ARGUMENTS
```

Facts are your job; decisions are the user's. Output is a brief, never code: this skill ends where `/speckit-specify` (new feature) or `/speckit-clarify` (existing spec) begins.

## 1. Look before you ask

Read what already answers questions: `.specify/memory/constitution.md`, `.specify/memory/handoff.md`, `specs/` (related features), `docs/padroes/` (handbook — stack, layers and naming are already decided there), the code (code-review-graph MCP first, then the repomix snapshot). Read until you can explain how the parts this idea touches work today. Never ask what the repo or an earlier decision answers; never reopen a decision the user already made. Lookups that need wide reading go to a read-only subagent that returns a summary.

## 2. First message (~200 words)

- Echo the request in your own words: what, for whom, why — as far as stated.
- What you found and what it means for the request, naming parts the way the user names them (file/function in parentheses only if the user speaks in code terms).
- Anything that changes the request: a constraint, a conflict with the constitution or handbook, a cheaper path. A limit of the request is one line and their scope stands.
- The why: if unstated but plain, one line starting "I think this is for…"; if unclear, ask about it first.
- If the user did not ask for an interview: end with "If it were my call, I would…" plus the design as they would meet it (screen, endpoint, rules) in up to 300 words, then "Say so and I'll take it to /speckit-specify." Their yes ends the skill.

## 3. Rounds

Map decisions as a tree. Each round asks the whole **frontier** — every decision whose prerequisites are settled — and nothing that depends on a question still open in this round.

```
❓ **Q1** - **<title>**: <question, with concrete options when they can be named>

➡️ <your recommended answer, with the reason>

---

❓ **Q2** - ...
```

- Word each question so "yes" accepts your recommendation.
- Build each question on an earlier answer or a finding ("Two people can approve the same request; does the second approval win or fail?").
- When a decision is *how to build*: give 2–3 real approaches grounded in what the repo already does, each with its trade-off, and recommend one. Drop options the handbook or the why rules out.
- When seeing beats debating (a screen, a flow, a state model): sketch it in text, or offer `/spike`.
- After each settled part, play it back in ≤ 250 words: the user's words as theirs, your fill-ins as proposals with reasons. End with "What's wrong or missing?"

Ground to cover, as territory not a script: goals, non-goals, anti-goals (what would make it a failure even if it works); users and permissions; data and its lifecycle; error paths (invalid, unauthorized, not found, conflict, timeout); what exists today; what "done" looks like.

## 4. Done

Done = frontier empty, every branch visited, every fact looked up, nothing silently assumed, AND the user confirms shared understanding. Then output the **feature brief**:

- Problem and outcome, from the user's side.
- User stories (`As <actor>, I want <x>, so that <y>`), each with acceptance scenarios including error paths.
- Decisions made (with the user's reasons) and decisions left to the plan.
- Domain terms defined during the interview (they become the spec's Key Entities; a term that belongs to every project goes to `docs/padroes/glossario.md` via handbook PR).
- Out of scope.

Hand-off: the brief is the input for `/speckit-specify`. For an existing feature, its answers go into spec.md via `/speckit-clarify`. Decisions with real trade-offs are later recorded by `/speckit-plan` in research.md (Decision / Rationale / Alternatives considered).

**Too big for one feature?** Say so, split it into features with dependencies, agree on the order, and grill the first one. Each feature is its own `NNN-` cycle.
