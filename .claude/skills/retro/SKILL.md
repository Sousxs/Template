---
name: "retro"
description: "Retrospective on an agent session: propose improvements to the agent ENVIRONMENT (navigation pointers, automated checks, reviewer rules, CLAUDE.md/AGENTS.md size, tool economy, information access). Also the rulebook for editing CLAUDE.md, AGENTS.md, skills and agents."
argument-hint: "[session to review]  (default: the current one)"
compatibility: "Any agent"
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): retro, writing-for-agents"
user-invocable: true
disable-model-invocation: true
---

# /retro — improve the environment, not the transcript

## User Input

```text
$ARGUMENTS
```

## Steps

1. Read the primary sources for the session (`$ARGUMENTS`, else the current one): the conversation, local session logs if the user points to them, the commits, tasks.md/handoff.md/audit log changes. `npx ccusage@latest` for spend.
2. Find candidates in these categories, each with the moment in the session that shows it:

| Category | Look for | Typical fix in this repo |
|---|---|---|
| **Navigation** | Time spent finding a file, command or convention; hidden dependency between files | A pointer in the CLAUDE.md/AGENTS.md artifact map, `PROJECT-COMMANDS.md`, or a handbook guide's "see also" |
| **Automated checks** | A mistake a tool could have caught; a check that exists but isn't wired (CI, hook) or is silently broken | Lint rule, `check-traceability.ps1` rule, CI job in `.github/workflows/`, hook in `.claude/settings.json`. Read the repo's existing checks first |
| **Reviewer rules** | A mistake GATE C missed | Mechanical pattern (banned API, import shape, file location) → automated check, never prose. Judgement call → `code-reviewer` lens or `docs/padroes/checklist-pr.md` (handbook PR) |
| **Always-loaded files** | CLAUDE.md/AGENTS.md lines that should be a check, a skill, or a pointer | Move it down the ladder (below) |
| **Tool economy** | Expensive calls: directory dumps, whole-file reads, re-discovered commands, transcripts returned by subagents | Graph-first query, snapshot grep, report contract in `parallel-agents` |
| **No-ops** | Instructions the model follows by default anyway | Delete the sentence |
| **Information access** | A fact the agent needed and couldn't reach (logs, a service's state, docs) | Read-only access, teed logs, a research note |

3. Present candidates by severity, each: evidence → proposed change → file it touches. Apply only what the user approves; handbook changes go through a handbook PR (principle 4).

## Writing for agents (rulebook for CLAUDE.md, AGENTS.md, skills, agents)

- **Two budgets.** Always-loaded text (CLAUDE.md, AGENTS.md, model-invocable skill descriptions) costs context every turn; prune it hardest. A skill with `disable-model-invocation: true` costs nothing until the user runs it — use it for user-run commands.
- **Ladder.** In-file steps → in-file reference → disclosed reference behind a pointer (another file). Inline what every path needs; push behind a pointer what only some paths reach. A long file with every line alive still fails: split by branch or sequence.
- **Single source of truth.** One meaning, one place; elsewhere, a pointer. Content the environment already states (package.json scripts, config, `--help`, folder layout) is not copied — write only what a lookup can't reveal: the unwritten convention, the reason behind a choice, the gotcha.
- **Pointers trigger.** A pointer's wording decides when the material is reached: lead with the trigger word, one trigger per distinct case.
- **Leading words.** Prefer one strong, pre-existing word repeated consistently (*tight* loop, *red*, *seam*, *frontier*, *tracer bullet*) over a sentence restated at three sites.
- **Positive phrasing.** State the behavior wanted. A prohibition only as a hard guardrail, paired with the target behavior.
- **Completion criteria.** Every step ends on a checkable, exhaustive condition ("every modified entity has its migration") — vague ends invite stopping early.
- **Prune.** Delete stale lines and no-ops whole; sediment (layers nobody dares remove) is the default fate of files without pruning.
- **Language.** Agent-facing files (CLAUDE.md, AGENTS.md, `.claude/`) in English; human-facing docs and the handbook in pt-BR.
