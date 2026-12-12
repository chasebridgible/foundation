# Agent Capability Scout — 2026-12-12

Run ID: `2026-12-12-agent-scout-01`  
Status: complete pending routine protected-flow publication  
Compared with: `2026-12-10-agent-scout-01`

## Sources checked

| Source | Result |
| --- | --- |
| OpenAI News | Fetched; new persistent-mode capability produced one broad finding. |
| Anthropic News | Unchanged since the prior checkpoint; risk-stage controls remain reinforcing evidence only. |
| Google AI Developers | No distinct broad change since the prior graph-workflow checkpoint. |
| Addy Osmani blog | Unchanged on the exact enabled source URL. |

## Finding

- **7/10 — persistent model execution raises the importance of harness control:** OpenAI’s persistent mode lets one model work for hours or more than a day, revise its assumptions, and improve through attempts. This increases the value of external bounded-work, durable-state, independent-evaluation, and authority controls; extra model runtime is not a substitute for those controls.

## Principle-candidate decision

The persistent-mode finding was tested separately against `docs/principles/agent-principles.html`. It is durable and source-supported, but not additive: Foundation already requires restartability, bounded verifiable units, durable state, independent evaluation, and human approval at high-risk boundaries. One rejected candidate records that decision; no principles document changed.

## Next action

Run the scout and spec checks, publish this routine checkpoint through the protected GitHub flow, notify `@chasebridgible` through the GitHub App PR comment, and merge only after required checks pass.
