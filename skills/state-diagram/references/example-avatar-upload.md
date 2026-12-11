# Worked example — profile photo upload (ช่องรูปโปรไฟล์)

A complete run of the skill on one requirement. Use it to calibrate tone, density and layout.
The domain is deliberately generic; it belongs to no project.

## Requirement (as the owner gave it)

หน้าโปรไฟล์มีช่องรูป ถ้ายังไม่มีรูปให้มีปุ่มอัปโหลด กดแล้วเลือกรูปจากเครื่อง ระหว่างอัปโหลดกดซ้ำไม่ได้
อัปโหลดเสร็จแสดงรูปพร้อมปุ่มเปลี่ยนกับลบ

## Step 2 — model

| Element | Value |
|---|---|
| Subject | ช่องรูปโปรไฟล์ |
| States | ยังไม่มีรูป (ปุ่ม อัปโหลดรูป) · กำลังอัปโหลด (ปุ่มกดไม่ได้) · มีรูปแล้ว (รูป + ปุ่มเปลี่ยน/ลบ) |
| Entry | เปิดหน้าโปรไฟล์ → ยังไม่มีรูป · เปิดหน้าโปรไฟล์ ตอนมีรูปเดิม → มีรูปแล้ว |
| Events | เลือกรูป · สำเร็จ · ล้มเหลว · ลบรูป · ไฟล์ไม่ผ่าน · ออกจากหน้า / รีโหลด |
| Goal state | มีรูปแล้ว |
| Rules | ชนิดไฟล์ ขนาดสูงสุด (ยังไม่กำหนด → ข้อ 2) |

## Step 3 — matrix (first draft, shown to the owner)

| สถานะ \ เหตุการณ์ | เลือกรูป | สำเร็จ | ล้มเหลว | ลบรูป | ไฟล์ไม่ผ่าน | ออกจากหน้า / รีโหลด |
|---|---|---|---|---|---|---|
| ยังไม่มีรูป | → กำลังอัปโหลด | เกิดไม่ได้ | เกิดไม่ได้ | เกิดไม่ได้ (ไม่มีปุ่ม) | ? ข้อ 2 | อยู่ที่เดิม |
| กำลังอัปโหลด | เกิดไม่ได้ (ปุ่มกดไม่ได้) | → มีรูปแล้ว | ? ข้อ 1 | เกิดไม่ได้ | เกิดไม่ได้ (ตรวจก่อนส่ง) | ? ข้อ 3 |
| มีรูปแล้ว | → กำลังอัปโหลด | เกิดไม่ได้ | เกิดไม่ได้ | ? ข้อ 4 | ? ข้อ 2 | อยู่ที่เดิม |

The requirement never says what happens on failure, with a bad file, on reload, or when deleting —
those four cells are the open questions. "ล้มเหลว" is the interesting one: the target depends on
whether an old photo exists, so it becomes two arrows.

## Open questions (asked as choice boxes; recommended option first)

1. อัปโหลดไม่ผ่าน กลับไปสถานะไหน? — **แนะนำ: กลับสถานะก่อนหน้า** (ไม่มีรูปเดิม → ยังไม่มีรูป,
   มีรูปเดิม → มีรูปแล้วและรูปเดิมยังอยู่) พร้อมข้อความใต้ปุ่ม เพราะรูปเดิมไม่ควรหาย
2. ไฟล์ผิดชนิดหรือใหญ่เกิน? — **แนะนำ: ตรวจในเครื่องก่อนส่ง อยู่ที่เดิม แสดงข้อความใต้ปุ่ม**
   รับ JPG/PNG ไม่เกิน 5 MB ไม่ต้องรอ server
3. ออกจากหน้าหรือรีโหลดระหว่างอัปโหลด? — **แนะนำ: ยกเลิกการอัปโหลด** เปิดกลับมาเห็นตามข้อมูลบน
   server (มีรูปเดิมหรือไม่)
4. ลบรูปต้องยืนยันไหม? — **แนะนำ: ยืนยันด้วยกล่องในแอปก่อนลบ** เพราะลบแล้วกู้ไม่ได้

## Step 4 — the diagram after the answers (rendered with show_widget; verified to render)

Layout: one row, columns 1–3 (centres 110 / 340 / 570), entry pill at y 60, top corridor 120,
bottom corridors 250 and 300.

