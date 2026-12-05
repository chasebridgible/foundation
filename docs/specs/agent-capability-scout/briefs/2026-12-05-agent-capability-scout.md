# Agent Capability Scout — 2026-12-05

Run ID: `2026-12-05-agent-scout-01`  
Status: complete pending routine protected-flow publication  
Compared with: `2026-11-28-agent-scout-01` recorded scout state

## Sources checked

| Source | Result |
| --- | --- |
| OpenAI News | Fetched; new scoped alignment-measurement item. |
| Anthropic News | Fetched; no newly dated scoped item. |
| Google AI Developers | Fetched; new scoped agent-anomaly-detection item. |
| Addy Osmani blog | Fetched; unchanged. |

## Findings

- **7/10 — complementary agent-evaluation evidence:** OpenAI combines static regressions, production and training observation, and adversarial auditing; each signal exposes weaknesses the others miss, and validated discoveries feed back into controlled evaluation.
- **6/10 — behavior-aware resource anomaly detection:** Google uses inexpensive trace screening before an LLM reads suspicious sessions, distinguishing wasteful loops from legitimate high-cost work without adding execution latency.

## Principle-candidate decision

Both findings were separately tested against `docs/principles/ai-evals-principles.html`. Neither is a standalone additive principle: the current doctrine already requires complementary signals, production-like environments, trace inspection, resource stability, and calibrated evaluation. Two rejected candidates preserve that decision; no principles document changed.

## Next action

Publish this routine scout checkpoint through the protected GitHub flow, notify `@chasebridgible` through the GitHub App PR comment, then merge after required checks pass.
