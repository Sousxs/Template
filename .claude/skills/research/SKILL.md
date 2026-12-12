---
name: "research"
description: "Answer a technical question from primary sources (official docs, source code, specs, first-party APIs) and write cited findings to the feature's research.md. Use when a plan decision waits on an external fact: library or API behavior, limits, version support, licensing."
argument-hint: "<question>  [specs/NNN-name]"
compatibility: "Claude Code (runs in a forked background subagent). Other agents: run the steps in a fresh context."
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): research"
context: fork
user-invocable: true
disable-model-invocation: false
---

# Research — primary sources only

## Question

```text
$ARGUMENTS
```

1. **Scope**: restate the question in one line and name the decision it unblocks. If a feature dir is given (or the current branch is `NNN-name`), the output goes to `specs/NNN-name/research.md`; otherwise to `docs/pesquisas/<YYYY-MM-DD>-<slug>.md` (pt-BR, human-facing) — create the folder if missing and say so.
2. **Investigate primary sources**: official docs for the exact version in use (versions from `plan.md`, `PROJECT-COMMANDS.md`, lockfiles, `.csproj`), source code, specifications, first-party API references, changelogs/release notes. Follow every claim back to the source that owns it; a blog post or answer site only leads you to a primary source, it never backs a claim.
3. **Check against the repo**: does the current code or the handbook (`docs/padroes/`) already settle or constrain this? Say so with the file.
4. **Write the findings** in Spec Kit's research.md format, appended (never overwrite existing entries):

   ```markdown
   ## <question>
   - **Decision**: <recommended answer, or "open — needs: <what>">
   - **Rationale**: <why, each claim with its source link and the version/date it applies to>
   - **Alternatives considered**: <option — why not, with source>
   ```

   Unverifiable claims are labeled "unverified" with what would settle them. Never write secrets, tokens or internal URLs with credentials.
5. **Return** at most 5 lines: the answer, its confidence, the file path written, and any finding that contradicts spec.md or plan.md (that one also belongs in the handoff Q-table or a `[NEEDS CLARIFICATION]`).
