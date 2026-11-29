# Workflow vs Agent

Both workflows and agents use tools. The core difference is **who owns the next decision**.

| | Workflow | Agent |
|---|---|---|
| **Flow** | Deterministic | Adaptive |
| **Control** | You define the path | Model decides the next step |
| **Pattern** | `start → validate → process → complete` | `input → model decides → {search, tool call, or respond}` |

---

## Foundation: Augmented LLM

The base of both workflows and agents is an **Augmented LLM**:

- **Retrieval** — pulling in relevant content
- **Tools** — taking actions in the world
- **Memory** — carrying state across a task

---

## How to Decide

**Start with the simplest thing first.**

### Is a workflow enough?
Ask yourself:
- Can you write the steps in a fixed order?
- Does the same input always take the same path?
- Is the flow predictable?

If yes, use a workflow.

### 3 signs to go for an agent
- Open-ended problem space
- Unknown number of steps upfront
- Model needs to choose its own steps

---

## Workflow Shapes

1. **Prompt Chaining** — Break tasks into a fixed sequence where each call works on the previous output.
2. **Routing** — Classify an incoming request and send it to the handler built for that case.
3. **Parallelization** — Run independent pieces at once, or run at the same time and compare.

---

## TLDR

Write the task → If the path is stable, build the workflow and stop → If steps won't enumerate, an agent earns its keep → **Hybrid design**: wrap an agent inside 1 workflow stage when only part of the flow needs flexibility.
