# Google AI Developers evidence — 2026-12-16 scout run

- Source ID: `google-ai-developers`
- Registry URL: https://developers.googleblog.com/en/search/?technology_categories=AI
- Retrieved: 2026-12-16T13:19:45Z

## Observed state

Two new in-scope posts appeared after the December 14 checkpoint.

1. “Tuning evaluation metrics to your agent's domain” (December 14) shows a workflow that starts from production traces, turns stable domain rules into fixed checks, limits judge context to the responsible sub-agent, calibrates judgments with human labels, reruns an unchanged metric to distinguish rubric defects from judge variance, and holds out traces before registration.
2. “Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog” (December 14) argues that agent discovery must be coupled to identity, tenant authorization, policy, and a human approval boundary before consequential invocation; it also distinguishes authoritative local catalogs from fallback discovery indexes.

## Decision

Normalized two findings. The metric workflow is the highest-interest item because it provides a repeatable route from observed trace failures to stable, reviewable metrics. Discovery-and-trust confirms that capability discovery must not bypass the execution authority boundary. Both reinforce existing Foundation eval and authority doctrine rather than adding a standalone principle.
