---
name: state-diagram
description: Turn a requirement into a state diagram of ONE thing — a screen, a component (e.g. a picker, an upload button, a form) or a record's status lifecycle — showing every state it can be in, what the user sees in each, and which event moves it to which state, rendered inline so the owner can decide the behaviour BEFORE any code is written. Checks every state against every event, so missing cases (fail, cancel, reload, double click, back) show up as open questions with recommended answers; iterates until approved, then turns it into acceptance criteria. Use when the user says "state diagram", "แผนภาพสถานะ", "วาด state", "state machine", "สถานะของ…", "หน้านี้มีกี่สถานะ", "lifecycle ของ status", "ปุ่มนี้เปลี่ยนสถานะยังไง", or hands over a UI/status requirement and wants to see its states before implementation. Not for flows where several actors hand work to each other (use process-flow), sequence diagrams, ER diagrams or charts.
argument-hint: "[thing whose states to map, or requirement]"
---

# state-diagram — one thing's states, before coding

A **decision tool**, not documentation. process-flow answers "who does what after whom"; this
skill answers "what state can this one thing be in, what does the user see there, and what moves it".
The owner looks at the picture, spots the event nobody defined (what if the upload fails while a
photo already exists?), answers the open questions, and approves. Only then does anyone write code.

- Write all owner-facing output (labels, open questions, legend, summaries) in **Thai**, short and
  plain. Keep technical identifiers (status codes, field names, query params) in `code`.
- Other skills, agents and tools named here (subagents, `sprint-planning`, `process-flow`, the
  visualize tools) are optional: use one when the session has it, otherwise follow the fallback given
  in that step.
- **Never start implementing inside this skill.**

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

Sources: the chat message, a spec, a ticket, a screenshot, or an item of a sprint doc (written by
`sprint-planning`): there, What it is / Builds on / In / Out are the requirement and its Open for
design questions are your starting open questions.
If the thing already exists, ground it in reality first: the component's props/state, the status
enum, the API it calls, what a reload or deep link does today. For more than 1–2 file reads, delegate
the lookup to an exploration subagent if the session has one and ask for a short summary.

If the requirement is really several actors handing work to each other, say so and use
`process-flow` instead (or both: process-flow for the hand-offs, this skill for one screen in it).

### 2. Extract the model

| Element | What to capture |
|---|---|
| Subject | The one thing whose states these are ("ช่องรูปโปรไฟล์", "สถานะคำสั่งซื้อ"). One subject per diagram. |
| States | Noun-ish names of where it is ("ยังไม่มีรูป", "กำลังอัปโหลด", "มีรูปแล้ว"), each with a subtitle: what the user sees or can do there ("ปุ่มกดไม่ได้"). 2–6 states. |
| Entry | How it is first shown ("เปิดหน้าโปรไฟล์") and which state that lands in; one entry per distinct starting condition (deep link, existing data). |
| Events | What moves it: a user action ("เลือกรูป"), a result ("สำเร็จ", "ล้มเหลว"), time ("หมดเวลา"), or outside data ("มีรูปเดิม"). Short, verb or outcome first. |
| Transitions | state + event → state. When the target depends on a condition, it is two transitions, each with the condition in its label ("ล้มเหลว · มีรูปเดิม"). |
| Goal state | The state the subject exists to reach (usually one). Gets the calm green tint. |
| End states | Only for lifecycles that really end (cancelled, archived). UI components usually have none. |
| Rules | Limits and numbers behind events (file types, size, timeouts). Go in the legend, not the boxes. |

### 3. Check every state against every event

Build a **state × event matrix**. Every cell must be exactly one of:
`→ <state>`, `อยู่ที่เดิม` (with what the user sees, if anything), `เกิดไม่ได้` (and why, e.g. button
disabled), or `? ข้อ N` — an open question.

Always try these events on every state, even if the requirement never mentions them: fail / error,
cancel, back or leave the page, reload, double click / submit twice, timeout or slow network,
no permission, data changed elsewhere (another tab, another user), and every entry condition
(deep link, existing data, empty data).

