# ez vs superpowers — comparison notes

Written 2026-12-11, comparing **ez 0.5.0** (this repo) with **superpowers 7.0.2**
(`claude-plugins-official`). Use it when improving the ez skills: re-check both versions first,
since either side may have changed.

## How they relate

- ez does not depend on superpowers. Every other skill an ez skill names (brainstorming,
  planning, design) is optional: used when the session has it, otherwise the step is done directly.
- They fit together: ez covers **choosing the work and deciding the flow**; superpowers is strongest
  at **building it correctly** (TDD, debugging, review, verification).

## Side by side

| | ez | superpowers |
|---|---|---|
| Scope | Several items per round: sprint doc → one item's flow at a time → plan/build → next item. Plus handoff across sessions. | One task at a time: brainstorming → design doc → writing-plans → execute (subagents or inline) → finish branch. |
| Design conversation | Swimlane drawing; every decision has ใช่/ไม่ branches; undefined branches are visible on the picture; every open question comes with a recommended answer. | One question per message; proposes 2–3 approaches with trade-offs; writes a design doc and runs a subagent "builder check" on it. |
| Artifacts | Sprint doc (status, in/out, proposed additions, `Approved design`, Given/When/Then), optional BPMN 2.0, handoff files. | `docs/superpowers/specs/…-design.md` and `docs/superpowers/plans/…md`, committed. |
| Approval gate | Owner approves the flow before any code. | HARD-GATE: nothing is built until the design doc is approved. |
| Language | Thai labels, questions and legends (owner's standard). | Follows the user's language. |
| Activation | Invoked by name or by matching triggers. | "You MUST use this before any creative work" — every task. |
| Implementation phase | None of its own; uses an available planning/TDD skill or the project's process. | Full set: TDD, systematic debugging, code review, worktrees, verification. |
| Across sessions | `handoff` / `clear-handoff`, one handoff per stream, parallel sessions safe. | None. |

## ez — strengths

- Visual flow a non-developer owner can decide on; gaps show on the picture, not buried in prose.
- Sprint-level view: several items, source roadmap untouched, discovered prerequisites proposed rather
  than added silently, items keep their source numbers.
- Light and opt-in; works alongside other plugins; does not commit design files on its own.
- Session handoff with carry-over of open items.

## ez — weaknesses (improvement backlog)

1. **No build discipline of its own.** Without superpowers, build quality depends on the project.
   Idea: a short built-in "build an approved item" step (tests from the acceptance criteria first,
   verify before marking `done`).
2. **No independent review of the design.** superpowers has a subagent builder check.
   Idea: after approval, have a fresh subagent read the `Approved design` + acceptance criteria and
   list what a builder would still have to ask; fall back to self-review without a subagent tool.
3. **Too many questions in one message.** Test run: proposed addition + "maybe" item + 7 flow
   questions in one reply. Idea: cap per message (e.g. the 3 that change the flow most), rest later.
4. **Swimlanes fit flows only.** Data-only, wording or visual items fall back to a design skill or
   one question. Idea: a lightweight non-flow design path inside sprint-planning.
5. **No approaches/trade-offs step.** process-flow draws one flow; it never offers 2–3 alternatives.
   Idea: when a decision has real alternatives, show them before drawing.
6. **Untested paths (as of 2026-12-11):** after flow approval → `Approved design` written → status
   `approved` → plan → build → next item; and the "keep source numbers" rule.
7. **Diamond label length** is only enforced in the SVG template; the Mermaid fallback produced
   long questions (e.g. "มีงานใกล้ครบกำหนดหรือเลยกำหนดแล้ว?"). Idea: apply the same ≤ 16-char rule.

## superpowers — strengths

- End-to-end discipline from design to finished branch (TDD, verification-before-completion).
- Explicit approaches with trade-offs; builder check before handing over the design.

## superpowers — weaknesses (what ez deliberately avoids)

- Heavy and mandatory on every task.
- One feature at a time; no sprint view.
- No visual flow.
- Always writes and commits files under `docs/superpowers/`.
- No cross-session handoff.

## Test evidence (2026-12-11)

Scratch todo-app project with a 4-item `ROADMAP.md`:
- `/ez:sprint-planning` alone wrote the sprint doc (roadmap untouched, item 4 left out, "maybe" item
  as `owner to decide`, due date proposed as addition A) and went straight on into `process-flow`
  for item 1 in the same reply.
- `process-flow` on a sprint item used the doc's Builds on / In-Out / open questions; without the
  visualize tools it fell back to Mermaid + ASCII, as specified.
