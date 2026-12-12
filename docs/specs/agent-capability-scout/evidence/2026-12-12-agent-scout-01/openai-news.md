# OpenAI News evidence — 2026-12-12 scout run

- Source ID: `openai-news`
- Registry URL: https://openai.com/news/
- Retrieved: 2026-12-12T11:01:26Z
- Scope: OpenAI agent, model, tool, eval, API, Codex, and platform changes relevant to improving agent systems.

## Observed change

“GPT-6.3 Astra” (December 11) introduces persistent mode in Codex and the Responses API. The source says the model can work independently for hours or more than a day on one request, question its assumptions, and use learning from an attempt to improve the next. This follows the December 10 checkpoint, whose newest OpenAI item was a domain-specific molecular-structure report.

## Finding support

Persistent execution is a meaningful capability change for long-horizon agent work, but it is not itself a safe operating model. The source reinforces that long-lived model effort needs an external harness that provides bounded units, durable state, independent evaluation, and human authority boundaries. Those controls already exist in Foundation doctrine, so the source supports a finding and a rejected non-additive principle candidate rather than a principles-doc patch.
