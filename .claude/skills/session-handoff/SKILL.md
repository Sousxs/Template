---
name: "session-handoff"
description: "Compact the current session into a note a fresh session can resume from (outside the repo). Not the spec handoff: .specify/memory/handoff.md belongs to /speckit-handoff."
argument-hint: "[what the next session will focus on]"
compatibility: "Any agent"
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): handoff"
user-invocable: true
disable-model-invocation: true
---

# /session-handoff

## User Input

```text
$ARGUMENTS
```

Write one Markdown file to the OS temp dir — `$TMPDIR`, else `/tmp`; `$env:TEMP` on Windows — named `session-handoff-<branch>-<YYYYMMDD-HHmm>.md`. Never inside the repo, never into `.specify/memory/handoff.md`. Print its absolute path.

## Content

1. **Header**: date and time written, branch, HEAD sha. Then: "Every statement was true at that moment; check branches, tasks.md, handoff.md and worktrees before acting on it."
2. **Where things stand**: mode (Spec / Implement / Maintenance), pipeline step and gate status; tasks done vs total (`[X]` count in tasks.md); open Q-IDs; active `/audit` log and its coverage; live worktrees and their branches.
3. **In flight**: what was being done when the session stopped, the last command run and its result, the next concrete step.
4. **Decisions and findings not yet in any artifact**: rulings made in conversation, dead ends and why, gotchas discovered (each a candidate for `/retro`).
5. **Pointers, not copies**: link specs, plan, tasks, contracts, handoff rows, audit logs, commits and spike branches by path/sha. Content that already lives in an artifact is referenced, never repeated.
6. **Suggested next commands/skills**: e.g. `/speckit-implement` from T014, `/speckit-review`, `/audit bugs continue`, `quality-protocols` §2 on <failure>.

If `$ARGUMENTS` names a focus, tailor sections 3 and 6 to it and drop what that focus doesn't need.

Redact secrets, tokens, connection strings and personal data — names of env vars only.
