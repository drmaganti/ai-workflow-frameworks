# AI Workflow & Agent Framework Reference

A reference library for building robust AI workflows and agentic systems. Point your build prompts at the relevant file(s) so the model has structured guidance on patterns, techniques, tooling, and evaluation before it writes a line of orchestration code.

> **Building something right now? Start with [`INDEX.md`](./INDEX.md)** — the slim, load-on-demand router (~150 words). It tells you (or the agent) which detail file to open and when, keeping standing context tiny. This README is the fuller, human-oriented walkthrough.

## The four layers

Building a robust AI system means making a deliberate choice at each of four layers. Most fragile systems fail because a layer was skipped, usually evaluation.

| Layer | File | Question it answers |
|-------|------|---------------------|
| Design patterns | [`design-patterns.md`](./design-patterns.md) | How should the work be structured and decomposed? |
| Reasoning techniques | [`reasoning-techniques.md`](./reasoning-techniques.md) | How does each model call produce a good output? |
| Orchestration frameworks | [`orchestration-frameworks.md`](./orchestration-frameworks.md) | What software do I build it in? |
| Evaluation | [`evaluation.md`](./evaluation.md) | How do I know it's actually working, and keep it working? |

## How to use this in a build

At the start of a build session, reference the layers relevant to your task. Example prompt openers:

> "I'm building an agentic system that [does X]. Before proposing an architecture, read `design-patterns.md` and `evaluation.md`. Recommend a pattern, justify it against the alternatives, and define the eval set first."

> "Refactor this workflow. Use `reasoning-techniques.md` to decide where CoT vs. ReAct vs. plain calls belong, and `design-patterns.md` to decide whether this should be a workflow or an agent."

## Design principle running through all four files

**Prefer the simplest thing that works.** Add complexity (more agents, more autonomy, more tool calls) only when a simpler workflow demonstrably falls short on your eval set. Every added step is latency, cost, and a new failure mode. Autonomy is a cost you pay for flexibility, not a default.

## Decision order for a new build

1. **Define the outcome and eval set first** (`evaluation.md`). You cannot improve outputs you don't measure.
2. **Pick the workflow vs. agent posture** (`design-patterns.md`). Fixed path beats open-ended whenever the task is predictable.
3. **Choose per-step reasoning** (`reasoning-techniques.md`). Ground with RAG, add CoT/ReAct only where it earns its cost.
4. **Select tooling last** (`orchestration-frameworks.md`). The framework serves the design, not the reverse.
