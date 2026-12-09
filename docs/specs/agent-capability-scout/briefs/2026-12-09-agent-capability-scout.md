# Agent Capability Scout — 2026-12-09

Run ID: `2026-12-09-agent-scout-01`  
Status: complete pending protected-flow checks and owner review of a principles patch  
Compared with: `2026-12-06-agent-scout-01`

## Sources checked

| Source | Result |
| --- | --- |
| OpenAI News | Fetched; new scoped vulnerability-response workflow. |
| Anthropic News | Fetched; no newly supported scoped finding. |
| Google AI Developers | Fetched; new longitudinal-evaluation and machine-to-machine access items. |
| Addy Osmani blog | Fetched; no new post on the exact enabled source URL. |

## Findings

- **8/10 — causal longitudinal agent evaluation:** Google runs production agent code through time-extended stateful simulations, preserves replayable snapshots, and judges each point only with contemporaneous information. This exposes memory, timing, and accumulated-side-effect failures that isolated turn scoring misses.
- **7/10 — independently reproduced consequential conclusions:** OpenAI uses Codex for investigation but validates observed exposure and temporary mitigations in controlled environments before coordinating a response.
- **6/10 — layered M2M agent authority:** Google combines an application entry gate and per-agent IAM policy so an autonomous caller is blocked from agents outside its assigned scope.

## Principle-candidate decision

The longitudinal-evaluation finding passed the standalone, additive, durable, and source-supported gate. It adds a concise AI Evals principle requiring forward-running stateful scenarios, contemporaneous-information judging, and replayable state when correctness depends on time, memory, or accumulated effects. The OpenAI independent-reproduction and Google M2M findings were rejected as restatements of existing Foundation doctrine.

## Next action

Run the scout and spec checks, publish the protected-flow PR, notify `@chasebridgible` through the GitHub App comment, and leave the PR open for owner judgment on the principles patch.
