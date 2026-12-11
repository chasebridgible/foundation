# Google AI Developers evidence — 2026-12-10 scout run

- Source ID: `google-ai-developers`
- Registry URL: https://developers.googleblog.com/en/search/?technology_categories=AI
- Retrieved: 2026-12-11T05:02:42Z
- Scope: Google AI developer, agent, model, tool, eval, and platform changes relevant to improving agent systems.

## Observed change

“Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM” (December 9) describes an agent workflow graph that composes model nodes with typed deterministic functions, exposes explicit fan-out/fan-in, bounded retries, timeouts, human input checkpoints, resumable workflow state, graph visualization, and tracing. The source distinguishes open-ended delegation from production paths needing business rules a model cannot bypass.

## Finding support

This supports the normalized finding that consequential agent workflows benefit from an explicit graph where deterministic policy, bounded retries, human gates, and observable receipts are represented as control-flow nodes rather than instructions buried in a model prompt. The pattern is broadly useful, but Foundation already requires bounded work, explicit gates, and inspectable handoffs; it is therefore not an additive principles-doc candidate.
