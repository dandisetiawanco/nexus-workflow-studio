# Workflow Node System

The NEXUS Workflow Node System is implemented directly on Page 06 (`06 — Design System`, Board `DS 02`) as native reusable FigCraft Components (`Component / Node / *`).

![NEXUS Workflow Node System](../previews/design-system/02-workflow-node-system-13-variants-9-states.png)

## Standardized Node Anatomy

Every workflow node follows a strict enterprise card anatomy engineered for scannability at `75%` to `100%` desktop zoom:

- **Dimensions**: Compact flagship viewport cards (`144 x 52 px`) and full design-system component masters (`214 x 66 px`).
- **Semantic Left Accent Rail (`4-5 px`)**: Categorizes node role instantaneously without washing out card legibility.
- **Header Row**: Concise bold title (`Helvetica Neue Bold`) + top-right execution status indicator dot.
- **Metadata Row**: Tabular monospace readout (`JetBrainsMonoNL Nerd Font`) showing provider, endpoint, confidence, or millisecond span latency.
- **Connection Ports**: `8 px` circular anchors with `2 px` contrasting outer rings and `14 px` magnetic snap radius in the proposed editor implementation.

## Verified 13 Node Variants (Native FigCraft Components)

| # | Variant | Category | Semantic Accent | Primary Role |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **Webhook Trigger** | Triggers | `#0866FF` | Entry point for authenticated inbound HTTP events |
| 02 | **AI Agent** | AI Orchestration | `#0866FF` | Autonomous multi-tool reasoning specialist |
| 03 | **AI Model (LLM)** | AI Orchestration | `#7954C9` | Single-step structured JSON prompt inference |
| 04 | **Decision / Gate** | Logic & Routing | `#7954C9` | Threshold evaluator (e.g., confidence `>= 0.85`) |
| 05 | **Conditional Router** | Logic & Routing | `#7954C9` | Multi-branch switch activating 1 of N paths |
| 06 | **HTTP / REST API** | Data & Integrations | `#0F766E` | External service request with timeout & schema check |
| 07 | **Database / Vector** | Data & Integrations | `#0F766E` | PostgreSQL query or semantic RAG vector lookup |
| 08 | **Transform / Map** | Data & Integrations | `#0866FF` | Payload normalization and PII redaction |
| 09 | **Human Approval** | Resilience & Governance | `#D97706` | Pause gate requiring operator sign-off within SLA |
| 10 | **Retry Controller** | Resilience & Governance | `#DC4545` | Exponential backoff policy and failover switch |
| 11 | **Error Handler** | Resilience & Governance | `#DC4545` | Terminal failure routing and incident escalation |
| 12 | **Merge / Converge** | Logic & Routing | `#101C35` | Joins parallel or mutually exclusive branches |
| 13 | **Output Delivery** | Actions | `#16A34A` | Dispatches verified response and records audit trail |

## All 9 Designed Node Execution States

NEXUS never relies on color alone to signal execution state; every state combines border weight, surface tint, border dash style, and explicit textual/monospace status indicators:

1. **Default (Idle)**: `#FFFFFF` fill, `#D5DCE6` 1.2px border.
2. **Hover**: `#F8FAFC` tint, `#93C5FD` 1.8px border, revealed port handles.
3. **Selected**: `#F3F7FF` tint, `2.4px #0866FF` focus ring + outer selection halo; syncs Right Inspector.
4. **Running**: `#E7F1FF` tint, `2.4px #0866FF` border, active pulse halo, streaming latency label.
5. **Completed**: `#E8F7EE` tint, `2px #16A34A` border, `OK` status cue + millisecond duration.
6. **Failed**: `#FDECEC` tint, `2.4px #DC4545` border, explicit HTTP/error code badge (`HTTP 504`), opens Error Details Drawer.
7. **Waiting (Approval)**: `#FFF4DB` tint, `2.2px #D97706` border, SLA countdown badge.
8. **Disabled**: `#F0F3F8` fill, `60%` opacity, explicitly labeled `DISABLED`.
9. **Skipped**: `#FFFFFF` fill, `55%` opacity, dashed `#94A3B8` border for unmatched conditional branches.
