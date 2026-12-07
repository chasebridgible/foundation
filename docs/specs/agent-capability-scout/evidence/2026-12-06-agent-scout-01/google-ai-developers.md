# Google AI Developers evidence — 2026-12-06

- Source ID: `google-ai-developers`
- Registry URL: https://developers.googleblog.com/en/search/?technology_categories=AI
- Retrieved: 2026-12-07T04:58:11Z
- Scope: Google AI developer, agent, model, tool, eval, and platform changes relevant to improving agent systems.

## Observed current items

The December 3 article “Catch token misuse with Agent Anomaly Detection” separates heavy legitimate sessions from wasteful behavior by inspecting session trajectories rather than applying a flat token cap. It runs a cheap statistical screen on all traces, sends suspicious sessions to a deeper LLM review, records a severity, probability, explanation, and recommended remedy, and uses simulated everyday, power-user, and abusive traffic to test the detector. The report warns that a cap can flag legitimate high-volume work and notes that a test set without hard legitimate cases makes a simple threshold look stronger than it is.

The December 5 checkpoint already recorded this item and its staged detector design. This run preserves a fresh evidence snapshot but creates no duplicate finding or principle candidate.

Source retrieval: https://developers.googleblog.com/en/catch-token-misuse-with-agent-anomaly-detection/
