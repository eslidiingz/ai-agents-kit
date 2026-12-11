---
name: process-flow
description: Turn a requirement into a BPMN-style swimlane process workflow (lanes per actor, pill start/end, task boxes, yes/no decision diamonds) rendered inline, so the owner can decide the workflow BEFORE any code is written. Lists open questions with recommended answers, iterates until approved, then offers to save a real BPMN 2.0 file and to turn the flow into acceptance criteria. Use whenever the user says "วาด BPMN", "swimlane", "process flow", "workflow ก่อนโค้ด", "แปลง requirement เป็น flow", "flowchart", "วาด flow", "ขั้นตอนการทำงาน", "ใครทำอะไรต่อจากใคร", or hands over a feature request / spec / issue and wants to see how it should work step by step before implementation — even if they don't say "BPMN". Not for the states of one screen, component or record status (use state-diagram), sequence diagrams, ER diagrams, architecture boxes, or charts of data.
argument-hint: "[requirement text, spec path, or issue]"
---

# process-flow — requirement to swimlane, before coding

The point of this skill is a **decision tool**, not documentation. The owner looks at the
swimlane, spots the branch nobody defined, answers the open questions, and approves a workflow.
Only then does anyone write code. So the diagram must be honest about gaps (open questions,
unlabelled outcomes) rather than papering over them.

- Write all owner-facing output (diagram labels, open questions, legend, summaries) in **Thai**,
  short and plain. Keep technical identifiers (status codes, field names) in `code`.
- Other skills, agents and tools named here (subagents, `sprint-planning`, `state-diagram`, the visualize tools) are
  optional: use one when the session has it, otherwise follow the fallback given in that step.
- **Never start implementing inside this skill.** Coding begins only after the owner approves,
  and then through whatever process the project uses (see step 6).

## Asking the owner — choice boxes

Every question to the owner (open questions, "maybe" items, proposed additions, approvals,
decisions before building) is asked the same way:

