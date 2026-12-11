# Swimlane SVG template (for `mcp__visualize__show_widget`)

Everything here is pre-computed so diagrams come out consistent. Re-derive nothing; plug numbers in.

## Canvas and lanes

- `viewBox="0 0 680 H"` — width 680 is fixed (renders 1:1 with CSS px). Never shrink it.
- Lane area spans x = 20 … 660 (640 px). `laneW = 640 / N`.

| Lanes N | laneW | Lane x-starts | Lane centres (cx) | Task width |
|---|---|---|---|---|
| 2 | 320 | 20, 340 | 180, 500 | 200 |
| 3 | 213.3 | 20, 233.3, 446.7 | 126.7, 340, 553.3 | 180 |
| 4 | 160 | 20, 180, 340, 500 | 100, 260, 420, 580 | 136 |

- Header cell per lane: `y=20 h=36`, label centred at `y=38`.
- Lane body: `y=56` down to `H-10`. Draw each lane as one rect (`fill="none"`, thin border) so the
  column dividers come for free. Rect from header top to bottom keeps lanes equal height.

## Rows

Use a vertical grid of rows; each node sits centred on a row `cy`.

- First row `cy = 88`. Row pitch **80–90 px** (use 90 when a diamond or 2-line box is adjacent).
- Several nodes may share a row only if they are in **different lanes**.
- `H = bottom of lowest node + 30`.

## Node sizes (keep identical across a diagram)

| Node | Shape | Size | Notes |
|---|---|---|---|
| Start / end | `<rect rx="18">` (pill) | h 36, w 120 (1 line) · h 56 rx 28 (2 lines) | neutral `class="box"`; outcome ends may use `class="c-green"` |
| Task, 1 line | `<rect rx="8">` | h 44, w = task width | `class="box"` |
| Task, 2 lines | `<rect rx="8">` | h 56 | title `th` at cy-9, subtitle `ts` at cy+11 |
| Decision | `<polygon>` diamond | w 168, h 72 (half: 84 × 36) | points `cx,cy-36 cx+84,cy cx,cy+36 cx-84,cy`; label `th` at cy |

Text width estimate (Thai falls back to a Thai font; be conservative):
- 14px title ≈ **7.5 px per character**, 12px subtitle ≈ **6.5 px per character**
  (count every character incl. vowel/tone marks — overestimating is safe).
- Box must satisfy `chars × px + 24 ≤ width`. 180-wide task ⇒ title ≤ ~20 chars, subtitle ≤ ~23.
- Diamond 168 wide ⇒ question ≤ ~16 chars. Longer: shorten the question, move the rule to the legend.
- Too long? Shorten the words. Never shrink font below 12px; never let text overflow.

## Classes and colours (from the visualize read_me)

- Text: every `<text>` has `class="th"` (14px medium, titles), `"t"` (14px) or `"ts"` (12px muted:
  subtitles, ใช่/ไม่ labels). Always `dominant-baseline="central"` and `text-anchor="middle"` for
  centred labels.
- Neutral shapes: `class="box"` (theme surface fill + border). Lane outlines:
  `fill="none" stroke="var(--b)" stroke-width="0.5"`.
- Success tint for outcome end pills only: put `class="c-green"` on a `<g>` that directly wraps the
  rect + texts (direct child — nested groups lose the fill).
- Connectors: `class="arr"` + `fill="none"` + `marker-end="url(#arrow)"`. **No stroke colour on any
  connector.** Loop-backs use exactly the same class.
- Strokes 0.5 on shapes. No gradients, shadows, emoji, icons, or `<style>` blocks for colour.
- Light and dark are automatic with these classes — do not hardcode hex anywhere.

## Edge routing rule (orthogonal)

Ports: top `(cx, top)`, bottom `(cx, bottom)`, left `(x, cy)`, right `(x+w, cy)`. Diamond vertices
are its ports. Arrowheads end **2 px before** the target edge.

1. Same lane, next row: straight vertical, bottom port → top port.
2. Different lane, target lower: leave by the **side port facing the target** (or bottom), run
   horizontal at the source row (or vertical then horizontal), enter the target at its top or the
   facing side. Pattern: `M sx sy H tx V ty` or `M sx sy V ty H tx`.
3. Into a diamond from another lane: come down to a "corridor" y midway between the rows, go
   horizontal, then drop vertically into the diamond's **top** vertex. This keeps the left/right
   vertices free for the ใช่/ไม่ exits.
4. Diamond exits: one branch via the bottom vertex (continue down), the other via the side vertex
   facing the lane it goes to. Put the label as `ts` text 10–14 px from the vertex, beside the line,
   never on top of it.
5. Loop-back: route through an **empty column segment** of the lane (straight up) or, if that column
   is occupied, through the lane's outer gutter (x = lane start + 8 or lane end − 8). Enter the
   re-entered step at a port that no other edge uses.
6. Before writing each path, check its segments against every box: no segment may cross a box or a
   label it doesn't start/end at. If it does, move it to a corridor or gutter, or re-order rows.

## Skeleton (3 lanes) — copy and fill

```svg
<svg width="100%" viewBox="0 0 680 H" role="img">
<title>ชื่อ flow</title>
<desc>สรุปหนึ่งประโยคว่า flow นี้ทำอะไร</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<rect x="20" y="20" width="213.3" height="H-30" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect x="233.3" y="20" width="213.4" height="H-30" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect x="446.7" y="20" width="213.3" height="H-30" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect class="box" x="20" y="20" width="213.3" height="36" stroke-width="0.5"/>
<text class="th" x="126.7" y="38" text-anchor="middle" dominant-baseline="central">เลน 1</text>
<!-- …header for lanes 2, 3… -->
<rect class="box" x="66.7" y="70" width="120" height="36" rx="18" stroke-width="0.5"/>
<text class="th" x="126.7" y="88" text-anchor="middle" dominant-baseline="central">เริ่ม</text>
<rect class="box" x="36.7" y="138" width="180" height="44" rx="8" stroke-width="0.5"/>
<text class="th" x="126.7" y="160" text-anchor="middle" dominant-baseline="central">งานหนึ่งบรรทัด</text>
<rect class="box" x="463.3" y="222" width="180" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="553.3" y="241" text-anchor="middle" dominant-baseline="central">หัวเรื่อง</text>
<text class="ts" x="553.3" y="261" text-anchor="middle" dominant-baseline="central">บรรทัดรอง</text>
<polygon class="box" points="553.3,404 637.3,440 553.3,476 469.3,440" stroke-width="0.5"/>
<text class="th" x="553.3" y="440" text-anchor="middle" dominant-baseline="central">คำถาม?</text>
<g class="c-green"><rect x="250" y="522" width="180" height="56" rx="28" stroke-width="0.5"/>
<text class="th" x="340" y="541" text-anchor="middle" dominant-baseline="central">ผลลัพธ์</text>
<text class="ts" x="340" y="561" text-anchor="middle" dominant-baseline="central">รายละเอียดสั้น</text></g>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M126.7 106 V136"/>
<text class="ts" x="452" y="428" text-anchor="middle" dominant-baseline="central">ใช่</text>
</svg>
```

(The `<!-- -->` line above is a placeholder for you — do not emit comments in the real SVG.)

Optional: wrap a decision in `<g class="node" onclick="sendPrompt('…')">` so the owner can click a
diamond to ask about it. Not required.
