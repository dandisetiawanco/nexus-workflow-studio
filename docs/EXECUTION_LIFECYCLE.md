# Execution Lifecycle Specification

NEXUS models workflow runs as an observable, deterministic state machine. All 7 lifecycle stages are designed at full desktop resolution (`1440 x 1000 px`) on Page 04 (`04 — Workflow Execution States`) and wired together inside FigCraft as an interactive prototype flow.

![NEXUS 7-State Execution Lifecycle Sequence](../previews/execution-states/08-full-execution-sequence-overview.png)

## Designed Lifecycle States (Page 04)

| Frame | State | Canvas & Inspector Behavior | Prototype Exit Path(s) |
| :--- | :--- | :--- | :--- |
| **Frame A** | **Workflow Ready** | Preflight checklist passes (`20` nodes validated, credentials bound, fallback armed); `Run Workflow` CTA active in `#0866FF`; console displays empty ready prompt. | Click `Run Workflow` -> **Frame B** |
| **Frame B** | **Execution Running** | Upstream ingestion nodes turn green (`Completed`); active `Intent Classification Agent` displays blue focus halo and streaming token progress bar in the right inspector. | `Route Decision` -> **Frame C**; `Simulate Fail` -> **Frame D** |
| **Frame C** | **Conditional Branch** | `Conditional Router` highlights in `#7954C9` purple, evaluates rule #2 (`intent == "billing"` -> `TRUE`), illuminates Branch B green, and marks unmatched Branches A & C `Skipped`. | `Finish Execution` -> **Frame G**; `Low Conf` -> **Frame F** |
| **Frame D** | **Execution Failure** | `Diagnostic API` highlights crimson (`HTTP 504 · Timeout 30s`); red dashed failure edge arms `Retry Controller`; Error Details Drawer opens with stack trace and `Retry Failed Node` CTA. | `Trigger Auto-Recovery` -> **Frame E** |
| **Frame E** | **Automatic Recovery** | `Retry Controller` activates in amber (`Attempt 2/3 -> Failover`), switches cleanly to `Fallback AI Model`, and restores green execution flow into `Response Delivery`. | `Deliver Recovered` -> **Frame G** |
| **Frame F** | **Human Approval** | Workflow pauses at amber `Human Review` gate (`Confidence 0.78 < 0.85`); full parent workspace dims behind a 45% `#0F172A` scrim with a centered Approval Modal displaying AI draft, SLA timer, and Approve / Request Changes / Reject actions. | `Approve & Resume` -> **Frame G**; `Reject & Escalate` -> **Frame D** |
| **Frame G** | **Execution Completed** | Full converged green path, top summary banner displaying illustrative execution telemetry, and verified final JSON payload output with `Run Again` loop reset. | `Run Again` -> **Frame A** |

## Post-Run Observability (Screens 07 & 08)

After a run finishes, **Execution History** (`07-execution-history.png`) indexes every execution by ID, workflow, trigger type, status (`COMPLETED`, `RECOVERED`, `APPROVAL`, `FAILED 504`), duration, token count, estimated cost, and retry count. Selecting any row opens **Execution Detail** (`08-execution-detail.png`), exposing the span-by-span millisecond waterfall alongside structured span input/output JSON.