Each `?` becomes an open question with a **recommended answer** and a one-line reason. Show the
matrix in the chat (it is how the owner sees the gaps), then ask the questions as in **Asking the
owner**. An undefined transition is still drawn: an arrow from the state to a small box
"ยังไม่กำหนด (ข้อ N)", so the gap is visible on the picture.

### 4. Render the diagram

Render with `mcp__visualize__show_widget` (call `mcp__visualize__read_me` with
`modules: ["diagram"]` first, silently). Follow `references/svg-template.md` exactly: grid, sizes,
ports, corridors, label placement and a copy-ready skeleton.

Notation (do not deviate):

- **Pill** = entry ("เปิดหน้าโปรไฟล์"). **Rounded rectangle** = state (title + subtitle of what the
  user sees). End states of a lifecycle are pills too.
- Every arrow carries a **text label**: the event, plus the condition when it decides the target.
- Connectors are **orthogonal** and **all one neutral colour**. Forward moves run left → right
  between neighbours; moves back or skipping a state run through a corridor above or below the row.
- Neutral, theme-aware fills (light + dark). Only the goal state may use the calm green tint.
  Colour never carries meaning on its own — the text does.
- ≤ 6 states per diagram. More: split by sub-state (one diagram for the overall status, one per busy
  state), with a sentence between them.

Under the diagram (in the chat text, not inside the widget): the matrix from step 3 and a short Thai
legend of the rules — bullets, one fact each, ≤ 80 characters per line.

#### Checklist before calling show_widget

- [ ] Every state is reachable from an entry, and every state has a way out (or is an end state).
- [ ] Every arrow has a label; conditional targets are split into two labelled arrows.
- [ ] No two arrows share a port; no arrow crosses a box, a label or another arrow.
- [ ] All connectors use the same class; no `stroke="#..."` on any edge.
- [ ] Every label fits (width estimate in the template).
- [ ] viewBox width is 680; height = lowest element + ~26.

### 5. Iterate until approved

Ask the open questions (see **Asking the owner**). Redraw the whole diagram and matrix after each
round. Keep a running list of decisions. Once none are left, ask for approval the same way:
"อนุมัติแผนภาพสถานะนี้ (แนะนำ)" / "ขอแก้" (the owner types what to change). Then give a
one-paragraph Thai summary of the states and the decisions.

### 6. After approval

**(a) Acceptance criteria.** One Given/When/Then per matrix cell that matters: every `→` transition,
and every `อยู่ที่เดิม` / `เกิดไม่ได้` the user could notice (a disabled button, an error shown in place).
Plus the rules from the legend and the resolved questions.

**(b) Save the diagram** (Mermaid + matrix in a markdown file) where the project keeps such docs (its
CLAUDE.md, README or an existing diagrams/docs folder); otherwise ask the owner where.

**When the subject is a sprint item:** do (a) without asking — write it into that item's section of the
sprint doc under `**Approved design**` (summary, decisions with today's date, the matrix, the
acceptance criteria), set the item's status to `approved`, then hand straight back to the sprint: its
next step is planning and building that item. Still offer (b).

Otherwise offer both; do neither without a yes.

### 7. Fallback when show_widget is unavailable

Output a Mermaid `stateDiagram-v2`: declare each state as `state "ชื่อไทย" as Id` (ASCII ids), the
entry as `[*] --> Id : เหตุการณ์`, transitions `A --> B : เหตุการณ์`, no styling. Add the matrix and a
small ASCII sketch so it still reads in a plain terminal. Example in
`references/example-avatar-upload.md`.

## Reference files

- `references/svg-template.md` — read every time before drawing: grid, sizes, ports, corridors, skeleton.
- `references/example-avatar-upload.md` — a complete worked example (model, matrix, open questions,
  SVG, legend, acceptance criteria, Mermaid fallback). Read it the first time in a session.
