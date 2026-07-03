# Framework Index (load-on-demand)

Routing only. Read the linked file **when the trigger applies**, not before. Default context = this file alone.

| Read this file | When the task involves |
|----------------|------------------------|
| `design-patterns.md` | Deciding workflow vs. agent, or how to structure/decompose the system |
| `reasoning-techniques.md` | Improving a single step's output (CoT, ReAct, RAG, self-consistency, DSPy) |
| `orchestration-frameworks.md` | Choosing which library/SDK to build in |
| `evaluation.md` | Defining success, metrics, evals, or observability |

## Build order
1. `evaluation.md` — define outcome + eval set first
2. `design-patterns.md` — workflow beats agent unless variability demands otherwise
3. `reasoning-techniques.md` — ground with RAG; add reasoning only where it earns its cost
4. `orchestration-frameworks.md` — pick tooling last, to serve the design

## Standing principle
Prefer the simplest thing that clears the eval bar. Add agents / autonomy / tool calls only when a simpler workflow provably falls short. Every step is latency, cost, and a failure mode.
