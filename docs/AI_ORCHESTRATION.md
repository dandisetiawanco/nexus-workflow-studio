# AI Agent Orchestration Model (Proposed)

> **Scope Note:** Model names, token figures, latency spans, and agent test playground outputs displayed in NEXUS screens are illustrative design examples. No live LLM calls are executed by this repository.

## Design Philosophy: Bounded Autonomy

Enterprise automation requires predictable contracts around probabilistic models. NEXUS designs AI agents as transparent, inspectable, least-privilege components rather than unconstrained black boxes.

![AI Agent Configuration & Test Playground](../previews/ai-agents/02-ai-agent-configuration.png)

## Agent Configuration Anatomy (Screen 06)

Each managed specialist agent (`Intent Classification Agent`, `Billing Specialist Agent`, `Technical Specialist Agent`, `Knowledge Retrieval Agent`, `Fallback Resilience Agent`, `SOC2 Security Triage Agent`) exposes five explicit governance controls:

1. **Model & Failover Pair**: Primary inference model paired with a designated fallback provider (for example, primary reasoning model with an alternate provider armed on `Retry Controller` failover), alongside deterministic `Temperature` (`0.20`) and `Max Tokens` (`2048`) limits.
2. **Versioned System Instructions**: Explicit classification domains, confidence calibration rules, and escalation conditions edited in monospace view.
3. **Least-Privilege Tool Permissions**: Explicit per-tool switches distinguishing read-only context access (`postgres.read_customer_context`, `vector.search_helpdesk_kb_v4`) from blocked write capabilities (`billing.execute_refund_write: OFF`).
4. **Knowledge Base Grounding (Screen 10)**: Bound vector collections (`helpdesk_kb_vec`, `billing_policy_vec`, `diagnostic_runbooks_vec`) with top-k cosine thresholds (`>= 0.78`) and an integrated Semantic Retrieval Test Playground.
5. **Strict Structured Output Enforcement**: JSON Schema validation ensuring downstream `Conditional Router` and `Confidence Check` nodes always receive typed fields (`intent`, `confidence`, `requiresHumanApproval`, `recommendedRoute`).

## Interactive Sandbox Evaluation

Before promoting an agent revision (`v3.2 -> v3.3`) into Production, designers and engineers use the split-screen **Test Playground** to replay sample payloads, inspect the structured JSON output, verify zero guardrail violations, and review estimated token usage and latency before publishing.

## AI Workflow Assistant (Screen 15)

NEXUS also explores an integrated natural-language **AI Workflow Assistant** (`15-ai-workflow-assistant.png`) where operators describe resilience requirements in plain text (such as adding a confidence threshold gate and API failover route) and inspect staged green `+NEW` graph patches before clicking **Apply to Canvas**.
