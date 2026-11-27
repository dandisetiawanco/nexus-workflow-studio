<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/nexus-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/branding/nexus-logo-light.svg">
  <img alt="NEXUS: Intelligent Workflow Studio" src="assets/branding/nexus-logo-light.svg" width="320">
</picture>

<br/><br/>

<a href="previews/workflow-editor/01-visual-workflow-builder-flagship.png">
  <img src="assets/animations/nexus-hero-banner.svg" alt="NEXUS Intelligent Workflow Studio animated architecture banner showing interconnected workflow nodes, conditional branching, automatic error recovery, and convergence" width="100%">
</a>

<sub>Animated SVG hero (pure CSS, zero JavaScript, respects <code>prefers-reduced-motion</code>). Static fallback: <a href="assets/animations/nexus-hero-banner-static.png"><code>assets/animations/nexus-hero-banner-static.png</code></a></sub>

<br/><br/>

**Product Design Concept · Interactive FigCraft Prototype · Proposed System Architecture**  
Creative Production by **[NGOPREK DIGITAL](https://www.ngoprekdigital.site/)**

[Flagship Studio](#flagship-visual-workflow-studio) · [Architecture](#intelligence-connected) · [Execution Lifecycle](#execution-lifecycle) · [Error Recovery](#intelligent-error-recovery) · [Design System](#design-system) · [Prototype](#interactive-prototype) · [Documentation](#documentation)

</div>

---

## Overview

**NEXUS** (*"Intelligence, connected."*) is an enterprise desktop web application concept for designing, configuring, orchestrating, and monitoring AI-powered workflows.

Rather than treating AI agents as opaque prompt scripts or relying on generic linear automation forms, NEXUS explores an infinite visual canvas where multi-agent reasoning, conditional logic, confidence thresholds, human approval gates, and deterministic failure recovery live side-by-side in one cohesive engineering studio.

> **Transparency Notice:** This repository publishes the complete editable **FigCraft design system, 20 desktop screens (15 Light Mode + 5 Dark Mode), 7-state interactive prototype, and proposed engineering architecture**. NEXUS does not currently execute live AI agents, production webhooks, database queries, or third-party integrations. All telemetry metrics, provider listings, and masked API key interfaces (`nx_live_••••••••••••84f2`) are illustrative design concepts. No affiliation with Meta, Figma, or any third-party vendor is implied.

### Verified Deliverable Summary

| Metric | Verified Value | Source |
| :--- | :--- | :--- |
| **Editable FigCraft Document** | `design/NEXUS-Workflow-Studio.figcraft` (`170 KB`) | 9 organized pages, `2,057` editable layers |
| **Desktop Product Screens** | `20` full desktop frames (`1440 x 1000 px`) | `15` Light Mode + `5` Dark Mode + `1280x900` & `1920x1080` responsive editor specs |
| **Flagship Workflow Topology** | `23` connected nodes across `4` semantic branches | *Customer Intelligence & Autonomous Support* |
| **Execution Storyboard** | `7` full-size state frames (`1440 x 1000 px`) | `1` native prototype flow with `10` wired FigCraft transitions |
| **Reusable Design System** | `29` native FigCraft Components | `2` variable collections (`NEXUS Colors` Light/Dark + `NEXUS Scale`), `25` variables |

---

## Flagship Visual Workflow Studio

The visual workflow editor is the centerpiece of NEXUS (`Page 03 — Visual Workflow Studio`). Built for high-density desktop engineering sessions, it pairs a searchable **Node Library** (Triggers, AI Orchestration, Logic & Routing, Data & Integrations, Resilience & Actions), a central **Infinite Dot-Grid Canvas** with semantic group boundaries and a live **Minimap**, a **Tabbed Node Inspector** (`Parameters / Settings / Input / Output`), and a collapsible **Bottom Execution Console** showing millisecond waterfalls and structured logs.

<p align="center">
  <img src="previews/workflow-editor/01-visual-workflow-builder-flagship.png" alt="NEXUS Flagship 1440x1000 Visual Workflow Builder showing searchable Node Library, 20-node branching canvas, Intent Classification Agent Inspector, and Bottom Execution Console" width="100%">
</p>
<p align="center"><em>Flagship 1440 x 1000 Visual Workflow Builder: searchable Node Library, multi-branch dot-grid canvas, selected Intent Classification Agent parameters, and Execution Timeline console.</em></p>

### Complete 23-Node Architecture Graph

Below the primary viewport sits the spacious 100%-scale topology map for **Customer Intelligence & Autonomous Support**, detailing all 23 connected nodes across ingestion, AI triage, three specialist resolution branches, human-in-the-loop review, automatic failover recovery, and audit convergence.

<p align="center">
  <img src="previews/workflow-editor/02-complete-23-node-workflow-graph.png" alt="Expanded 23-node Customer Intelligence and Autonomous Support workflow architecture graph" width="100%">
</p>

### Responsive Studio Adaptation (`1280 x 900` Compact Laptop vs. `1920 x 1080` Ultrawide)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/workflow-editor/03-responsive-1280x900-laptop.png" alt="NEXUS 1280x900 Compact Laptop responsive editor with collapsed 56px icon rail" width="100%">
      <p align="center"><strong>1280 x 900 Compact Laptop</strong><br/><sub>Left library collapses into a 56px category icon rail and bottom console docks to a 44px summary strip, maximizing canvas area.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/workflow-editor/04-responsive-1920x1080-ultrawide.png" alt="NEXUS 1920x1080 Ultrawide Studio editor with dual inspector and 3-column console" width="100%">
      <p align="center"><strong>1920 x 1080 Ultrawide Studio</strong><br/><sub>Unlocks a 440px dual-pane inspector (parameters + live JSON diff) alongside a 3-column waterfall, log, and cost console.</sub></p>
    </td>
  </tr>
</table>

---

## Intelligence, Connected

NEXUS encodes system semantics directly into graph geometry and color so operators can read routing decisions at a glance without opening raw logs: **Blue (`#0866FF`)** for standard data flow, **Purple (`#7954C9`)** for conditional decision logic, **Green (`#16A34A`)** for verified active/success execution, **Amber (`#D97706`)** for human approval or retry failover, and **Red Dashed (`#DC4545`)** for error propagation.

<p align="center">
  <img src="assets/diagrams/intelligence-connected-architecture.svg" alt="NEXUS Intelligence Connected system architecture diagram showing Webhook Trigger through AI Classification, Conditional Router, five branches, and convergence into Response Delivery and Execution Logging" width="100%">
</p>

### Conceptual Execution & Routing Motion

The two lightweight CSS-animated SVGs below are **conceptual visualizations** illustrating sequential payload progression and conditional switch activation (no JavaScript; static under `prefers-reduced-motion`).

<p align="center">
  <img src="assets/animations/workflow-execution-flow.svg" alt="Conceptual animation showing data flowing through five workflow stages" width="100%">
</p>
<p align="center">
  <img src="assets/animations/conditional-branching.svg" alt="Conceptual animation showing Conditional Router activating General Support, Billing Specialist, and Technical Diagnostic branches" width="100%">
</p>

---

## Execution Lifecycle

Every stage of a workflow run is designed at full `1440 x 1000` desktop scale on **Page 04 (`04 — Workflow Execution States`)**: **Ready (A)**, **Running (B)**, **Conditional Branch (C)**, **Execution Failure (D)**, **Automatic Recovery (E)**, **Human Approval Gate (F)**, and **Execution Completed (G)**.

<p align="center">
  <img src="assets/animations/execution-storyboard-tour.gif" alt="Sequential animated walkthrough cycling through all 7 designed FigCraft execution storyboard frames from Ready through Failure, Automatic Recovery, Human Approval, and Completion" width="100%">
</p>
<p align="center"><em>Sequential GIF tour assembled directly from the 7 exported FigCraft storyboard frames (illustrative state walkthrough, not a live backend capture).</em></p>

<details>
  <summary><strong>Inspect full 7-frame storyboard contact sheet &amp; Human Approval Modal</strong></summary>
  <br/>
  <p align="center">
    <img src="previews/execution-states/08-full-execution-sequence-overview.png" alt="Overview of all 7 NEXUS execution storyboard frames" width="100%">
  </p>
  <p align="center">
    <img src="previews/execution-states/06-frame-f-human-approval.png" alt="Frame F Human Approval modal presented over a 45 percent slate scrim above the paused workflow canvas" width="90%">
  </p>
</details>

---

## Intelligent Error Recovery

Failure recovery is modeled as an explicit graph topology rather than hidden error logs. When an upstream integration times out (`HTTP 504`), the failed node triggers the **Retry Controller** (`3x exponential backoff`), switches to a designated **Fallback AI Model**, validates the recovered response, and converges back into **Response Delivery**, or routes to the **Escalation Queue** if recovery fails.

<p align="center">
  <img src="assets/diagrams/error-recovery-architecture.svg" alt="Proposed Intelligent Error Recovery architecture diagram from Primary Agent through API Failure, Retry Controller, Fallback Model, Recovery Decision, Successful Output, and Escalation Queue" width="100%">
</p>

<p align="center">
  <img src="assets/animations/failure-and-recovery.svg" alt="Conceptual animation showing HTTP 504 API failure activating Retry Controller, Fallback AI Model, and recovered output" width="100%">
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/execution-states/04-frame-d-execution-failure.png" alt="Frame D Execution Failure showing Diagnostic API HTTP 504 timeout and Error Details Drawer" width="100%">
      <p align="center"><strong>Frame D: Execution Failure (HTTP 504)</strong><br/><sub>Failed node highlights crimson with dashed error trace and slide-over Error Details Drawer exposing stack trace and Retry CTA.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/execution-states/05-frame-e-automatic-recovery.png" alt="Frame E Automatic Recovery showing Retry Controller failing over to Fallback AI Model" width="100%">
      <p align="center"><strong>Frame E: Automatic Recovery</strong><br/><sub>Retry Controller activates Fallback AI Model in amber, restores green execution continuity, and preserves customer SLA.</sub></p>
    </td>
  </tr>
</table>

---

## Enterprise Product Showcase

Beyond the canvas editor, NEXUS defines a complete **15-screen desktop enterprise workspace** unified by one primary navigation shell, global `Cmd+K` command palette, and consistent tabular data density.

### Operations, Overlays & Workflow Governance

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/dashboard/01-overview-dashboard.png" alt="Screen 01 Overview Dashboard with live telemetry strip, 7-day volume chart, agent health, and workflows table" width="100%">
      <p align="center"><strong>01 · Overview Dashboard &amp; Application Shell</strong><br/><sub>Asymmetric operations hero strip, pending approval attention queue, 7-day execution volume chart, and active production table.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/dashboard/00-command-palette-and-overlays.png" alt="NEXUS Command Palette Cmd+K and 9 enterprise overlays showcase" width="100%">
      <p align="center"><strong>Command Palette (Cmd+K) &amp; 9 Overlays</strong><br/><sub>Keyboard command palette, Shift+A add-node popover, context menu, publish diff dialog, destructive confirmation, and shortcuts.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/workflow-editor/05-workflow-library.png" alt="Screen 02 Workflow Library with miniature node graph thumbnails" width="100%">
      <p align="center"><strong>02 · Workflow Library</strong><br/><sub>Graph preview cards with live miniature node topologies, owner attribution, environment badges, and run success rates.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/workflow-editor/08-ai-workflow-assistant.png" alt="Screen 15 AI Workflow Assistant split screen showing prompt conversation and green staged node patches" width="100%">
      <p align="center"><strong>15 · AI Workflow Assistant</strong><br/><sub>Split-pane architect assistant proposing staged green <code>+NEW</code> resilience nodes and edges before applying edits to the canvas.</sub></p>
    </td>
  </tr>
</table>

### AI Agents, Knowledge Retrieval & Observability

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/ai-agents/02-ai-agent-configuration.png" alt="Screen 06 AI Agent Configuration split screen with system instructions, least-privilege tools, and live test playground" width="100%">
      <p align="center"><strong>06 · AI Agent Configuration &amp; Playground</strong><br/><sub>Model + failover selector, deterministic JSON system prompt, least-privilege tool toggles, and interactive sandbox tester.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/ai-agents/03-knowledge-base.png" alt="Screen 10 Knowledge Base vector collections and semantic retrieval playground" width="100%">
      <p align="center"><strong>10 · Knowledge Base &amp; Vector Retrieval</strong><br/><sub>Managed vector collections with chunk/dimension telemetry and a live cosine similarity retrieval test playground.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/analytics/02-execution-detail.png" alt="Screen 08 Execution Detail span waterfall debugger and recovered JSON inspector" width="100%">
      <p align="center"><strong>08 · Execution Detail &amp; Span Debugger</strong><br/><sub>Millisecond span waterfall tracing HTTP 504 failover recovery alongside structured span JSON payloads.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/analytics/03-analytics.png" alt="Screen 11 Enterprise Analytics and AI Token Economics dashboard" width="100%">
      <p align="center"><strong>11 · Enterprise Analytics &amp; Token Economics</strong><br/><sub>30-day throughput vs. failure trends, cost breakdown by AI provider, failure root causes, and p50/p95 latency rankings.</sub></p>
    </td>
  </tr>
</table>

<details>
  <summary><strong>Explore remaining 7 enterprise screens (Templates, Agent Directory, Execution History, Integrations, Team RBAC, Settings, Version Diff)</strong></summary>
  <br/>
  <table>
    <tr>
      <td width="50%"><img src="previews/workflow-editor/06-workflow-templates.png" alt="Screen 04 Workflow Templates Catalog" width="100%"><p align="center"><sub><strong>04 · Workflow Templates</strong> (7 enterprise blueprints)</sub></p></td>
      <td width="50%"><img src="previews/ai-agents/01-ai-agent-directory.png" alt="Screen 05 AI Agent Directory" width="100%"><p align="center"><sub><strong>05 · AI Agent Directory</strong> (6 specialists + governance quota strip)</sub></p></td>
    </tr>
    <tr>
      <td width="50%"><img src="previews/analytics/01-execution-history.png" alt="Screen 07 Execution History Data Table" width="100%"><p align="center"><sub><strong>07 · Execution History</strong> (tabular run ledger with retry tracking)</sub></p></td>
      <td width="50%"><img src="previews/integrations/01-integrations.png" alt="Screen 09 Integrations Catalog" width="100%"><p align="center"><sub><strong>09 · Integrations</strong> (illustrative AI, DB &amp; webhook connectors)</sub></p></td>
    </tr>
    <tr>
      <td width="50%"><img src="previews/integrations/02-team-management.png" alt="Screen 12 Team Management RBAC and Audit Log" width="100%"><p align="center"><sub><strong>12 · Team Management</strong> (RBAC roles &amp; immutable audit log)</sub></p></td>
      <td width="50%"><img src="previews/integrations/03-settings.png" alt="Screen 13 Workspace Settings and Masked API Keys" width="100%"><p align="center"><sub><strong>13 · Settings</strong> (masked API key rotation &amp; environment guardrails)</sub></p></td>
    </tr>
    <tr>
      <td colspan="2"><img src="previews/workflow-editor/07-workflow-version-history.png" alt="Screen 14 Workflow Version History and Visual Diff" width="100%"><p align="center"><sub><strong>14 · Workflow Version History &amp; Visual Diff</strong> (Dev vs. Production release comparison)</sub></p></td>
    </tr>
  </table>
</details>

---

## Light and Dark Experience

NEXUS maintains dual-mode parity through the native **`NEXUS Colors`** variable collection (`Light` and `Dark` modes). Dark Mode replaces harsh pure black with calibrated obsidian surfaces (`#0D1422` base, `#141E30` surface, `#1C293E` elevated, `#2B3950` hairline borders, `#4D8DFF` primary accent) tuned for extended workflow engineering sessions.

<p align="center">
  <img src="previews/dark-mode/07-light-vs-dark-comparison.png" alt="Side-by-side comparison of NEXUS Light Mode and Dark Mode across the Visual Workflow Builder and Overview Dashboard" width="100%">
</p>
<p align="center"><em>Side-by-side Light vs. Dark parity across the Visual Workflow Builder (top) and Overview Dashboard (bottom).</em></p>

<details>
  <summary><strong>View all 5 Dark Mode desktop screens (Overview, Workflow Builder, Agent Config, Execution Detail, Analytics)</strong></summary>
  <br/>
  <p align="center">
    <img src="previews/dark-mode/06-dark-mode-suite-overview.png" alt="Overview of all 5 NEXUS Dark Mode enterprise desktop screens" width="100%">
  </p>
</details>

---

## Design System

The NEXUS Design System (`Page 01` & `Page 06`) aligns **Astryx** accessibility and density discipline with a custom visual programming node language. Every token and component count below is verified directly against `design/NEXUS-Workflow-Studio.figcraft`:

- **Brand Identity & Typography**: Original 3-node directed ribbon mark (`assets/icons/`), WCAG 2.2 AA verified palette (`#0866FF` at `4.65:1`, `#17243C` at `15.5:1`, `#F1F5F9` on `#0D1422` at `16.9:1`), `Avenir Next` display, `Helvetica Neue` UI sans, and `JetBrainsMonoNL Nerd Font` tabular monospace.
- **2 Variable Collections (`25` Variables)**: `NEXUS Colors` (`18` Light/Dark semantic tokens) and `NEXUS Scale` (`7` spacing & corner radius tokens).
- **29 Native FigCraft Components**: `7` button states, `4` input/search states, `5` status badges, and all `13` reusable workflow node variants paired with `9` non-color-redundant execution states and `5` semantic Bézier connector styles.

<p align="center">
  <img src="assets/animations/nexus-brand-motion.svg" alt="NEXUS Brand Motion conceptual SVG animating signal flow across the 3-node ribbon mark" width="88%">
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/branding/nexus-brand-identity.png" alt="NEXUS Brand Identity Board showing logo lockups, construction grid, WCAG AA colors, and typography" width="100%">
      <p align="center"><strong>Brand Identity &amp; Token Foundations</strong></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/design-system/02-workflow-node-system-13-variants-9-states.png" alt="NEXUS Workflow Node System showing all 13 node variants, 9 execution states, and 5 semantic connector styles" width="100%">
      <p align="center"><strong>Workflow Node System (13 Variants + 9 States + Connectors)</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="previews/design-system/01-astryx-core-controls.png" alt="Astryx-aligned core controls including buttons, inputs, focus rings, badges, tabs, and toasts" width="100%">
      <p align="center"><strong>Astryx Core Controls, Forms &amp; Feedback</strong></p>
    </td>
    <td width="50%" valign="top">
      <img src="previews/design-system/03-enterprise-data-and-resilience-states.png" alt="Enterprise resilience states showing Empty Workspace, Loading Skeleton, and Actionable Error Recovery" width="100%">
      <p align="center"><strong>Data Density &amp; Resilience States (Empty / Loading / Error)</strong></p>
    </td>
  </tr>
</table>

---

## Interactive Prototype

Page 04 (`04 — Workflow Execution States`) contains a live native FigCraft prototype flow (**`NEXUS Execution & Recovery Lifecycle`**) wired with **10 interactive transitions** (`smartAnimate` and `dissolve`, `240-340ms`, `easeOut`) covering:

- **Happy Path**: `Frame A (Ready)` -> `Frame B (Running)` -> `Frame C (Conditional Branch)` -> `Frame G (Completed)` -> `Frame A (Reset)`
- **Failure & Failover Path**: `Frame B (Simulate Fail)` -> `Frame D (HTTP 504 Failure)` -> `Frame E (Automatic Recovery)` -> `Frame G (Completed)`
- **Human-in-the-Loop Path**: `Frame C (Low Confidence)` -> `Frame F (Human Approval Modal over 45% Scrim)` -> `Approve & Resume (Frame G)` or `Reject & Escalate (Frame D)`

<p align="center">
  <img src="previews/design-system/04-motion-architecture-and-prototype-map.png" alt="NEXUS Motion Timing Ladder, 7-state wired prototype topology, and prototype vs engineering scope contract" width="100%">
</p>

See [`docs/PROTOTYPE.md`](docs/PROTOTYPE.md) for step-by-step presentation instructions and an explicit breakdown of native prototype behavior versus production handoff animations.

---

## Design Engineering Workflow

NEXUS was crafted transparently using an AI-assisted design engineering pipeline connecting **Google Antigravity**, **FigCraft Desktop**, **FigCraft MCP** live canvas streaming, **Astryx** enterprise design principles, and **Anti-Slop Mode 1 (DURING)** quality enforcement.

<p align="center">
  <img src="assets/diagrams/design-engineering-workflow.svg" alt="NEXUS AI-assisted design engineering production workflow diagram" width="100%">
</p>

Full workflow notes are documented in [`docs/DESIGN_WORKFLOW.md`](docs/DESIGN_WORKFLOW.md).

---

## Proposed Technical Architecture

> **Future Implementation Blueprint:** The architecture below outlines how NEXUS is designed to be engineered in future phases. It is a technical specification only; no production frontend or backend codebase exists in this repository yet.

<p align="center">
  <img src="assets/diagrams/proposed-technical-architecture.svg" alt="Proposed 7-layer technical architecture for NEXUS spanning Next.js XYFlow Astryx UI, FastAPI Python workers, AI orchestration, PostgreSQL pgvector, Redis, and observability" width="100%">
</p>

- **Proposed Frontend**: Next.js, React, TypeScript, React Flow / XYFlow, Astryx, StyleX.
- **Proposed Backend**: Python, FastAPI, PostgreSQL (`pgvector`), Redis queues, background execution workers, WebSocket / SSE live event streaming.
- **Proposed AI Infrastructure**: Multi-provider LLM adapters, least-privilege tool execution, strict JSON Schema enforcement, semantic RAG retrieval, span tracing, and exponential retry + fallback policies.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/WORKFLOW_ENGINE.md`](docs/WORKFLOW_ENGINE.md) for layer-by-layer specifications.

---

## Getting Started

Because this repository publishes the editable FigCraft design project and architecture documentation (not a compiled web application), no `npm` or `pip` installation is required.

1. **Clone the repository**:
   ```bash
   git clone https://github.com/dandisetiawanco/nexus-workflow-studio.git
   cd nexus-workflow-studio
   ```
2. **Locate the editable FigCraft source file**:
   ```text
   design/NEXUS-Workflow-Studio.figcraft
   ```
3. **Open in FigCraft Desktop**:
   Launch **FigCraft Desktop** and open `design/NEXUS-Workflow-Studio.figcraft`.
4. **Explore all 9 structured pages**:
   - `01 — Brand Identity` through `09 — Product Showcase`.
5. **Run the interactive prototype**:
   Switch to `04 — Workflow Execution States`, select `Frame A — Workflow Ready`, and press `Alt+Cmd+Enter` (Present) or `Shift+Space` (Preview) to step through the happy, failover, and approval flows.
6. **Inspect reusable components & variables**:
   Open `06 — Design System` to inspect all `29` native FigCraft Components and toggle the `NEXUS Colors` Light/Dark modes across the `25` document variables.

---

## Documentation

| Document | Focus |
| :--- | :--- |
| [`docs/PRODUCT_OVERVIEW.md`](docs/PRODUCT_OVERVIEW.md) | Vision, target personas, and verified completed design inventory |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Proposed 7-layer technical blueprint for future implementation |
| [`docs/WORKFLOW_ENGINE.md`](docs/WORKFLOW_ENGINE.md) | Declarative DAG model, semantic edge channels, and 23-node topology |
| [`docs/NODE_SYSTEM.md`](docs/NODE_SYSTEM.md) | Standardized anatomy for all 13 node variants and 9 execution states |
| [`docs/AI_ORCHESTRATION.md`](docs/AI_ORCHESTRATION.md) | Agent config, least-privilege tools, RAG grounding, and AI Assistant |
| [`docs/EXECUTION_LIFECYCLE.md`](docs/EXECUTION_LIFECYCLE.md) | Full 7-state runtime sequence and post-run waterfall debugging |
| [`docs/ERROR_RECOVERY.md`](docs/ERROR_RECOVERY.md) | HTTP 504 detection, Retry Controller backoff, Fallback AI, and escalation |
| [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | Exact tokens, color tables, typography, spacing, and resilience states |
| [`docs/PROTOTYPE.md`](docs/PROTOTYPE.md) | Verified 10 wired FigCraft transitions, journeys, and scope boundaries |
| [`docs/ACCESSIBILITY.md`](docs/ACCESSIBILITY.md) | WCAG 2.2 AA contrast audit, non-color signaling, keyboard & motion rules |
| [`docs/DESIGN_WORKFLOW.md`](docs/DESIGN_WORKFLOW.md) | Transparent Antigravity, FigCraft MCP, Astryx, and Anti-Slop workflow |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Realistic 8-phase roadmap separating completed Phase 01 from future builds |

---

## Roadmap

- [x] **Phase 01: Product Design and Interactive Prototype** (Brand system, 15 Light + 5 Dark screens, 23-node graph, 7-state wired prototype, 29 native components, 25 Light/Dark variables)
- [ ] **Phase 02: Interactive Frontend and Node Editor** (Next.js, React, TypeScript, XYFlow, Astryx, StyleX)
- [ ] **Phase 03: Workflow Execution Engine** (Python, FastAPI, Redis workers, SSE streaming, approval checkpoints)
- [ ] **Phase 04: AI Agent Orchestration** (Multi-provider adapters, JSON Schema validation, `pgvector` RAG, failover)
- [ ] **Phase 05: Integration Adapters** (Sandboxed webhooks, REST, PostgreSQL, Slack, GitHub, vault secrets)
- [ ] **Phase 06: Execution Monitoring and Observability** (Span waterfalls, token cost ledger, replay engine)
- [ ] **Phase 07: Collaboration, Permissions, and Versioning** (Diffing, Dev/Prod promotion, RBAC, audit logs)
- [ ] **Phase 08: Production Deployment and Security** (Container hardening, PII redaction tests, secret rotation)

---

## Credits & License

<p align="center">
  <img src="previews/showcase/03-light-vs-dark-and-studio-credit.png" alt="NEXUS Light vs Dark Showcase and NGOPREK DIGITAL Studio Closing Plate" width="100%">
</p>

**Creative Production by NGOPREK DIGITAL**  
*Connect. Collaborate. Create.*

- **GitHub**: [github.com/dandisetiawanco](https://github.com/dandisetiawanco)
- **Personal Website**: [dandisetiawan.id](https://www.dandisetiawan.id/)
- **NGOPREK DIGITAL**: [ngoprekdigital.site](https://www.ngoprekdigital.site/)
- **Instagram**: [instagram.com/ngoprekdigital](https://www.instagram.com/ngoprekdigital/)

Copyright (c) 2026 NGOPREK DIGITAL / Dandi Setiawan. All Rights Reserved. See [`LICENSE`](LICENSE) for portfolio inspection terms and third-party trademark notices.
