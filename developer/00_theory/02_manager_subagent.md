# Manager & Subagent

## 3 Core Roles

- **Manager**: The orchestrator that owns the goal. Decomposes the task, delegates scoped pieces (coordination), and synthesizes the final results.
- **Subagent**: A separate agent instance the manager spawns for **1 focused subtask**.
- **Delegation**: Handing off a scoped task to a subagent.

---

## Orchestrator-Workers vs Parallelization

| | Orchestrator-Workers | Parallelization |
|---|---|---|
| **Who splits the work** | Central agent delegates dynamically | Your own code pre-defines subtasks |
| **Split timing** | Decided at runtime by the manager | Fixed before any model call |

The manager app calls the **Agent Tool** (using tool descriptions) and picks the subagent that fits the subtask.

---

## Why Delegate?

1. **Context Isolation**: Each subagent only sees what it needs for its subtask.
2. **Parallelization**: Multiple independent subagents can run concurrently.
3. **Tool Restriction**: Each subagent only gets the tools required for its specific job.

---

## Matching Subtasks to Subagents

- **Define each subtask** by its scope (1 clear job per subagent).
- **Structured outputs**: Enforce clean, predictable return formats from subagents.
- **Collect and validate** every returned result at the manager before synthesizing.

---

## 3 Guardrails

1. **Least Privilege**: Give subagents only the minimum tools and permissions needed.
2. **Side-Effect Boundary**: Control where and when external state changes happen.
3. **Result Validation**: Verify subagent outputs before acting on or combining them.

---

## Anti-Patterns

- **Overloaded Scope**: Giving one subagent too many responsibilities.
- **No Guardrails**: Allowing unrestricted tool access or unverified side effects.
- **Poor Error Handling**: Failing to catch or recover when a subagent fails.
- **Thin Context**: Not giving the subagent enough context to do its job properly.
