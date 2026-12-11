# Agent Capability Scout — 2026-12-10

Run ID: `2026-12-10-agent-scout-01`  
Status: complete pending routine protected-flow publication  
Compared with: `2026-12-09-agent-scout-01` on its open, principles-patch branch

## Sources checked

| Source | Result |
| --- | --- |
| OpenAI News | Fetched; newest scoped item was a domain-specific science benchmark, with no new broad agent-system finding. |
| Anthropic News | Fetched; risk-stage controls reinforce existing Foundation high-risk-gate doctrine. |
| Google AI Developers | Fetched; new graph-workflow orchestration finding. |
| Addy Osmani blog | Unchanged on the exact enabled source URL. |

## Finding

- **7/10 — explicit workflow graphs separate policy from model discretion:** Google’s ADK Kotlin release represents deterministic business rules, fan-out/fan-in, bounded retries, human checkpoints, resumption, tracing, and visualization as explicit graph control flow. This reinforces a production pattern in which model decisions cannot bypass policy nodes.

## Principle-candidate decision

The workflow-graph finding was tested separately against `docs/principles/agent-principles.html`. It is durable and source-supported, but not additive: Foundation already requires explicit deterministic gates, bounded work, reviewable handoffs, and inspectable outcomes. One rejected candidate records that decision; no principles document changed.

## Next action

Run the scout and spec checks, publish this routine checkpoint through the protected GitHub flow, notify `@chasebridgible` through the GitHub App PR comment, and merge only after required checks pass.
