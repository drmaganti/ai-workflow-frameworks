# Evaluation

The layer that closes the loop on "better outcomes." Skipping it is the most common reason AI systems feel good in a demo and fail in production. **You cannot improve outputs you don't measure.** Build this layer first, not last.

## The core discipline: eval-driven development

Before writing the workflow, define what "good" looks like as a testable artifact:

1. **Assemble a golden dataset** — representative inputs paired with known-good outputs (or acceptance criteria). Start small (20–50 cases) and grow it from real failures.
2. **Define metrics** — how each output is scored (see below).
3. **Establish a baseline** — run the simplest possible approach and record its score.
4. **Iterate against the metric** — every change (new pattern, new technique, prompt tweak) is kept only if it moves the score without regressing others.

This turns "it feels better" into a measurable delta, and lets you justify added complexity.

## Offline vs. online evaluation

- **Offline** — run against your golden dataset before shipping. Fast, cheap, catches regressions in CI.
- **Online** — measure real production traffic (user feedback, task success, downstream conversion). Catches what the golden set misses. Both are needed; offline gates deploys, online catches drift.

## Scoring methods

| Method | Use when | Note |
|--------|----------|------|
| Exact / programmatic match | Discrete correct answer (classification, extraction, code passes tests) | Cheap, deterministic. Prefer where possible. |
| Reference-based (similarity) | Free-text with a known good answer | Embedding/overlap metrics; imperfect but scalable. |
| **LLM-as-judge** | Open-ended quality (helpfulness, tone, faithfulness) | A model scores outputs against a rubric. Scales human judgment. |
| Human review | High-stakes, or to calibrate the judge | The ground truth; sample, don't review everything. |

### LLM-as-judge, done well
- Give the judge an **explicit rubric** with criteria and a scoring scale, not "rate this 1–10."
- Prefer **pairwise comparison** (A vs. B) over absolute scoring when possible — models are more reliable at relative judgments.
- **Calibrate the judge against human labels** on a sample before trusting it at scale.
- Watch for known biases: position bias, verbosity bias, self-preference.

## Metrics that matter for workflows/agents

- **Task success rate** — did it accomplish the goal? The headline number.
- **Faithfulness / groundedness** (RAG) — is the answer supported by retrieved sources, with no fabrication?
- **Context relevance** (RAG) — did retrieval surface the right material? (Debug retrieval separately from generation.)
- **Step / tool-call accuracy** (agents) — right tool, right arguments, right order.
- **Cost per successful task** — tokens and calls per *success*, not per attempt. The number that governs viability.
- **Latency** — end-to-end and per step.
- **Rerun reliability** — same input, consistent quality across runs.

## Observability

Instrument every run with tracing so you can see the full chain: each prompt, tool call, token count, and latency per step. When an agent picks the wrong tool, loops, or triples its token spend, tracing is how you diagnose it. Tools like LangSmith (and framework-native tracers) provide this. **The observability layer you pair with your framework determines whether what you ship keeps working.**

## Loop it back

Evaluation isn't a phase, it's the control system:
- Feed production failures back into the golden dataset.
- Re-run offline evals in CI on every change.
- Monitor online metrics for drift (model updates, data shifts, changing inputs).
- Use the metric as the optimization target — this is what makes techniques like DSPy and the evaluator-optimizer pattern actually work.

## Minimum viable eval for any new build

1. 20+ representative test cases with expected outcomes.
2. One primary metric (usually task success) + a cost metric.
3. A baseline score from the simplest approach.
4. Tracing switched on from day one.

If you have these four, you can build robustly and prove each addition earns its place.
