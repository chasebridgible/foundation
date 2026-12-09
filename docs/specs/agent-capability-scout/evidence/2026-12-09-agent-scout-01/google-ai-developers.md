# Google AI Developers evidence — 2026-12-09

- Source ID: `google-ai-developers`
- Registry URL: https://developers.googleblog.com/en/search/?technology_categories=AI
- Retrieved: 2026-12-09T11:15:19Z
- Scope: Google AI developer, agent, model, tool, eval, and platform changes relevant to improving agent systems.

## Observed current items

The December 7 article “Longitudinal simulations for evaluating AI health agents” runs production agent code, prompts, memory, and tools against stateful simulated users while isolating test storage and replacing wall time with a virtual event clock. It stores a complete state snapshot after each step, evaluates each decision only from information available at that point, and has a code-blind judge inspect compact timelines before opening relevant logs and citing exact messages and tool calls. The article reports that memory and intervention failures emerge over days or weeks despite locally plausible replies.

The December 8 article “Securing machine-to-machine access to Gemini Enterprise agents” uses a project API gate plus per-agent IAM policy to restrict autonomous callers, with keyless short-lived identity patterns. The layered checks make calls to unapproved agents fail even when the caller may reach the wider application.

These are new in-scope items since the December 6 checkpoint. The longitudinal-simulation result supports an additive evaluation principle about causally valid time-extended scenarios; the access-control result is a useful layered-containment pattern but restates existing Foundation harness and high-risk-boundary doctrine.

Source retrieval: https://developers.googleblog.com/en/evaluating-personal-ai-agents-with-longitudinal-simulation/

Source retrieval: https://developers.googleblog.com/en/securing-machine-to-machine-access-to-gemini-enterprise-agents/
