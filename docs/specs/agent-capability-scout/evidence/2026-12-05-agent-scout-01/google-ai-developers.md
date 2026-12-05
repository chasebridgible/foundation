# Google AI Developers evidence — 2026-12-05

- Index source: https://developers.googleblog.com/en/search/?technology_categories=AI
- Retrieved: 2026-12-05T06:10:00Z
- Result: fetched; new in-scope item since the 2026-11-28 checkpoint.

The December 3 *Catch token misuse with Agent Anomaly Detection* post describes a two-stage, asynchronous monitor for runaway agent-token consumption. A cheap statistical pass checks every ADK trace, and an LLM reads only suspicious sessions to distinguish abusive looping or recursive rework from legitimate heavy work. The reported finding preserves severity, probability, explanation, and recommended fixes; the post recommends behavior-aware guardrails instead of flat token caps and validates the detector against both abuse and honest power-user sessions.

Source URL: https://developers.googleblog.com/en/catch-token-misuse-with-agent-anomaly-detection/

The same date's Antigravity Eclipse extension also describes workspace-trust controls, reviewable diffs, protected dirty buffers, and restart-persistent reviews. Those are useful product details but duplicate existing Foundation authority, human-review, and durable-handoff doctrine, so no separate finding is recorded.

The anomaly-detection item is a 6/10 finding: it offers a useful operations pattern for treating agent cost and stopping behavior as trace-level correctness, while keeping the expensive semantic judge targeted; it does not add a new Foundation principle because the existing eval doctrine already requires trace inspection, resource stability, complementary signals, and production-like behavior.
