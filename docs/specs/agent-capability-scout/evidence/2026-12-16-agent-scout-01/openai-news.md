# OpenAI News evidence — 2026-12-16 scout run

- Source ID: `openai-news`
- Registry URL: https://openai.com/news/
- Retrieved: 2026-12-16T13:19:45Z

## Observed state

New since the December 14 checkpoint: “Dynamic Weird Machine Programming” (December 15). The report describes a reasoning model that stays in an exploit loop at runtime: it inspects live target state, changes its next action, and succeeded across trials where a fixed exploit failed. It recommends AI-assisted exploitability testing as input to defensive prioritization.

“The judgement bubble” was also newly listed, but it is an editorial about the economics of human advice rather than a concrete agent-system capability, orchestration, memory, eval, tool-use, or reliability change; it was reviewed and excluded from normalized findings.

## Decision

Normalized one broad finding: runtime feedback can turn a model from a plan generator into an adaptive executor, increasing both useful testing power and the need for live containment and evidence-based risk assessment. This is strong supporting evidence for existing Foundation controls, not a distinct principle.
