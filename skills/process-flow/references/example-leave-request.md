# Worked example — leave request (คำขอลางาน)

A complete run of the skill on one requirement. Use it to calibrate tone, density and layout.
The domain is deliberately generic; it belongs to no project.

## Requirement (as the owner gave it)

พนักงานยื่นคำขอลาผ่านระบบ ระบบเช็คว่าวันลาคงเหลือพอไหม ถ้าไม่พอให้แจ้งพนักงานไปแก้
ถ้าพอส่งให้หัวหน้าอนุมัติ อนุมัติแล้วระบบตัดวันลาและลงปฏิทินทีม ถ้าไม่อนุมัติให้พนักงานเห็นเหตุผล

## Step 2 — extraction

| Element | Value |
|---|---|
| Lanes | พนักงาน · หัวหน้า · ระบบ |
| Trigger | พนักงานยื่นคำขอลา (เลนพนักงาน) |
| Tasks | ยื่นคำขอลา · เห็นว่าวันลาไม่พอ · พิจารณาคำขอ · ตัดวันลา + ลงปฏิทินทีม |
| Decisions | วันลาพอ? · อนุมัติ? |
| Rules | สถานะ `pending` / `approved` / `rejected` · ไม่อนุมัติต้องใส่เหตุผล |
| Loop | เห็นว่าวันลาไม่พอ → กลับไปยื่นคำขอลา |
| End states | ลาได้ตามที่ขอ · ไม่อนุมัติ (เห็นเหตุผล) |

## Step 3 — open questions (shown to the owner, in Thai)

1. หัวหน้าไม่ตอบ ปล่อยไว้นานแค่ไหน? — **แนะนำ: เตือนหลัง 2 วันทำการ แล้วส่งต่อหัวหน้าลำดับถัดไป** คำขอจะได้ไม่ค้าง
2. "วันลาพอ" นับจากอะไร? — **แนะนำ: คงเหลือ ลบ คำขอที่ยัง `pending`** กันยื่นซ้อนจนติดลบ
3. หัวหน้ายื่นลาเอง ใครอนุมัติ? — **แนะนำ: หัวหน้าลำดับถัดไป** ไม่อนุมัติตัวเอง
4. ยกเลิกหลังอนุมัติได้ไหม? — **แนะนำ: ได้ก่อนถึงวันลา และคืนวันลาอัตโนมัติ**
5. ลาครึ่งวันนับยังไง? — **แนะนำ: นับ 0.5 วัน** ตัดจากคงเหลือแบบเดียวกัน

None of these has a branch in the diagram yet, so none is drawn as "ยังไม่กำหนด". Had the owner
written "ถ้าหัวหน้าไม่ตอบ…" without saying what happens, that branch would end in a box
"ยังไม่กำหนด (ข้อ 1)".

## Step 4 — the diagram (rendered with show_widget; verified to render)

Layout: 3 lanes (centres 126.7 / 340 / 553.3), rows at y = 88, 160, 250, 340, 440, 540.

```svg
<svg width="100%" viewBox="0 0 680 592" role="img">
<title>คำขอลางาน</title>
<desc>พนักงานยื่นคำขอลา ระบบตรวจวันลาคงเหลือ หัวหน้าพิจารณา ระบบตัดวันลาเมื่ออนุมัติ</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<rect x="20" y="20" width="213.3" height="562" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect x="233.3" y="20" width="213.4" height="562" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect x="446.7" y="20" width="213.3" height="562" fill="none" stroke="var(--b)" stroke-width="0.5"/>
<rect class="box" x="20" y="20" width="213.3" height="36" stroke-width="0.5"/>
<rect class="box" x="233.3" y="20" width="213.4" height="36" stroke-width="0.5"/>
<rect class="box" x="446.7" y="20" width="213.3" height="36" stroke-width="0.5"/>
<text class="th" x="126.7" y="38" text-anchor="middle" dominant-baseline="central">พนักงาน</text>
<text class="th" x="340" y="38" text-anchor="middle" dominant-baseline="central">หัวหน้า</text>
<text class="th" x="553.3" y="38" text-anchor="middle" dominant-baseline="central">ระบบ</text>
<rect class="box" x="66.7" y="70" width="120" height="36" rx="18" stroke-width="0.5"/>
<text class="th" x="126.7" y="88" text-anchor="middle" dominant-baseline="central">เริ่ม</text>
<rect class="box" x="36.7" y="138" width="180" height="44" rx="8" stroke-width="0.5"/>
<text class="th" x="126.7" y="160" text-anchor="middle" dominant-baseline="central">ยื่นคำขอลา</text>
<polygon class="box" points="553.3,214 637.3,250 553.3,286 469.3,250" stroke-width="0.5"/>
<text class="th" x="553.3" y="250" text-anchor="middle" dominant-baseline="central">วันลาพอ?</text>
<rect class="box" x="36.7" y="222" width="180" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="126.7" y="241" text-anchor="middle" dominant-baseline="central">เห็นว่าวันลาไม่พอ</text>
<text class="ts" x="126.7" y="261" text-anchor="middle" dominant-baseline="central">แก้วันแล้วยื่นใหม่</text>
<rect class="box" x="250" y="318" width="180" height="44" rx="8" stroke-width="0.5"/>
<text class="th" x="340" y="340" text-anchor="middle" dominant-baseline="central">พิจารณาคำขอ</text>
<polygon class="box" points="340,404 424,440 340,476 256,440" stroke-width="0.5"/>
<text class="th" x="340" y="440" text-anchor="middle" dominant-baseline="central">อนุมัติ?</text>
<rect class="box" x="463.3" y="412" width="180" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="553.3" y="431" text-anchor="middle" dominant-baseline="central">ตัดวันลา</text>
<text class="ts" x="553.3" y="451" text-anchor="middle" dominant-baseline="central">ลงปฏิทินทีม</text>
<rect class="box" x="36.7" y="412" width="180" height="56" rx="28" stroke-width="0.5"/>
<text class="th" x="126.7" y="431" text-anchor="middle" dominant-baseline="central">ไม่อนุมัติ</text>
<text class="ts" x="126.7" y="451" text-anchor="middle" dominant-baseline="central">เห็นเหตุผลจากหัวหน้า</text>
<g class="c-green"><rect x="36.7" y="518" width="180" height="44" rx="22" stroke-width="0.5"/>
<text class="th" x="126.7" y="540" text-anchor="middle" dominant-baseline="central">ลาได้ตามที่ขอ</text></g>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M126.7 106 V136"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M216.7 160 H553.3 V212"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M469.3 250 H218.7"/>
<text class="ts" x="451" y="238" text-anchor="middle" dominant-baseline="central">ไม่</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M126.7 222 V184"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M553.3 286 V340 H432"/>
<text class="ts" x="566" y="304" text-anchor="start" dominant-baseline="central">ใช่</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M340 362 V402"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M424 440 H461.3"/>
<text class="ts" x="443" y="428" text-anchor="middle" dominant-baseline="central">ใช่</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M256 440 H218.7"/>
<text class="ts" x="237" y="428" text-anchor="middle" dominant-baseline="central">ไม่</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M553.3 468 V540 H218.7"/>
</svg>
```

