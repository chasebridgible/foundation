# Agent Capability Scout — 2026-12-24

Run: `2026-12-24-agent-scout-01`. Four enabled indexes were checked against the December 16 completed checkpoint. This is a bounded pass; index coverage is not a comprehensive review of all articles.

## High interest

- **8/10 — state-changing agent evaluation and skill ablation.** [Google's December 16 example](https://developers.googleblog.com/en/evaluating-sandbox-agents-with-harbor-on-gemini-platform/) combines reproducible isolated environments, deterministic final-state checks, trajectory metrics, versioned tasks and controlled skill-on/off comparisons. Its small source-reported example is illustrative, not evidence of universal efficacy. See `docs/specs/agent-capability-scout/evidence/2026-12-24-agent-scout-01/google-ai-developers.md`.

## Principle gate

The candidate was rejected as non-additive: AI Evals Principles already call for environment-level outcomes, relevant traces, constrained environments and controlled comparisons. No principles patch.

## Source coverage and closeout

OpenAI and Anthropic indexes and one Anthropic release were inspected; neither yielded another sufficiently investigated durable finding in this bounded pass. Addy Osmani's index was unchanged. Git fetch failed because github.com DNS resolution was unavailable in the shell; publication and GitHub App notification are blocked pending network access. Resume from this branch, verify fresh main, publish via PR and checks, then notify the owner.
