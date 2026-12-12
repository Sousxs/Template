---
name: "parallel-agents"
description: "Contract for dispatching subagents: when work may run in parallel, what a dispatch prompt contains, model per role, worktree isolation, and how results are integrated and verified. Use before dispatching any subagent (implement [P] groups, audit discovery, reviews, research)."
compatibility: "Claude Code (Agent tool). Other agents: same rules with their own subagent/worktree mechanism, or run sequentially."
metadata:
  author: "template"
  inspired-by: "obra/superpowers (MIT): dispatching-parallel-agents, subagent-driven-development, using-git-worktrees · mattpocock/skills (MIT): implement-spec"
user-invocable: false
disable-model-invocation: false
---

# Parallel agents

The golden rule stays the one in CLAUDE.md: two agents never write the same file in the same phase. This skill says how to honor it and still run as much at once as the work allows.

## 1. Parallel or sequential?

| Parallel | Sequential |
|---|---|
| `[P]` tasks in the same group (tasks.md already proved they share no files/state) | Tasks with a dependency edge, or touching the same files, migrations or shared config |
| Read-only work: research, clarify sweeps, audit discovery, the two reviewer fronts, alternative designs | Failures that may share a cause (fixing one may fix the others) — investigate together first |
| Independent failures in different modules, each with its own red loop | Exploratory debugging: nothing is known yet (`quality-protocols` §2 first) |
| `/audit` fixes in disjoint modules, one worktree each | `/audit` fixes in the same module |

Writers in parallel ONLY with one isolated worktree each. Readers need no isolation.

## 2. Dispatch

- **All independent dispatches go in the same message.** One dispatch per message runs them one after another.
- **Isolation for writers**: the Agent tool's worktree isolation when available; otherwise `git worktree add .worktrees/<NNN-name>-t013 -b <NNN-name>-t013` from the feature branch tip (`.worktrees/` is gitignored — confirm with `git check-ignore -q .worktrees/`). Each worktree is based on the current feature branch; the subagent confirms that before its first edit.
- **Prompt = pointers, not history.** A dispatch carries only:
  1. one line on where the task fits;
  2. the task ID and the paths to read first (`specs/NNN-name/tasks.md#T013`, spec/plan/contracts sections, handbook guide) — "these are your requirements; exact values come from them";
  3. interfaces or decisions from earlier tasks that those files don't know yet;
  4. constraints ("touch only these files", "no production code", the contract that binds it);
  5. the report contract (below).
  Never paste the session's history or earlier task summaries. Artifacts travel as file paths; large output is written to a file and returned as its path.
- **Subagents don't dispatch subagents** and implementers don't review their own work — review comes from GATE C / the reviewer agents.
- **Model per role — always set it explicitly** (an omitted model inherits the session's, usually the most expensive):

  | Role | Model |
  |---|---|
  | Transcribing code fully specified in tasks/templates (`/handbook-feature` scaffolds), single-file mechanical fixes | haiku |
  | Implementing from prose, multi-file integration, reviewers, research, audit discovery | sonnet (floor for anything multi-step) |
  | Architecture, GATE A on large/risky features, final review of a large or subtle diff, a fix that failed twice | opus |

  Turn count beats token price: a cheap model that needs 3× the turns costs more.

## 3. Report contract

Every subagent ends with:

```
STATUS: DONE | DONE_WITH_CONCERNS | NEEDS_CONTEXT | BLOCKED
COMMITS: <sha7> <message>  (writers only)
TESTS: <command> → <N passed, 0 failed>
NOTES: <≤5 lines: concerns, decisions taken, what it could not verify>
```

| Status | You do |
|---|---|
| DONE | Integrate (§5) |
| DONE_WITH_CONCERNS | Read the concerns; resolve or file them as Q-IDs before integrating |
| NEEDS_CONTEXT | Answer and resume the same agent; never guess for it |
| BLOCKED | Stop that dependency line; independent `[P]` work may finish; file a Q-ID with task ID + file + error |

## 4. While they run

Keep doing local work (tasks.md marks, handoff, next dispatch). When idle, wait in bounded stretches (5–10 min), then post one status line and check for agents that finished without reporting. Never poll in a tight loop.

## 5. Integrate and verify

1. Read each report. Check the claim against the diff (`git -C <worktree> log --oneline`, `git diff`), not against the report (`quality-protocols` §3).
2. Look for conflicts: same file or same symbol touched by two agents → integrate one, re-run the other on top.
3. Merge each finished worktree branch into the feature branch in task order (`git merge --no-ff <branch>`), resolving nothing silently.
4. Run the full suite, build and lint on the merged result. Red → `quality-protocols` §2 on the merged tree; the worktrees stay until it is green.
5. Spot-check: agents make systematic errors (same wrong assumption in every output).
6. Mark tasks `[X]` only now, then the impact check (`code-review-graph update --brief`).
7. Remove only worktrees you created, only after their branch is merged and `git -C <worktree> status --porcelain -uall` prints nothing. Anything listed there exists nowhere else — follow `/finish-branch` §"Never-committed files".
