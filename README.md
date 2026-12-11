# ez — Claude Code AI agents kit

Project-agnostic skills and agents for [Claude Code](https://claude.com/claude-code), packaged as the `ez` plugin.
Call a skill by its name, e.g. `/handoff`. If another plugin has a skill with the same name, use `/ez:<skill>` instead.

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
| `/process-flow [requirement]` | Turns a requirement into a BPMN-style swimlane (one lane per actor, yes/no decisions, open questions with recommended answers) before any code is written, iterates until the owner approves, then offers a BPMN 2.0 file and Given/When/Then acceptance criteria. Draws inline in the Claude desktop app; falls back to Mermaid elsewhere. |
| `/sprint-planning [items or source]` | Turns the items the owner picked from a roadmap, spec or backlog into a sprint doc that is a scope contract, not a design: status table, per item what it builds on, in/out with reasons, and open design questions. Discovered prerequisites become proposed additions for the owner to approve. Leaves the source untouched; items are designed one at a time. |

## Layout

```
.claude-plugin/
  plugin.json        # plugin name "ez" → optional /ez: prefix
  marketplace.json   # lets others install it with `plugin marketplace add`
skills/
  <skill>/SKILL.md   # one folder per skill, plus any scripts it bundles
```
