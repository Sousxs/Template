---
name: "quality-protocols"
description: "Binding implementation discipline in one place: TDD (no production code without a failing test), systematic debugging (root cause before any fix) and verification before done (fresh evidence before any [X] or 'done'). Applies during /speckit-implement and every /audit fix."
compatibility: "Any project with a test suite (commands in PROJECT-COMMANDS.md)"
metadata:
  author: "template"
  inspired-by: "obra/superpowers (MIT): test-driven-development, systematic-debugging, verification-before-completion · mattpocock/skills (MIT): tdd, diagnosing-bugs"
user-invocable: true
disable-model-invocation: false
---

# Quality protocols (binding)

Three iron rules. Each exists because breaking it is the most common source of rework.

## 1. TDD: no production code without a failing test that demands it

Per task (Txxx), one **vertical slice** at a time — one test, then the code it demands, then the next test. Writing every test of a task first and the code afterwards tests imagined shape, not behavior.

1. **Red**: smallest test expressing the task's acceptance criterion (use the AC scenario from spec.md). Run it. It MUST fail, and fail for the reason the AC names; if it passes or fails for another reason, the test is wrong or the behavior exists. Investigate before writing code.
2. **Green**: the MINIMUM code to pass (minimal-code ladder, `docs/padroes/principios.md`). Don't generalize beyond the test.
3. **Refactor**: with tests green, zero behavior change, scoped to the code this task touched. Structural refactors found along the way go to `audits/REFACTOR-LOG.md` (`/audit refactor`) or a new spec — never into this task.
4. Full suite (regression), not just the new test.
5. Commit test + implementation together: `feat: T013 <description>`.

**Where tests live**: at the module's public interface (the **seam** the AC exercises: endpoint, service method, screen). Tests and callers cross the same seam; a test that needs to reach past it signals a module with the wrong shape — log it for `/architecture-review`. In projects that follow the handbook: one integration test per write action and per authorization rule (`docs/padroes/backend/07-testes.md`); one Playwright spec per screen plus a line in `_visual.spec.ts` (`docs/padroes/frontend/08-testes-e-capturas.md`).

**Good tests**: one scenario per test with the scenario in the name ("inactive user login is rejected"); deterministic (no uncontrolled network, clock or random); cover the AC's error path; expected values from an independent source of truth (a known literal, a worked example, the spec).

**Rejected test shapes** (each passes while the behavior is broken):

| Shape | Tell | Instead |
|---|---|---|
| Implementation-coupled | Mocks an internal collaborator, tests a private method, or verifies through a side channel (querying the DB instead of the API) | Assert through the public interface |
| Tautological | The assertion recomputes the expected value the way the code does (`expect(sum(a,b)).toBe(a+b)`) | Literal or worked example from the spec |
| Mock drift | A boundary mock returns or raises what the real dependency never would | Take mock behavior from a recorded response, the dependency's docs/types or a contract test |

Forbidden: implementation first with back-filled tests; weakening or deleting a failing test to make the build pass; marking `[X]` with any test red.

## 2. Systematic debugging: no fix without a root cause

On any test, build, runtime or performance failure, in order. Skipping a phase needs a stated reason.

1. **Build a feedback loop** — the phase that decides everything else. You need ONE command that is:
   - **red-capable**: drives the real code path and asserts the user's exact symptom (not "didn't crash");
   - **deterministic**: same verdict every run;
   - **tight**: seconds, not minutes;
   - **agent-runnable**: no human in the loop.

   Try in this order: failing test at the seam that reaches the bug → HTTP script against the dev server → CLI with fixture input diffed against a known-good snapshot → Playwright script asserting DOM/console/network → replay of a captured payload → minimal harness (one service, faked deps) → fuzz loop (1000 random inputs) → `git bisect run` between a good and a bad commit → differential run (old vs new version/config).
   Intermittent bug: raise the reproduction rate (loop the trigger 100×, parallelize, add stress, narrow timing) until it is debuggable.
   Phase done = you have run the command and seen it red. No loop possible → STOP, list what you tried, ask for an environment, a redacted artifact (log, HAR, dump) or permission to instrument. Reading code to build a theory before the loop exists is the failure this phase prevents.
2. **Reproduce and minimize**: confirm it is the reported symptom, not a neighbor. Cut inputs, callers, config and steps one at a time, re-running after each cut, until every remaining element is load-bearing.
3. **Pattern check**: same root cause elsewhere (copy-pasted logic, sibling modules, other callers)? List all sites before fixing one.
4. **Hypothesize**: 3–5 ranked, falsifiable hypotheses ("if X is the cause, changing Y makes the bug disappear"). A hypothesis without a prediction is discarded. Share the list before testing; proceed with your ranking if no answer.
5. **Instrument**: one probe per prediction, one variable at a time. Debugger/REPL before logs; logs only at the boundaries that separate hypotheses, every line tagged with a unique prefix (`[DEBUG-a4f2]`). Multi-layer flow (API → service → DB): log what enters and leaves each boundary, run once, find WHERE it breaks. Performance: measure a baseline first, then bisect — no number, no finding.
6. **Minimal fix at the origin**, test-first (rule 1): the minimized repro becomes the failing regression test at a seam that exercises the real bug pattern. No such seam → write that down as a finding (`/architecture-review`); a test at a seam too shallow to replicate the bug gives false confidence. Sibling sites in the same commit only if same root cause.
7. **Verify and clean up**: original loop green, full suite green, `grep` the `[DEBUG-` prefix returns nothing, throwaway harnesses deleted, and the confirmed hypothesis stated in the commit message.

Three failed attempts on the same bug — or each fix surfacing a new failure somewhere else — = STOP. The problem is your model of the system: re-read spec, plan and contracts, question the architecture assumption, or raise a possible spec gap in the handoff Q-table.

Commands and output you show carry `<REDACTED>` in place of any secret; build loops against env vars.

Forbidden: catch-and-swallow, retries, sleeps or condition tweaks that hide a symptom; two unrelated bugs in one commit; "works now, don't know why".

## 3. Verification before done: no claim without fresh evidence

Before marking `[X]`, declaring a gate passed, answering a handoff question, or saying something works:

1. **Run it now**: tests, build, the actual command or endpoint. Output from before your last edit is stale.
2. **Read the output**: exit code, counts, warnings.
3. **Verify the claim, not the neighborhood**:

   | Claim | Evidence required | Not enough |
   |---|---|---|
   | Tests pass | Full suite: N passed, 0 failed, N as expected | A filtered run, an earlier run |
   | Build clean | Build exit 0 | Lint green |
   | Lint clean | Linter output, 0 warnings | Build green |
   | Bug fixed | The original symptom re-run, green | "Code changed" |
   | Regression test works | Seen red before the fix, green after | Passes once |
   | Subagent finished | `git diff`/`git log` shows the change, checked by you | The subagent's report |
   | AC met | The AC scenario executed (e.g. call with a missing ID → 404) | Tests green in general |

4. **Record one line of evidence**: command + result (task note, handoff answer or audit log).

Failure at any step = NOT done. Go to rule 2 and report the actual state with the failure output. "Should work now", "probably", "seems to" and a "Done!" before running anything are the signal to stop and verify.
