# Workflow Engine Specification (Proposed)

> **Scope Note:** This document specifies the conceptual graph model and execution semantics designed for the NEXUS Visual Workflow Studio. It is an architectural design specification, not a deployed engine.

## Declarative Graph Model

Each NEXUS workflow is modeled as a versioned JSON graph consisting of:

- **Nodes**: Typed units of computation (`trigger`, `ai_agent`, `ai_model`, `decision`, `router`, `api`, `database`, `transform`, `human_approval`, `retry`, `error_handler`, `merge`, `output`) with explicit `id`, `type`, `config`, `position`, and `errorPolicy`.
- **Ports**: Named input and output anchors carrying typed JSON schemas so downstream parameter mapping can be validated statically.
- **Edges**: Directed Bézier connections between source output ports and target input ports, annotated with semantic channel types:
  - `data` (`#0866FF`): Standard payload handoff.
  - `success` (`#16A34A`): Verified active path or passed policy gate.
  - `decision` (`#7954C9`): Evaluated conditional branch route.
  - `approval` (`#D97706`): Human review pause path.
  - `error` (`#DC4545` dashed): Exception, timeout, or schema failure hook.

## Reference Flagship Graph: Customer Intelligence & Autonomous Support

The flagship workflow designed across Page 03 (`Visual Workflow Builder` and the expanded `23-Node Architecture Graph`) demonstrates four distinct orchestration phases:

![Customer Intelligence & Autonomous Support Architecture](../assets/diagrams/intelligence-connected-architecture.svg)

1. **Stage 01: Ingestion & Context (4 Nodes)**: `Webhook Trigger` -> `Validate Request` -> `Normalize Customer Data` -> `Retrieve Customer Context`.
2. **Stage 02: AI Triage & Routing (3 Nodes)**: `Vector Knowledge Search` -> `Intent Classification Agent` -> `Conditional Router`.
3. **Stage 03: Specialist, Approval & Recovery Branches (14 Nodes)**:
   - **Branch A (General Support)**: `Knowledge Retrieval Agent` -> `Generate Response` -> `Confidence Check` -> High (`>= 0.85`) delivers directly; Low (`< 0.85`) routes to `Human Review`.
   - **Branch B (Billing)**: `Retrieve Billing Record` -> `Billing Specialist Agent` -> `Policy Validation` -> `Generate Billing Reply`.
   - **Branch C (Technical Issue)**: `Technical Specialist Agent` -> `Diagnostic API` -> `Resolution Agent`.
   - **Branch D (Error Recovery)**: `Retry Controller` -> `Fallback AI Model` -> recovers to `Response Delivery` or escalates to `Escalation Queue`.
4. **Stage 04: Convergence & Audit (2 Nodes)**: All valid outputs converge into `Response Delivery` -> `Save Execution Log`.

## Scheduling, Branching & Data Propagation

- **Topological Dispatch**: A node becomes runnable once its required upstream branch activates and emits a schema-valid payload.
- **Unmatched Branch Pruning**: When `Conditional Router` selects Branch B (`intent == "billing"`), unmatched sibling branches (`A` and `C`) transition explicitly to `Skipped` (dashed muted card appearance on canvas) rather than remaining ambiguous.
- **Checkpoint Pausing**: Reaching `Human Approval` persists the execution state snapshot in durable storage, releasing worker threads until an operator submits `Approve & Resume`, `Request Changes`, or `Reject & Escalate`.
