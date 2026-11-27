# Interactive Prototype Guide

NEXUS includes a native interactive FigCraft prototype wired directly inside [`design/NEXUS-Workflow-Studio.figcraft`](../design/NEXUS-Workflow-Studio.figcraft) on **Page 04 (`04 — Workflow Execution States`)**.

![NEXUS Motion Architecture and Prototype Map](../previews/design-system/04-motion-architecture-and-prototype-map.png)

## Verified Prototype Inventory

- **Prototype Flow (`1`)**: `NEXUS Execution & Recovery Lifecycle` starting at **Frame A — Workflow Ready (`1440 x 1000`)**.
- **Wired Native Interactions (`10`)**:
  1. `Frame A (Run Workflow CTA)` -> `Frame B (Execution Running)` (`smartAnimate`, `300ms`, `easeOut`)
  2. `Frame B (Route Decision CTA)` -> `Frame C (Conditional Branch)` (`smartAnimate`, `320ms`, `easeOut`)
  3. `Frame B (Simulate Fail CTA)` -> `Frame D (Execution Failure)` (`dissolve`, `260ms`, `easeOut`)
  4. `Frame C (Finish Execution CTA)` -> `Frame G (Execution Completed)` (`smartAnimate`, `320ms`, `easeOut`)
  5. `Frame C (Low Conf -> Human Gate)` -> `Frame F (Human Approval Modal)` (`dissolve`, `240ms`, `easeOut`)
  6. `Frame D (Trigger Auto-Recovery CTA)` -> `Frame E (Automatic Recovery)` (`smartAnimate`, `340ms`, `easeOut`)
  7. `Frame E (Deliver Recovered CTA)` -> `Frame G (Execution Completed)` (`smartAnimate`, `320ms`, `easeOut`)
  8. `Frame F (Approve & Resume CTA)` -> `Frame G (Execution Completed)` (`dissolve`, `280ms`, `easeOut`)
  9. `Frame F (Reject & Escalate CTA)` -> `Frame D (Execution Failure)` (`dissolve`, `240ms`, `easeOut`)
  10. `Frame G (Run Again Reset CTA)` -> `Frame A (Workflow Ready)` (`dissolve`, `300ms`, `easeOut`)

## How to Present the Prototype

1. Open `design/NEXUS-Workflow-Studio.figcraft` in **FigCraft Desktop**.
2. Navigate to Page **04 — Workflow Execution States**.
3. Click **Present** (`Alt+Cmd+Enter`) or **Preview** (`Shift+Space`) starting from `Frame A — Workflow Ready`.
4. Test all three interactive journeys:
   - **Happy Path**: `A -> B -> C -> G -> A`
   - **Failure & Auto-Recovery Path**: `A -> B -> D -> E -> G -> A`
   - **Human-in-the-Loop Approval Path**: `A -> B -> C -> F -> G` (or `Reject -> D`)

## Prototype Boundaries & Known Limitations

- **No Live Execution**: Clicking `Run Workflow` or `Approve & Resume` navigates pre-designed state frames; no real AI models, APIs, or webhooks execute.
- **Engineering Handoff Behaviors**: Continuous SVG packet flow along edges, live Server-Sent Event token streaming, freeform node drag-and-drop, and dynamic zoom physics are documented on Page 08 (`08 — Motion & Prototypes`) for future React/XYFlow implementation rather than simulated inside static frames.
