# Saving the approved flow as a BPMN 2.0 file

Only after the owner approves the swimlane and says yes to saving.

## 1. Decide where it goes (project-specific)

1. Look for a project convention, in this order: the project's CLAUDE.md / contributing docs
   (a "diagrams" rule), a README inside a diagrams folder, existing `*.bpmn` files
   (`git ls-files '*.bpmn'` or a quick glob).
2. Found one → follow it exactly: folder, file naming, companion metadata file, layout script,
   tests, forbidden content (colours, secrets, real names).
3. Found none → **ask the owner** where to save and under what name. Do not invent a location.
4. Writing the file: if the project has agent-routing rules for that directory (e.g. "all changes
   under X go through agent Y"), delegate the write to that agent with a self-contained brief
   (the approved flow, the target paths, the convention to follow, "run the layout script/tests,
   do not commit unless asked"). If there are no such rules, write it directly.
5. Commit/PR only if the owner asks, following the project's git rules.

### What a project convention usually pins down

A diagrams folder (often one sub-folder per domain), the file name (`<slug>.bpmn`), an optional
companion metadata file (title, domain, screens, endpoints, owner, rules), a layout script that
generates the DI coordinates, and which agent or reviewer owns writes there. Every project differs —
always read the local rule; never carry one project's convention into another.

## 2. Map the inline diagram to BPMN elements

| Inline swimlane | BPMN 2.0 |
|---|---|
| The whole flow | `<bpmn:collaboration>` with one `participant` (pool) → `processRef` |
| Lane column | `<bpmn:lane>` inside a single `laneSet`; every node listed in exactly one lane's `flowNodeRef` |
| Start pill | `startEvent` (renders as a circle — that's the BPMN standard) |
| End / outcome pill | `endEvent`; put the outcome text in `name`. Several end events are fine. |
| Task box | `task`; line breaks in `name` as `&#10;` (title, then subtitle) |
| Decision diamond | `exclusiveGateway`, `name` = the question with `?`; the full rule in `<bpmn:documentation>` |
| Edge | `sequenceFlow sourceRef/targetRef`; **every edge out of a gateway has `name="ใช่"` or `name="ไม่"`** |
| Loop-back | an ordinary `sequenceFlow` to the earlier node |

Note on orientation: inline diagrams use vertical lane columns for chat width; BPMN tools draw lanes
as horizontal bands. The semantics are identical — let the layout tool decide orientation.

## 3. File skeleton

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
  xmlns:dc="http://www.omg.org/spec/DD/20100524/DC"
  xmlns:di="http://www.omg.org/spec/DD/20100524/DI"
  id="Definitions_X" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:collaboration id="Collaboration_X">
    <bpmn:participant id="Participant_X" name="ชื่อ flow" processRef="Process_X" />
  </bpmn:collaboration>
  <bpmn:process id="Process_X" isExecutable="false">
    <bpmn:laneSet id="LaneSet_X">
      <bpmn:lane id="Lane_A" name="พนักงาน">
        <bpmn:flowNodeRef>StartEvent_1</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_1</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_B" name="ระบบ">
        <bpmn:flowNodeRef>Gateway_1</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>EndEvent_Yes</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>EndEvent_No</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:laneSet>
    <bpmn:startEvent id="StartEvent_1" name="เริ่ม" />
    <bpmn:task id="Task_1" name="หัวเรื่อง&#10;บรรทัดรอง" />
    <bpmn:exclusiveGateway id="Gateway_1" name="คำถาม?">
      <bpmn:documentation>กติกาเต็มของการตัดสินใจนี้</bpmn:documentation>
    </bpmn:exclusiveGateway>
    <bpmn:endEvent id="EndEvent_Yes" name="ผลลัพธ์ ก" />
    <bpmn:endEvent id="EndEvent_No" name="ผลลัพธ์ ข" />
    <bpmn:sequenceFlow id="Flow_1" sourceRef="StartEvent_1" targetRef="Task_1" />
    <bpmn:sequenceFlow id="Flow_2" sourceRef="Task_1" targetRef="Gateway_1" />
    <bpmn:sequenceFlow id="Flow_Yes" name="ใช่" sourceRef="Gateway_1" targetRef="EndEvent_Yes" />
    <bpmn:sequenceFlow id="Flow_No" name="ไม่" sourceRef="Gateway_1" targetRef="EndEvent_No" />
  </bpmn:process>
  <!-- bpmndi:BPMNDiagram goes here: shapes for pool, every lane, every node; edges with waypoints -->
</bpmn:definitions>
```

(Also add `<bpmn:incoming>/<bpmn:outgoing>` refs on each node if the project's existing files do.)

## 4. DI (coordinates)

A `.bpmn` without `<bpmndi:BPMNDiagram>` will not display. Prefer the project's layout script if it
has one. Otherwise compute it: lanes as horizontal bands of equal height (`isHorizontal="true"`,
pool label strip 30 px), columns left→right in flow order ~180 px apart, events 36×36, tasks
140×64, gateways 50×50, orthogonal waypoints for every `sequenceFlow`, loop-backs routed through the
lane's top margin. Every node's bounds must sit inside its lane's band.

## 5. Content rules for the file

- No colour attributes at all (`bioc:`, `color:`, `fill`, `stroke`, hex) — the viewer themes it.
- No secrets, env values, internal hostnames, or real people's names/phone numbers.
- Before handing back, validate: XML parses, every gateway's outgoing flows have names, every node
  is in exactly one lane, every node and flow has a DI element. Run the project's tests if any.
