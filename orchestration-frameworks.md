# Orchestration Frameworks

The software layer you build in. Pick this **last** — after the design pattern and evaluation approach are decided. The framework should serve your architecture, not dictate it. Landscape current as of mid-2026; verify versions before committing.

## Selection principle

Choose by **cost per successful task, rerun reliability, and observability** — not GitHub stars or feature lists. The framework determines what you can build quickly; the evaluation/observability layer you pair with it determines whether it keeps working in production.

Orchestration models differ along three axes:
- **Coordination:** graph-based vs. role-based vs. handoff vs. conversational
- **State:** checkpointed/durable vs. ephemeral
- **Communication:** explicit handoffs vs. shared memory vs. message passing

---

## The main options

### LangGraph
Graph-based: nodes (agents, tools, checkpoints) connected by conditional edges you define explicitly. Manages state persistence and merges concurrent updates.
- **Best for:** complex, stateful production workflows needing precise control over order, branching, and error recovery.
- **Strengths:** durable execution, checkpoints/rollback, human-in-the-loop hooks, audit trails.
- **Fit:** the common default for **regulated environments** where auditability and deterministic control matter. Reached v1.0 in late 2025 and serves as the runtime under LangChain agents. Python + JS.

### Claude Agent SDK
Anthropic-native production agent toolkit; powers Claude Code.
- **Best for:** Anthropic-native agents where you want first-class Claude tool use and long-running agent support.

### CrewAI
Role-based "crews": each agent has a persona, tools, and a task; processes coordinate them.
- **Best for:** the fastest path from idea to a working multi-agent prototype, with an intuitive mental model.
- **Watch-out:** teams often outgrow the simpler role-based orchestration as needs get more complex.

### AutoGen / AG2
Conversational multi-agent orchestration built around GroupChat. AG2 is the rearchitected line with an event-driven, async-first core and pluggable orchestration strategies.
- **Best for:** conversational multi-agent problems where agents negotiate/collaborate via dialogue.

### Microsoft Agent Framework
The unified successor after Microsoft merged AutoGen and Semantic Kernel into one GA framework.
- **Best for:** .NET / Azure-native enterprises wanting a single supported stack.

### OpenAI Agents SDK
Handoff-based: agents explicitly transfer control to one another, carrying context through the transition. Replaced the experimental Swarm.
- **Best for:** clean, predictable OpenAI-based handoff workflows.
- **Watch-out:** model-locked to OpenAI (no bring-your-own-model), no built-in checkpointing for long-running workflows, coarse error handling.

### Google ADK
Google's Agent Development Kit; supports the A2A (agent-to-agent) protocol so agents built in different frameworks can invoke each other.
- **Best for:** Gemini-optimized systems and cross-framework interoperability.

### LlamaIndex (agents / workflows)
- **Best for:** RAG-grounded retrieval agents where the system is retrieval-heavy.

### Pydantic AI
- **Best for:** type-safe Python with FastAPI-style ergonomics; strong when you want typed, validated agent I/O.

---

## Quick chooser

| Priority | Pick |
|----------|------|
| Complex stateful workflow, auditability, human-in-the-loop | LangGraph |
| Anthropic-native production agents | Claude Agent SDK |
| Fastest multi-agent prototype | CrewAI |
| Conversational multi-agent collaboration | AutoGen / AG2 |
| .NET / Azure enterprise stack | Microsoft Agent Framework |
| OpenAI-only, handoff style | OpenAI Agents SDK |
| Gemini / cross-framework interop | Google ADK |
| Retrieval-heavy (RAG) system | LlamaIndex |
| Type-safe Python I/O | Pydantic AI |

## Cross-cutting caution

Frameworks provide the orchestration loop (e.g. ReAct) but do **not** natively give you governance: out-of-process security, pre-dispatch approval gates, cross-agent audit. In regulated or high-stakes builds, plan a control/observability plane separately rather than assuming the framework covers it. Token efficiency (avoiding one unnecessary reasoning turn) usually dominates cost more than framework overhead does.
