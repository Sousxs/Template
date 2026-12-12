---
name: "architecture-review"
description: "Find deepening opportunities (shallow modules, leaky seams, untestable code) in the hottest parts of the codebase, present them as an HTML report, then grill the one the user picks into a refactor feature."
argument-hint: "[module, dir or pain point]  ·  empty = hot spots from git history"
compatibility: "Claude Code (subagents, code-review-graph MCP). Other agents: same steps sequentially."
metadata:
  author: "template"
  inspired-by: "mattpocock/skills (MIT): improve-codebase-architecture, codebase-design"
user-invocable: true
disable-model-invocation: true
---

# /architecture-review — deepening, not redesign by stealth

`/audit` loops never redesign architecture. This skill only *proposes*; anything accepted becomes a feature through Spec mode (or a handbook PR when it changes the shape every project shares — principle 4).

## User Input

```text
$ARGUMENTS
```

## Vocabulary (use these words exactly)

| Term | Meaning |
|---|---|
| **Module** | Anything with an interface and an implementation: function, class, service, feature folder, vertical slice |
| **Interface** | Everything a caller must know: signature, invariants, ordering, error modes, config, performance |
| **Depth** | Behavior a caller gets per unit of interface learned. **Deep** = small interface, lots behind it; **shallow** = interface nearly as complex as the implementation |
| **Seam** | Where an interface lives; the place behavior can change without editing there. Tests live at seams |
| **Adapter** | A concrete thing filling a seam (EF repository, in-memory fake, HTTP client) |
| **Leverage** / **Locality** | What depth gives callers (more per call) / maintainers (change and bugs concentrate in one place) |

Principles:
- **Deletion test**: imagine deleting the module. Complexity vanishes → it was a pass-through. Complexity reappears in N callers → it earns its keep.
- **The interface is the test surface**: needing to test past it means the module has the wrong shape.
- **One adapter = hypothetical seam; two = real seam.** Don't add a seam nothing varies across.
- Testable shape: accept dependencies, return results instead of mutating, small surface.
- In handbook projects, `Base.*`, the layer order and the feature templates are the agreed seams — candidates work inside them unless the friction justifies a handbook PR.

## Steps

1. **Scope** (YAGNI — depth pays off where code keeps changing): the user's direction if given; otherwise hot spots from `git log --oneline --name-only -n 300` (files and folders that keep showing up). Scattered history → widen.
2. **Context**: constitution, handbook principles, the specs of the hot areas, `audits/REFACTOR-LOG.md` (items marked REJECTED are not re-proposed unless the friction grew).
3. **Explore** (read-only subagent, sonnet, structural questions via code-review-graph: `get_architecture_overview_tool`, `query_graph_tool` callers/callees/tests_for): note friction, not checklist hits —
   - one concept that needs a hop through many small modules to understand;
   - shallow modules; pure functions extracted for testability while bugs live in how they're called;
   - coupling that leaks across seams; code untestable through its current interface.
4. **Report**: one self-contained HTML file at `$TMPDIR/architecture-review-<timestamp>.html` (`$env:TEMP` on Windows), outside the repo. Tailwind and Mermaid from CDN. One card per candidate: files · problem · proposed change in plain words · benefit (locality, leverage, which tests get simpler) · before/after diagram · strength badge (`Strong`, `Worth exploring`, `Speculative`). End with **Top recommendation** and why. Open it (`start`/`open`/`xdg-open`) and give the absolute path. No interfaces proposed yet.
5. Ask: "Which of these do you want to explore?"
6. **Grill the pick** (`/grill` rounds): constraints, what sits behind the new seam, which tests survive, migration path (expand → migrate in batches → contract for wide changes). To compare interfaces, dispatch 2–3 subagents in parallel, each designing a radically different interface; compare on depth, locality and seam placement.
7. **Outcome**:
   - accepted → feature brief for `/speckit-specify` (a refactor feature with ACs = behavior unchanged + the testability gained), or a handbook PR first if the change alters the shared shape;
   - rejected with a reason a future review needs → `audits/REFACTOR-LOG.md` row `REJECTED: <candidate> — <reason>`;
   - rejected for "not now" → nothing recorded.
