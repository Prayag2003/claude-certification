# Cost, Latency & Tradeoffs

## Three Tradeoffs

- **Latency**: A loop makes several calls in sequence, adding response time at each step.
- **Token Cost**: Every turn re-sends the growing context, so the bill climbs with each step.
- **Task Performance**: Better performance is traded off against higher latency and cost.

---

## Core Tradeoff

| | Deterministic (Workflow) | Model-Driven (Agent) |
|---|---|---|
| **Behavior** | Predictable, consistent | Flexible, adaptive |
| **Speed & Cost** | Faster and cheaper | Slower and costs more |
| **Reliability** | Easy to test, easy to trust | Can make mistakes a script never would |
| **Output** | Structured, expected | Can produce more human-like output |

---

## Why Loops Cost More

Context grows at each turn. Where agents add cost:
- **More turns**: multiple sequential LLM calls
- **Bigger context**: full history re-sent every turn
- **Compounding errors**: the more steps a model takes without a checkpoint, the more room a single wrong turn has to snowball
- **Slower responses**: sequential round-trips add up

---

## When to Prefer Workflows

Workflows give you:
- **Predictability**
- **Auditability**
- **Consistency**

> Use a workflow whenever time, cost, or reliability matters: it is deterministic, cheap, and fast to test.
