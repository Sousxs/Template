---
name: "finish-branch"
description: "Close a feature branch after GATE C: verify the exact tree, then merge locally, open a PR, or keep it — the user chooses. Cleans up only what the agent created; never deletes never-committed files."
argument-hint: "[base branch]  (default: the branch NNN-name forked from, usually main)"
compatibility: "Any agent with git. PR creation via gh CLI when available."
metadata:
  author: "template"
  inspired-by: "obra/superpowers (MIT): finishing-a-development-branch, using-git-worktrees · mattpocock/skills (MIT): pr"
user-invocable: true
disable-model-invocation: true
---

# /finish-branch

## User Input

```text
$ARGUMENTS
```

## 1. Verify the tree you will integrate

Definition of Done (`AGENTS.md`) must hold. Run on this exact tree, now: build, full test suite, lint (`PROJECT-COMMANDS.md`) and the full traceability check with commits: `pwsh -NoProfile -File .specify/scripts/powershell/check-traceability.ps1 -BaseBranch <base>`. Any red → report it and stop; the menu comes after green.

## 2. Detect the environment

```bash
git rev-parse --git-dir; git rev-parse --git-common-dir   # differ → you are in a linked worktree
git rev-parse --show-toplevel                             # keep: cleanup needs it after cd
git status --porcelain -uall                              # never-committed files
```

## 3. Confirm the base

The base is what `NNN-name` forked from (usually `main`). Not known for sure → ask "This branch split from <guess> — correct?". Merging into the wrong base is expensive to undo.

## 4. Present exactly these options

```
Implementation verified (<suite summary>). What would you like to do?

1. Merge into <base> locally
2. Push and open a Pull Request
3. Keep the branch as it is

Which option?
```

Detached HEAD (externally managed worktree): offer only "Push as a new branch and open a PR" and "Keep as is". Wait for the answer — integration is the user's decision.

## 5. Execute

**1 · Merge locally**: from the main checkout, `git switch <base>` → `git pull` → `git merge --no-ff <branch>` → build + full suite on the merged result. Red → stop; branch and worktree stay. Green → cleanup (§6), then `git branch -d <branch>`.

**2 · Push + PR**: `git push -u origin <branch>`; open the PR with `gh pr create` (or the URL git prints) filling `.github/PULL_REQUEST_TEMPLATE.md`:
- *O que muda*: smallest view that makes the point — pseudocode, call tree, component/file tree, Mermaid or a diff sketch of the shape — plus two sentences.
- *Evidência*: before/after (failing → passing test run, output, screenshot for UI).
- *Risco de merge*: one-way or two-way door (migrations, deletes, contract changes are one-way) and blast radius from `code-review-graph detect-changes --brief`.
- *Pendências*: open Q-IDs from handoff.md and medium/low findings logged in `audits/`.
Keep the worktree: PR feedback is fixed there. Report the PR URL.

**3 · Keep**: report "Keeping <branch>; worktree at <path>".

**Discard** exists only when the user asks for it in so many words. List branch, commits and worktree that will be destroyed and wait for the typed word `discard`. Then cleanup (§6) and `git branch -D <branch>`.

**Push rejected** = the remote moved. Fetch and investigate; force-push only on the user's explicit request.

## 6. Cleanup

- Normal checkout (git-dir = common-dir): nothing to remove.
- Worktree under `.worktrees/` (created by this repo's agents): from the main checkout, re-run `git -C <path> status --porcelain -uall`; empty → `git worktree remove <path>` then `git worktree prune`.
- Any other worktree belongs to the host tool — leave it.

### Never-committed files

A file `git status` lists in a worktree exists nowhere else — not in any branch, not in history. `rm`, `git clean`, `git stash`, `git checkout`/`git restore` and `worktree remove --force` all destroy it. "Clean up" does not cover these files. Show the list and ask:

```
These files in <path> were never committed and exist nowhere else:
<list>

a. Commit them to <branch>, then remove the worktree
b. Move them to <main checkout>, then remove the worktree
c. Delete them permanently
d. Leave the worktree as it is
```

Act only on the answer. No answer = (d). Never pick (c) for the user.
