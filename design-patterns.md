# Design Patterns for AI Workflows & Agents

The layer that most directly determines output quality. Structuring a task into the right pattern beats throwing one large prompt at it. Based on Anthropic's *Building Effective Agents* patterns, framed for reuse.

## First decision: workflow or agent?

- **Workflow** — LLMs and tools orchestrated through **predefined code paths**. You control the sequence. Predictable, testable, cheaper, easier to debug. Prefer this whenever the task decomposes into known steps.
- **Agent** — the LLM **directs its own process**, choosing tools and steps dynamically based on environment feedback in a loop. Use only when the path genuinely can't be predefined (open-ended tasks, unknown number of steps).

Rule of thumb: **start with a workflow. Escalate to an agent only when a workflow provably can't handle the variability**, measured against your eval set.

---

## Workflow patterns

### 1. Prompt chaining
Decompose a task into a fixed sequence of steps; each call processes the previous output. Optionally add programmatic **gates** between steps to check the output before continuing.

- **Use when:** the task cleanly splits into fixed subtasks (e.g. outline → draft → polish; extract → transform → validate).
- **Trade-off:** more latency for higher accuracy per step.
- **Quality lever:** each step has one narrow job, so each prompt is simpler and less error-prone.

### 2. Routing
Classify the input, then direct it to a specialized follow-up prompt or tool.

- **Use when:** inputs fall into distinct categories that are better handled separately (e.g. easy queries → small model; hard queries → large model; refund vs. technical vs. billing).
- **Quality lever:** separation of concerns; each specialized path can be tuned without regressing the others.

### 3. Parallelization
Run multiple LLM calls simultaneously, then aggregate. Two variants:
- **Sectioning** — split into independent subtasks run in parallel (e.g. one call per document section).
- **Voting** — run the *same* task several times to get diverse outputs, then combine (majority vote, or take best).

- **Use when:** subtasks are independent, or you want diversity/confidence via multiple attempts.
- **Quality lever:** voting raises reliability on hard judgments; sectioning lets each call focus on less context.

### 4. Orchestrator-workers
A central "orchestrator" LLM dynamically breaks the task into subtasks, delegates each to a worker LLM, then synthesizes the results.

- **Use when:** you can't predict the subtasks in advance (e.g. "change every file this feature touches" — the set of files depends on the input).
- **Difference from parallelization:** subtasks are determined at runtime by the orchestrator, not fixed by you.
- **Quality lever:** adapts decomposition to each specific input.

### 5. Evaluator-optimizer
One LLM generates a response; a second LLM **evaluates it against explicit criteria and returns feedback**; loop until the criteria are met.

- **Use when:** you have clear evaluation criteria *and* iterative refinement measurably helps (e.g. literary translation, complex search, code that must pass checks).
- **This is the single biggest output-quality lever** in the workflow toolkit. It mirrors how a human iterates with a critic.
- **Requirement:** the criteria must be articulable. If you can't say what "good" is, this pattern can't help.

---

## Autonomous agents

The LLM operates in a loop: plan → act (call tools) → observe environment feedback → repeat, until it judges the task done or a stop condition triggers.

- **Use when:** the task is open-ended, the number of steps is unpredictable, and you can trust the model with tool access.
- **Guardrails are mandatory:** set a max-iterations / budget cap, define clear stop conditions, sandbox tool side effects, and add human-in-the-loop checkpoints for consequential actions.
- **Cost:** highest latency and token spend, hardest to debug. Earn it.

---

## Composition

These patterns are Lego blocks, not mutually exclusive. A real system often chains them: e.g. **route** the input, then run a **prompt chain**, with an **evaluator-optimizer** loop on the final step. Compose the minimum set that clears your eval bar.

## Anti-patterns

- Reaching for a multi-agent system when a single prompt chain would do.
- Giving an agent autonomy with no iteration cap or stop condition.
- Adding an evaluator step with vague criteria ("make it good") — it adds cost without signal.
- Skipping the gates/checks between chained steps, so an early error silently propagates.
