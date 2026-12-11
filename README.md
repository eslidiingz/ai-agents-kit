# ez — Claude Code AI agents kit

Project-agnostic skills and agents for [Claude Code](https://claude.com/claude-code), packaged as the `ez` plugin.
Call a skill by its name, e.g. `/handoff`. If another plugin has a skill with the same name, use `/ez:<skill>` instead
(for example, `/ez:sprint-planning` when a product-management plugin is also installed).

The skills need no other plugin. When one is installed (e.g. superpowers for brainstorming or planning), they use it;
when not, they do that step themselves.

## Install

Add the marketplace first, then install the plugin:

```bash
claude plugin marketplace add eslidiingz/ai-agents-kit
claude plugin install ez@ai-agents-kit
```

Start a new Claude Code session afterwards to pick up the skills.
Working from a local clone instead? Use the clone's path in place of `eslidiingz/ai-agents-kit`.

> `Plugin "ez" not found in marketplace "ai-agents-kit"` usually means the `marketplace add` step was skipped.

> Installed it earlier as `ez@ez-starter-kit`? The marketplace was renamed. Remove the old one, then install again as above:
>
> ```bash
> claude plugin uninstall ez@ez-starter-kit
> claude plugin marketplace remove ez-starter-kit
> ```

## Update

Refresh the marketplace, then update the plugin:

```bash
claude plugin marketplace update ai-agents-kit
claude plugin update ez@ai-agents-kit
```

Start a new Claude Code session afterwards to apply the update.
If the second command reports "already at the latest version", the plugin is up to date.

## Skills

| Skill | What it does |
|---|---|
| `/handoff [topic]` | Ends a session with a handoff file (done · open · blocked on you · env/ops · proposed order) and a ready-to-paste prompt for the next session, then replaces the handoff it started from (open items carry over). Each stream of work keeps one handoff, so parallel sessions never overwrite each other. Works with a single repo or a multi-repo workspace. |
| `/clear-handoff [days=7] [--all] [--dry-run]` | Cleans up old handoffs per stream: deletes every handoff older than `days` (a stream's newest too, once nobody has continued it that long) and superseded ones whose PRs are all merged/closed; open items carry over into the same stream's handoff that stays. Works without git. Also cleans up `next-session-*.md` files from older versions. |
| `/process-flow [requirement]` | Turns a requirement (or a sprint item) into a BPMN-style swimlane (one lane per actor, yes/no decisions, undefined branches shown on the picture) before any code is written. Asks its open questions as choice boxes, iterates until the owner approves, then offers a BPMN 2.0 file and Given/When/Then acceptance criteria — written straight into the sprint doc when the flow is a sprint item. Draws inline in the Claude desktop app; falls back to Mermaid elsewhere. |
| `/sprint-planning [items or source]` | Turns the items the owner picked from a roadmap, spec or backlog into a sprint doc that is a scope contract, not a design: status table (items keep their source numbers), per item what it builds on, in/out with reasons, and open design questions. Discovered prerequisites become proposed additions for the owner to approve. Leaves the source untouched. Then runs the sprint itself, one item at a time — see below. |
| `/state-diagram [thing or requirement]` | Maps the states of one thing — a screen, a component (picker, upload, form) or a record's status lifecycle — before any code: what the user sees in each state and which event moves it where. Checks every state against every event (fail, cancel, reload, double click, back…) so missing cases become choice-box questions with a recommended answer; once approved, writes Given/When/Then criteria (into the sprint doc for a sprint item). Draws inline in the Claude desktop app; falls back to Mermaid `stateDiagram-v2` elsewhere. |

## How a sprint runs

`/sprint-planning` writes the sprint doc and keeps going on its own; it only stops for your decisions.

1. **Design** the next item in table order: `/process-flow` for actors handing work to each other, `/state-diagram`
   for one screen, component or status with several states; otherwise a design skill if one is installed, or one
   question to you.
2. **You approve** the design → the item gets an `Approved design` part (summary, decisions, acceptance criteria)
   and status `approved`.
3. **Check before building**: anything the plan needs that the design did not decide is asked first. New
   dependencies, external or paid services and secrets always wait for your OK; when you said "go with the
   recommendations", the other calls are written under `Agent's calls` instead.
4. **Build** → status `building`, then `done` once its acceptance criteria pass → back to 1 for the next item.

Nothing is committed unless you ask.

## Questions to you — choice boxes

`/sprint-planning`, `/process-flow` and `/state-diagram` ask every question as a choice box when the session supports it
(e.g. the Claude desktop app):

- the recommended answer comes first, labelled **(แนะนำ)**, and every option has a one-line description;
- none of the options fit? Type your own answer in the box's free-text field;
- at most 4 questions per box, most important first; the rest follow once you answer;
- the diagram or table stays in the chat above the box, so you can look at it while answering.

Where there are no choice boxes (e.g. headless `claude -p`), the questions come as a numbered list with
**แนะนำ:** on each; reply "ตามที่แนะนำ" or name only the ones you change.

## Layout

```
.claude-plugin/
  plugin.json        # plugin name "ez" → optional /ez: prefix
  marketplace.json   # lets others install it with `plugin marketplace add`
skills/
  <skill>/SKILL.md   # one folder per skill, plus any scripts it bundles
docs/
  superpowers-comparison.md   # ez vs superpowers notes and improvement backlog
```
