# Agent SDK

## Setup

No CLI needed. Install and configure:

```bash
# Python
pip install claude-agent-sdk

# TypeScript / Node
npm install @anthropic-ai/claude-agent-sdk
```

Environment variables:

```bash
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL=""
```

---

## Two Ways In, 1 Loop

| | `query()` | `ClaudeSDKClient` |
|---|---|---|
| **Type** | Standalone function | Python object |
| **Session** | Opens a fresh session each call (no previous memory) | Reuses 1 session across calls |
| **Mid-run interrupts** | Not supported | Supported |
| **Return / Loop** | Returns an async iterator | Runs the same agent loop underneath |
| **Use when** | One-off, stateless runs | A persistent session is needed |

---

## Run Config

```
{system_prompt, tools, model, max_turns}
```

---

## Reading the Message Stream

As the loop runs, the stream yields a sequence of typed messages:

```
SystemMessage (opens run, includes init)
  --> AssistantMessage (carries Claude text and tool calls)
  --> UserMessage (delivers tool results back into loop)
  --> StreamEvent
  --> ResultMessage
```

---

## First Call to a Real Agent

- Set default options to see the loop run.
- Add **tools** so the agent can act, not just answer.
- Add a **`max_turns`** bound.

---

## What a Turn Really Means

- **A Turn**: 1 round trip (Claude requests tools, the SDK runs them, results feed back).
- **Loop End**: The loop stops when Claude replies with no tool call, producing the final answer.

---

## Bounding the Loop

- **`max_turns`**: Caps the number of round trips.
- **`max_budget_usd`**: Caps total spend.
- **Default**: No cap.

---

## ResultMessage

`ResultMessage` consists of:
- **`subtype`**: `success` or an error subtype
- **`total_cost_usd`**
- **`num_turns`**
- **`session_id`**

### Success vs Error Results

| | Success | Error |
|---|---|---|
| **Subtype** | `success` | `error_max_turns`, `error_max_budget_usd` |
| **Carries** | Final text, total cost, token usage | Reason the loop was stopped |

### Reading a Stopped Run

Check these fields on a stopped run:
- **`stop_reason`**
- **`num_turns`**
- **`session_id`**