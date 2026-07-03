# Reasoning & Prompting Techniques

Output quality at the level of a single model call. Design patterns decide *how work is structured*; these decide *how each call produces a good answer*. Apply them selectively — each adds tokens/latency, so use where it earns its cost.

---

## Chain-of-Thought (CoT)
Prompt the model to work through intermediate reasoning steps before the final answer.

- **Use when:** multi-step reasoning, math, logic, or anything where a snap answer is unreliable.
- **How:** "Think step by step," or provide worked examples that show the reasoning.
- **Note:** on strong reasoning models this is often implicit; don't force verbose CoT where it just burns tokens.
- **Cost:** more output tokens; slightly higher latency.

## ReAct (Reason + Act)
Interleave reasoning with tool use in a **Thought → Action → Observation** loop. The model reasons about what to do, takes an action (tool call), observes the result, and repeats. This is the loop underneath most agents.

- **Use when:** the task needs external tools/data and the sequence of calls depends on intermediate results.
- **Quality lever:** grounding each step in real observations reduces hallucination versus reasoning in a vacuum.
- **Guardrail:** cap the loop iterations.

## Reflexion / self-critique
The model reflects on a previous attempt (what failed and why), stores that reflection, and retries with it in context.

- **Use when:** first attempts are often wrong but the model can diagnose its own mistakes given feedback.
- **Relationship:** the per-call analog of the evaluator-optimizer pattern.
- **Cost:** extra passes; only worth it when reflection measurably improves the next attempt.

## Self-consistency
Sample the same prompt multiple times (with temperature), then take the majority / most consistent answer.

- **Use when:** there's a discrete correct answer and single samples are noisy (classification, math, extraction).
- **Quality lever:** trades compute for reliability; averages out unlucky single samples.
- **Cost:** N× the calls. Reserve for high-stakes judgments.

## Tree of Thoughts (ToT)
Explore multiple reasoning branches, evaluate them, and expand the promising ones (search over reasoning paths).

- **Use when:** problems with branching solution spaces where a single linear chain gets stuck (planning, puzzles).
- **Cost:** expensive. Rarely needed in production; know it exists for hard search problems.

## Retrieval-Augmented Generation (RAG)
Retrieve relevant documents/data, then generate the answer grounded in them rather than in the model's parametric memory.

- **Use when:** answers must reflect your data, current facts, or anything outside the model's training.
- **Quality lever:** the highest-impact technique for factual accuracy and reducing hallucination.
- **Quality depends on retrieval, not just generation:** chunking, embedding quality, reranking, and context assembly usually matter more than the prompt. If RAG output is bad, debug retrieval first.

## DSPy (programmatic prompting)
Treat prompts as programs. You declare **signatures** (input → output contracts) and use **optimizers** that tune the prompts/examples automatically against a metric, instead of hand-tuning wording.

- **Use when:** you have an eval metric and want prompt quality driven by data rather than intuition.
- **Fit:** pairs naturally with `evaluation.md` — it optimizes toward a metric you define there.
- **Payoff:** removes brittle manual prompt-fiddling; the optimizer finds what works.

---

## Selection guide

| Situation | Reach for |
|-----------|-----------|
| Multi-step logic/math | CoT (or a reasoning model) |
| Needs live tools/data mid-task | ReAct |
| Must reflect your data / current facts | RAG (fix retrieval first) |
| Noisy discrete answers, high stakes | Self-consistency |
| Model can diagnose its own errors | Reflexion |
| Branching search problem | Tree of Thoughts |
| Want data-driven prompt optimization | DSPy |

**Default:** ground with RAG where facts matter, add CoT only where reasoning is genuinely multi-step, and don't stack techniques speculatively. Add one, measure on your eval set, keep it only if it moves the metric.