Routing notes: the edge into "วันลาพอ?" runs along the พนักงาน row (y = 160) through the empty
หัวหน้า column and drops into the top vertex, so both side vertices stay free for ใช่/ไม่. The
loop-back "เห็นว่าวันลาไม่พอ → ยื่นคำขอลา" is a straight arrow up the พนักงาน column. "อนุมัติ?"
exits sideways both ways (ใช่ right to ระบบ, ไม่ left to พนักงาน); the final edge to
"ลาได้ตามที่ขอ" runs below every other node through empty space. The rejection end stays neutral;
only the success end uses the green tint.

## Legend shown under the diagram (chat text)

**ยื่นคำขอ**
- ระบบเช็ควันลาคงเหลือทันทีที่ยื่น
- วันลาไม่พอ พนักงานแก้วันแล้วยื่นใหม่ได้

**อนุมัติ**
- หัวหน้าเป็นคนอนุมัติ สถานะ `pending` → `approved` / `rejected`
- ไม่อนุมัติต้องใส่เหตุผล พนักงานเห็นเหตุผลนั้น

**หลังอนุมัติ**
- ระบบตัดวันลาคงเหลือ และลงปฏิทินทีม

## Step 6b — acceptance criteria (excerpt)

- Given วันลาคงเหลือ 2 วัน When ยื่นลา 3 วัน Then เห็นว่าวันลาไม่พอ และไม่มีคำขอถึงหัวหน้า
- Given วันลาคงเหลือ 5 วัน When ยื่นลา 3 วัน Then คำขอเป็น `pending` และหัวหน้าเห็นคำขอ
- Given คำขอ `pending` When หัวหน้าอนุมัติ Then สถานะ `approved` คงเหลือลด 3 วัน และมีในปฏิทินทีม
- Given คำขอ `pending` When หัวหน้าไม่อนุมัติโดยไม่ใส่เหตุผล Then บันทึกไม่ได้
- Given คำขอ `rejected` When พนักงานเปิดดู Then เห็นเหตุผล และวันลาคงเหลือไม่เปลี่ยน

## Fallback — Mermaid + ASCII

```mermaid
flowchart TB
  subgraph EM["พนักงาน"]
    S(["เริ่ม"]) --> A["ยื่นคำขอลา"]
    N["เห็นว่าวันลาไม่พอ"]
    R(["ไม่อนุมัติ เห็นเหตุผล"])
    E(["ลาได้ตามที่ขอ"])
  end
  subgraph MG["หัวหน้า"]
    B["พิจารณาคำขอ"]
    D2{"อนุมัติ?"}
  end
  subgraph SY["ระบบ"]
    D1{"วันลาพอ?"}
    C["ตัดวันลา ลงปฏิทินทีม"]
  end
  A --> D1
  D1 -->|ไม่| N --> A
  D1 -->|ใช่| B --> D2
  D2 -->|ใช่| C --> E
  D2 -->|ไม่| R
```

```
 พนักงาน              | หัวหน้า             | ระบบ
 (เริ่ม)               |                     |
 [ยื่นคำขอลา] --------+---------------------+-> <วันลาพอ?>
      ^               |                     |      |
 [วันลาไม่พอ] <-ไม่---+---------------------+------+
                      | [พิจารณาคำขอ] <-ใช่-+------'
                      |   <อนุมัติ?>         |
 (ไม่อนุมัติ) <-ไม่----+------'  '----ใช่----+-> [ตัดวันลา]
 (ลาได้ตามที่ขอ) <-----+---------------------+------'
```
