---
name: sprint-planning
description: Use when the owner picks several items from a roadmap, spec, backlog or idea list and asks to put them into a sprint, a work round, or "what we do this round" (e.g. "put these into a sprint", "ลงเป็น sprint", "รอบนี้ทำพวกนี้"), or when a sprint doc already exists and an item finishes or the next item should start.
argument-hint: "[items or source to plan from]"
---

# Sprint planning

## Overview

A sprint doc is a **scope contract**, not a design. It records which items the owner picked, in what order, what each one covers and leaves out, and what the codebase already has or lacks for it. Every design decision stays open until that item's own design conversation, which happens **one item at a time**.

The failure this skill prevents: writing a sprint doc that quietly decides the design (tables, slots, units, screens), adds work the owner did not pick, or rewrites the roadmap it came from.

Other skills named here (`process-flow`, a brainstorming/design skill, a planning skill) are optional helpers: use one when the session has it; when it doesn't, do that step yourself as described. Nothing here requires a particular plugin.

## Before writing

1. Read the source the owner picked from (roadmap, spec, backlog). Do not change it.
2. For each picked item, read the code and data it would touch. Note:
   - what already exists that the item builds on (file/function names),
   - prerequisites the item needs that do not exist yet,
   - parts of the item the current data cannot support yet.
3. Check the repo's doc conventions (where specs live, language of docs). Put the sprint doc next to them, e.g. `docs/sprints/YYYY-MM-DD-sprint-N.md` or the project's existing equivalent.

## The sprint doc: its parts, in order

1. **Title and date**, and one line naming the source the items came from and saying everything else stays there.
2. **How each item runs**: one line saying each item goes through its own design → owner approval → plan → build, one at a time, in the table's order.
3. **Status table**: `# | Item | Status`, with status `todo`, `designing`, `approved`, `building`, `done`, or `owner to decide`. `#` is the item's own number or ID in the source (roadmap item 3 stays `3`; a proposed addition gets a letter `A`, `B`, …), never a renumbering, so the owner can say "item 3" and mean the same thing everywhere.
4. **One section per item**, each with exactly:
   - **What it is**: one or two sentences in the owner's terms.
   - **Builds on**: what exists today (paths, tables, functions).
   - **In / Out**: what this sprint covers, and what is left out with the reason (usually a missing prerequisite). Out items name where they stay.
   - **Open for design**: the questions this item's design must answer. Questions only, no answers.
5. **Proposed additions** (only if the code showed a missing prerequisite): each one marked "proposed by the agent, needs owner OK", with why it is needed. It is not in the status table until the owner agrees.

## Item kinds

| Owner said | In the doc |
|---|---|
| "do X" | Item with status `todo` (the first one `designing` once you start it) |
| "maybe X, explain first" | Item with status `owner to decide`; explain it in the reply in plain words with one small worked example, then ask |
| "leave the rest" | Not listed; the source keeps it, untouched |
| A part of X the data cannot support yet | X's **Out** line, naming the prerequisite |
| A prerequisite you discovered | **Proposed additions**, never silently in the table |

## After writing

- Reply in the owner's language: the table, what you moved to Out and why, any proposed additions as a question, and anything the owner must decide.
- Do not commit unless the owner asks.
- Then go straight on to running the sprint (below), in the same reply. Do not stop and wait to be told to start the first item.

## Running the sprint — continue on your own

Keep the sprint moving without being told the next step. The owner's decisions and approvals are the only stops; everything between them you start yourself.

1. **Design the next item.** Take the first item in table order whose status is `todo` or `designing` (skip `owner to decide`), set it to `designing`, and start its design:
   - it has actors, steps or decisions (most features) → run the `process-flow` skill on it, passing the item's section (What it is, Builds on, In / Out, Open for design) as the requirement;
   - otherwise (pure data, wording, config, visual polish), or `process-flow` is not available → a brainstorming/design skill if the session has one, else ask the owner **one open question** about why or how they will use it and continue from the answer.

   Proposed additions the item depends on are designed together with it once the owner OKs them; their questions join the item's open questions.
2. **Owner approves the design** → set the status to `approved` and make sure the item's section has an `**Approved design**` part: the flow summary, the decisions with their date, and the acceptance criteria (`process-flow` writes this itself when it runs on a sprint item).
3. **Plan and build that item.** Plan with a planning skill if the session has one, else a short numbered plan in the reply; build with the project's usual process. Status `building`, then `done` once its acceptance criteria pass. Commits and PRs only as the owner has said.
4. **Next item** → back to step 1. When every item is `done` or `owner to decide`, reply with the final table and stop.

As items move, update the status table in the same doc; do not start a new doc for the same sprint.

## Common mistakes

| Mistake | Fix |
|---|---|
| Sections that specify tables, columns, UI slots or unit rules | Move them to **Open for design** as questions |
| Adding a discovered prerequisite as sprint item #1 | Put it under **Proposed additions** and ask |
| Marking or editing the source roadmap | Leave it as it was; the sprint doc points to it |
| Deciding a "maybe" item for the owner | Status `owner to decide`, explanation, question |
| Designing all items up front | One item at a time, in table order |
| Stopping after the doc, waiting to be told to start | Go on to the first item's design in the same reply |
