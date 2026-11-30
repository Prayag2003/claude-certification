# Context Isolation

## Three Isolation Basics

- **Own Context Window**: Each subagent runs in its own fresh conversation with a context window fully separate from the manager's.
- **No Inherited History**: The subagent does not receive the manager's conversation, tool results, or system prompt.
- **Final Message Returns**: Only the subagent's final message goes back to the manager, not its intermediate steps.

---

## Why Isolate?

- Keeps the manager's context clean and focused.
- Bounds token growth as the number of subtasks rises.
- Lets each subagent focus on one problem.
- Without isolation, the same work would flood the manager. The subagent can process a huge document and just distill the results.

---

## What a Subagent Inherits vs Explicit Inputs

A subagent inherits its own **prompt**, **project**, **CLAUDE.md**, and **tools**.

Because it does not inherit manager history, you must pass explicit inputs:
- **Task instructions**
- **Relevant data**
- **Output shape**
- **Scoped tools**

---

## Advantages of Isolation

- **Least Privilege**: Subagents only get what they need.
- **Side-Effect Limits**: Restricts what actions a subagent can take.
- **Contained Blast Radius**: Failures or bad outputs stay isolated to that subagent.

> Value context isolation over raw parallel speed.