```svg
<svg width="100%" viewBox="0 0 680 340" role="img">
<title>สถานะของรูปโปรไฟล์</title>
<desc>ยังไม่มีรูป กำลังอัปโหลด และมีรูปแล้ว พร้อมเหตุการณ์ที่ทำให้เปลี่ยนสถานะ</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<rect class="box" x="35" y="42" width="150" height="36" rx="18" stroke-width="0.5"/>
<text class="th" x="110" y="60" text-anchor="middle" dominant-baseline="central">เปิดหน้าโปรไฟล์</text>
<rect class="box" x="30" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="110" y="181" text-anchor="middle" dominant-baseline="central">ยังไม่มีรูป</text>
<text class="ts" x="110" y="201" text-anchor="middle" dominant-baseline="central">ปุ่ม อัปโหลดรูป</text>
<rect class="box" x="260" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="340" y="181" text-anchor="middle" dominant-baseline="central">กำลังอัปโหลด</text>
<text class="ts" x="340" y="201" text-anchor="middle" dominant-baseline="central">ปุ่มกดไม่ได้</text>
<g class="c-green"><rect x="490" y="162" width="160" height="56" rx="8" stroke-width="0.5"/>
<text class="th" x="570" y="181" text-anchor="middle" dominant-baseline="central">มีรูปแล้ว</text>
<text class="ts" x="570" y="201" text-anchor="middle" dominant-baseline="central">รูป + ปุ่มเปลี่ยน/ลบ</text></g>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M110 78 V160"/>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M185 60 H610 V160"/>
<text class="ts" x="397" y="48" text-anchor="middle" dominant-baseline="central">มีรูปเดิม</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M190 190 H258"/>
<text class="ts" x="225" y="178" text-anchor="middle" dominant-baseline="central">เลือกรูป</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M420 190 H488"/>
<text class="ts" x="455" y="178" text-anchor="middle" dominant-baseline="central">สำเร็จ</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M530 162 V120 H380 V160"/>
<text class="ts" x="455" y="108" text-anchor="middle" dominant-baseline="central">เลือกรูปใหม่</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M300 218 V250 H150 V220"/>
<text class="ts" x="225" y="264" text-anchor="middle" dominant-baseline="central">ล้มเหลว · ไม่มีรูปเดิม</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M380 218 V250 H530 V220"/>
<text class="ts" x="455" y="264" text-anchor="middle" dominant-baseline="central">ล้มเหลว · มีรูปเดิม</text>
<path class="arr" fill="none" marker-end="url(#arrow)" d="M610 218 V300 H70 V220"/>
<text class="ts" x="340" y="314" text-anchor="middle" dominant-baseline="central">ลบรูป</text>
</svg>
```

Routing notes: "มีรูปเดิม" runs along the pill's centre line and enters "มีรูปแล้ว" at its right top
port (610), leaving the left top port (530) for "เลือกรูปใหม่" through the top corridor — the two never
cross. Both failure arrows share bottom corridor 250 because their x ranges (150–300, 380–530) don't
overlap. "ลบรูป" is the longest move, so it takes the outer corridor 300 and its line nests outside
the others. "ไฟล์ไม่ผ่าน" stays in place, so it is not drawn; it is in the matrix and the legend.

## Under the diagram (chat text)

Matrix after the answers:

| สถานะ \ เหตุการณ์ | เลือกรูป | สำเร็จ | ล้มเหลว | ลบรูป | ไฟล์ไม่ผ่าน | ออกจากหน้า / รีโหลด |
|---|---|---|---|---|---|---|
| ยังไม่มีรูป | → กำลังอัปโหลด | เกิดไม่ได้ | เกิดไม่ได้ | เกิดไม่ได้ | อยู่ที่เดิม + ข้อความ | อยู่ที่เดิม |
| กำลังอัปโหลด | เกิดไม่ได้ | → มีรูปแล้ว | → สถานะก่อนหน้า | เกิดไม่ได้ | เกิดไม่ได้ | ยกเลิก · เปิดใหม่ตาม server |
| มีรูปแล้ว | → กำลังอัปโหลด | เกิดไม่ได้ | เกิดไม่ได้ | ยืนยัน → ยังไม่มีรูป | อยู่ที่เดิม + ข้อความ | อยู่ที่เดิม |

**ไฟล์**
- รับ JPG / PNG ไม่เกิน 5 MB ตรวจในเครื่องก่อนส่ง
- ไฟล์ไม่ผ่าน แสดงข้อความใต้ปุ่ม สถานะไม่เปลี่ยน

**อัปโหลด**
- ระหว่างอัปโหลดปุ่มกดไม่ได้
- ไม่ผ่าน กลับสถานะก่อนหน้า รูปเดิมไม่หาย

**ลบ**
- ต้องยืนยันในกล่องของแอปก่อนลบ

## Step 6a — acceptance criteria (excerpt)

- Given ยังไม่มีรูป When เลือก PNG 2 MB Then เห็น "กำลังอัปโหลด" และปุ่มกดไม่ได้
- Given กำลังอัปโหลด When server ตอบสำเร็จ Then เห็นรูปใหม่พร้อมปุ่มเปลี่ยนและลบ
- Given มีรูปเดิม When อัปโหลดรูปใหม่ไม่ผ่าน Then ยังเห็นรูปเดิม และมีข้อความใต้ปุ่ม
- Given ยังไม่มีรูป When เลือกไฟล์ 8 MB Then ไม่เริ่มอัปโหลด และมีข้อความใต้ปุ่ม
- Given มีรูปแล้ว When กดลบแล้วยกเลิกในกล่องยืนยัน Then รูปยังอยู่

## Fallback — Mermaid + ASCII

```mermaid
stateDiagram-v2
  state "ยังไม่มีรูป" as Empty
  state "กำลังอัปโหลด" as Uploading
  state "มีรูปแล้ว" as HasPhoto
  [*] --> Empty : เปิดหน้าโปรไฟล์
  [*] --> HasPhoto : มีรูปเดิม
  Empty --> Uploading : เลือกรูป
  Uploading --> HasPhoto : สำเร็จ
  Uploading --> Empty : ล้มเหลว · ไม่มีรูปเดิม
  Uploading --> HasPhoto : ล้มเหลว · มีรูปเดิม
  HasPhoto --> Uploading : เลือกรูปใหม่
  HasPhoto --> Empty : ลบรูป
```

```
 (เปิดหน้าโปรไฟล์) ------------- มีรูปเดิม ------------------.
        |                          .---- เลือกรูปใหม่ ----.   |
        v                          v                      |   v
 [ยังไม่มีรูป] --เลือกรูป--> [กำลังอัปโหลด] --สำเร็จ--> [มีรูปแล้ว]
        ^  ^                   |        |                ^  |
        |  '-- ล้มเหลว·ไม่มีรูปเดิม --'        '-- ล้มเหลว·มีรูปเดิม --'  |
        '------------------------- ลบรูป ---------------------'
```
