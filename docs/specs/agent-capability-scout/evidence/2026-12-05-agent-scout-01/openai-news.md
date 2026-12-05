# OpenAI News evidence — 2026-12-05

- Index source: https://openai.com/news/
- Retrieved: 2026-12-05T06:10:00Z
- Result: fetched; new in-scope item since the 2026-11-28 checkpoint.

The December 3 *How we measure alignment* post describes three complementary evidence sources: static evaluations for known risks and regression tracking, observations from training and deployment for real tasks and longer interactions, and adversarial auditing for rare or consequential failures. It states that no one approach is sufficient, notes that eval-awareness and deployment-simulation fidelity can erode the transfer from offline scores, and feeds validated audit discoveries back into static evaluation suites.

Source URL: https://openai.com/index/how-we-measure-alignment/

This is a 7/10 finding: it reinforces a broad operational pattern for agent evaluation—compose controlled tests, production observation, and adversarial search, then use each to improve the other—but it does not warrant a new principle because AI Evals Principles already defines complementary signals and realistic environment evaluation.
