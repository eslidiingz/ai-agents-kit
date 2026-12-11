# State diagram SVG template (for `mcp__visualize__show_widget`)

Everything here is pre-computed so diagrams come out consistent. Re-derive nothing; plug numbers in.
Shapes, classes and text sizes are the same as process-flow's swimlane template; only the layout differs.

## Canvas and grid

- `viewBox="0 0 680 H"` — width 680 is fixed (renders 1:1 with CSS px). Never shrink it.
- States sit on a grid of **3 columns**, left → right in the order the subject usually moves:

| Column | State x | State width | Centre (cx) | Ports top/bottom (cx−40, cx, cx+40) |
|---|---|---|---|---|
| 1 | 30 | 160 | 110 | 70, 110, 150 |
| 2 | 260 | 160 | 340 | 300, 340, 380 |
| 3 | 490 | 160 | 570 | 530, 570, 610 |

- Gap between neighbouring states is 70 px (190→260, 420→490).
- 2 states: use columns 1 and 2. 4–6 states: a second row (below), main path on row 1.

## Rows and corridors (y values)

| What | y |
|---|---|
| Entry pill row (pill y 42–78, centre 60) | 60 |
| Entry line to a later state: horizontal at the pill's centre | 60 (label above at 48) |
| Top corridor of row 1 (moves back that enter from above) | 120 (label above at 108) |
| State row 1 (rect y 162–218, title 181, subtitle 201) | centre 190 |
| Bottom corridor 1 | 250 (label below at 264) |
| Bottom corridor 2 | 300 (label below at 314) |
| State row 2, if needed (rect y 372–428) | centre 400; its corridors 460 / 510 |

`H = lowest label or box + ~26` (one row with two bottom corridors ⇒ 340).

## Node sizes (keep identical across a diagram)

| Node | Shape | Size | Notes |
|---|---|---|---|
| Entry | `<rect rx="18">` pill | h 36, w 120–150, centred on its column | `class="box"`; label = how the subject is first shown |
| State | `<rect rx="8">` | w 160, h 56 | title `th` at cy−9, subtitle `ts` (what the user sees) at cy+11 |
| Goal state | same, inside `<g class="c-green">` | | only the state the subject exists to reach |
| End state (lifecycles only) | `<rect rx="28">` pill | w 160, h 56 | `class="box"` |
| Gap box "ยังไม่กำหนด (ข้อ N)" | `<rect rx="8">` | w 140, h 36 | `class="box"`, `ts` text; placed in a free cell or below the row |

Text width estimate (Thai falls back to a Thai font; be conservative):
- 14px title ≈ **7.5 px per character**, 12px subtitle or arrow label ≈ **6.5 px per character**
  (count every character incl. vowel/tone marks — overestimating is safe).
- State title ≤ ~18 chars, subtitle ≤ ~20 chars.
- Label between neighbours (70 px gap) ≤ **9 chars**. Longer: shorten it, or route the arrow through a
  corridor where the label has room, and put the detail in the legend.
- Label on a corridor: centred on its horizontal segment, ≤ segment length − 10 px.

## Edge routing (orthogonal)

Arrowheads end **2 px before** the target edge. One arrow per port; pick the ports so no two arrows
share one and no two arrows cross.

1. **Forward to the neighbour on the right:** state right side → next state's left side at the row
   centre: `M 190 190 H 258`. Label `ts` centred in the gap, 12 px above the line (y 178).
2. **Entry → first state:** pill bottom → state top port (cx): `M cx 78 V 160`.
3. **Entry → a later state** (deep link, existing data): pill right side at y 60 → `H port V 160` into
   that state's top port (use cx+40 so the top corridor can use cx−40). Label above at y 48.
4. **Back to an earlier state, or skipping one:**
   - through a **bottom corridor**: source bottom port → `V corridor H target-port V (bottom + 2)`.
     Label below the horizontal segment (corridor + 14).
   - or through the **top corridor** (y 120): source top port → `V 120 H target-port V 160`. Label
     above (y 108). Use it when the bottom corridors are taken.
   - Shorter moves take the inner corridor (250), longer ones the outer (300), so their lines nest
     instead of crossing. Two moves may share a corridor only if their x ranges do not overlap.
5. **Self-loop** ("อยู่ที่เดิม"): don't draw it. Put it in the matrix, and in the subtitle if the user
   sees something ("แสดงข้อความใต้ปุ่ม").
6. Before writing each path, check its segments against every box, label and other path. If one
   crosses, change the port, move it to the other corridor, or reorder the columns.

## Classes and colours (from the visualize read_me)

- Every `<text>` has `class="th"` (14px medium, titles), or `"ts"` (12px muted: subtitles and arrow
  labels). Always `dominant-baseline="central"` and `text-anchor="middle"`.
- Neutral shapes: `class="box"`. Goal tint: `class="c-green"` on a `<g>` that directly wraps the
  rect + texts (direct child — nested groups lose the fill).
- Connectors: `class="arr"` + `fill="none"` + `marker-end="url(#arrow)"`. **No stroke colour on any
  connector.** Strokes 0.5 on shapes. No gradients, shadows, emoji, icons or `<style>` blocks.

## Skeleton (3 states, one row) — copy and fill

```svg
<svg width="100%" viewBox="0 0 680 340" role="img">
<title>สถานะของ…</title>
<desc>สรุปหนึ่งประโยคว่ามีสถานะอะไรบ้าง</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<rect class="box" x="35" y="42" width="150" height="36" rx="18" stroke-width="0.5"/>
<text class="th" x="110" y="60" text-anchor="middle" dominant-baseline="central">เปิดหน้า</text>
<rect class="box" x="30" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="110" y="181" text-anchor="middle" dominant-baseline="central">สถานะ 1</text>
<text class="ts" x="110" y="201" text-anchor="middle" dominant-baseline="central">ผู้ใช้เห็นอะไร</text>
<rect class="box" x="260" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="340" y="181" text-anchor="middle" dominant-baseline="central">สถานะ 2</text>
<text class="ts" x="340" y="201" text-anchor="middle" dominant-baseline="central">ผู้ใช้เห็นอะไร</text>
<g class="c-green"><rect x="490" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="570" y="181" text-anchor="middle" dominant-baseline="central">สถานะเป้าหมาย</text>
<text class="ts" x="570" y="201" text-anchor="middle" dominant-baseline="central">ผู้ใช้เห็นอะไร</text></g>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M110 78 V160"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M190 190 H258"/>
<text class="ts" x="225" y="178" text-anchor="middle" dominant-baseline="central">เหตุการณ์</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M300 218 V250 H150 V220"/>
<text class="ts" x="225" y="264" text-anchor="middle" dominant-baseline="central">ย้อนกลับเพราะ…</text>
</svg>
```

Optional: wrap a state in `<g class="node" onclick="sendPrompt('…')">` so the owner can click it to
ask about it. Not required.