- **The session has a choice tool** (e.g. `AskUserQuestion`) → ask with it, not as a list in prose:
  - one question per decision, self-contained (the dialog may cover the chat): what is being
    decided and why it matters, in one or two short sentences;
  - 2–4 options, each with a one-line description of what it means or trades off. The
    **recommended** option comes first and its label ends with " (แนะนำ)". Don't add an
    "อื่นๆ / other" option: the tool's own free-text answer lets the owner type their own;
  - a question with no recommendation (you need the owner's input, e.g. how they will use it):
    2–4 likely answers, none marked;
  - at most 4 questions per call, most important first; ask the rest in the next call once those
    are answered;
  - put the diagram, table or explanation in the chat text **before** the call, so the owner can
    look at it while answering.
- **No choice tool** (e.g. a headless run) → a numbered list in text, each question with
  **แนะนำ:** and a one-line reason, and say the owner can reply "ตามที่แนะนำ" or name only the
  ones they change.

## Workflow

### 1. Read the requirement

Sources: the chat message, a spec file path, an issue/feature-request code, a ticket, or an item
of a sprint doc (written by `sprint-planning`): there, What it is / Builds on / In / Out are the
requirement and its Open for design questions are your starting open questions.
If the requirement is really one thing's states (a screen, a component, a status lifecycle) rather
than actors handing work to each other, say so and use `state-diagram` instead.
If the flow changes **existing** behaviour, ground it in reality first: what the code does now,
what was decided before (project memory, decision notes, existing diagrams). Keep this brief.
For anything bigger than 1–2 file reads, delegate the lookup to an exploration/analyst subagent
(e.g. `Explore`, or an analyst agent if the project defines one) and ask for a short summary of
current behaviour, actors, and the rules/numbers involved — so the main conversation stays clean.

### 2. Extract the model

Build this table in your head (or show it if the requirement is messy):

| Element | What to capture |
|---|---|
| Lanes | One per actor: a human role (CS, ลูกค้า, ช่าง, แอดมิน) or the system (ระบบ). 2–4 lanes. Merge minor actors rather than adding a 5th lane. |
| Trigger | What starts the flow, and in which lane. |
| Tasks | Verb-first, short: "กดสร้างลิงก์", "ออกลิงก์ใหม่". One action per box. |
| Decisions | A question ending in `?` with **exactly two** outcomes ใช่ / ไม่. A 3-way choice becomes two chained diamonds. |
| Rules | The number or condition behind each decision (7 วัน, 24 ชม., status values). Goes in the legend, not the box. |
| Loops | Where a path returns to an earlier step (retry, re-request, re-submit). |
| End states | Every distinct outcome the actor experiences. Multiple ends are fine. |

### 3. List open questions

Anything the requirement does not define is a question, numbered, each with a **recommended
answer** and a one-line reason. Typical gaps: a decision branch with no outcome, who handles an
error, timeouts/expiry, what happens on repeat, permissions, what the other actor sees.
Ask them as in **Asking the owner**, right after the diagram (step 4) so the owner sees it while answering. Where a branch is undefined, still draw it and
end it in a box labelled `?` + the question number (e.g. "ยังไม่กำหนด (ข้อ 2)"), so the gap is
visible on the picture.

### 4. Render the swimlane

Render with `mcp__visualize__show_widget` (call `mcp__visualize__read_me` with
`modules: ["diagram"]` first, silently). Follow `references/svg-template.md` exactly — it holds
the lane math, node sizes, edge-routing rule, theme classes and a copy-ready skeleton, so every run
looks the same as the reference the owner approved.

Notation (the owner's standard — do not deviate):

- **Lanes are vertical columns**, one per actor, with a header cell on top.
- **Pill** = start/end. **Rounded rectangle** = task (title + optional muted subtitle).
  **Diamond** = decision, phrased as a question ending in `?`.
- Every edge leaving a diamond carries a text label **ใช่** or **ไม่**.
- Connectors are **orthogonal** and **all one neutral colour** — loop-backs included. A loop is an
  arrow back to the step it re-enters, never a ↻ glyph and never a coloured line.
- Neutral, theme-aware fills (light + dark). Only end/outcome pills may use a calm success tint.
  Colour never carries meaning on its own — the shape and the text do.
- ≤ ~12 nodes per diagram. Bigger flows: one overview diagram, then one diagram per sub-flow,
  with a sentence of prose between them.

Under the diagram (in the chat text, not inside the widget), add a short Thai legend of the rules:
bullets, one fact per bullet, ≤ 80 characters per line, grouped under small headings when there
are several topics, in the order the flow happens.

#### Checklist before calling show_widget

- [ ] Every diamond has both outgoing edges, labelled ใช่ and ไม่.
- [ ] Every path reaches an end pill (or an explicit "ยังไม่กำหนด" box tied to an open question).
- [ ] All connectors use the same class/colour; no `stroke="#..."` on any edge.
- [ ] No meaning conveyed by colour alone.
- [ ] Every Thai label fits its box (width estimate in the template); no edge crosses a box or label.
- [ ] viewBox width is 680; height = lowest element + ~30.

### 5. Iterate until approved

Ask the owner to answer the open questions (see **Asking the owner**). Once none are left, ask for
approval the same way: "อนุมัติ flow นี้ (แนะนำ)" / "ขอแก้" (the owner types what to change). Redraw the whole
diagram after each round (do not patch in prose). Keep a running list of decisions made. Stop when
the owner says the flow is approved — then give a one-paragraph Thai summary of the final flow and
the decisions.

### 6. After approval — offer two things

**(a) Save as a real BPMN 2.0 file.** See `references/bpmn-export.md`. Where to save is
project-specific: if the current project defines a diagrams folder or rule (its CLAUDE.md, README,
or an existing `*.bpmn` in the repo), follow it; otherwise **ask the owner where to save**. Write the
file through whatever agent/process the project's routing rules require for that directory (if the
project has routing rules, follow them; if not, write it directly).

**(b) Turn the flow into an implementation brief.** For each decision branch and each end state,
write acceptance criteria in Given/When/Then form (Thai), plus the rules/numbers from the legend,
plus the resolved open questions. This brief is what goes to the implementer — not the picture.

**When the flow is a sprint item:** do (b) without asking — write it into that item's section of the
sprint doc under `**Approved design**` (one-paragraph summary, decisions with today's date, the
acceptance criteria), set the item's status to `approved`, then hand straight back to the sprint:
its next step is planning and building that item. Still offer (a).

Otherwise offer both; do neither without a yes.

### 7. Fallback when show_widget is unavailable

Output a Mermaid `flowchart TB` with one `subgraph` per lane (pill `([...])`, task `["..."]`,
diamond `{"...?"}`, edges `-->|ใช่|` / `-->|ไม่|`, no `style`/`classDef`/`linkStyle`), plus a small
ASCII sketch of the lanes so it still reads in a plain terminal. Example in
`references/example-leave-request.md`.

## Reference files

- `references/svg-template.md` — read every time before drawing: layout math, sizes, routing, skeleton.
- `references/example-leave-request.md` — a complete worked example (extraction, open questions,
  SVG, legend, Mermaid fallback). Read it the first time in a session to calibrate the style.
- `references/bpmn-export.md` — read only after approval, when saving a `.bpmn` file.
