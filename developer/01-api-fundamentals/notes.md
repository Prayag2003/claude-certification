# Domain 1: API Fundamentals & Integration

> **Weight:** ~18% of exam | **Priority:** 🔴 High

---

## 1. Authentication & Setup

### API Key Management
- Obtain API key from the **Anthropic Console** (console.anthropic.com)
- Pass via header: `x-api-key: sk-ant-...`
- **Never hardcode keys** — use environment variables (`ANTHROPIC_API_KEY`)
- Keys are scoped to an organization/workspace

### SDK Installation

```bash
# Python
pip install anthropic

# TypeScript/Node
npm install @anthropic-ai/sdk
```

### Basic API Call (Python)

```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY env var

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello, Claude!"}
    ]
)
print(message.content[0].text)
```

---

## 2. Messages API — Core Concepts

### Request Structure

```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 1024,
  "system": "You are a helpful assistant.",
  "messages": [
    {"role": "user", "content": "What is the capital of France?"}
  ]
}
```

**Required fields:**
- `model` — which Claude model to use
- `max_tokens` — maximum tokens in the response
- `messages` — array of conversation turns

**Optional fields:**
- `system` — system prompt (string or array of content blocks)
- `temperature` — 0.0 to 1.0 (default: 1.0)
- `top_p`, `top_k` — sampling parameters
- `stop_sequences` — custom stop strings
- `stream` — boolean for streaming mode
- `tools` — tool definitions for function calling
- `tool_choice` — control tool usage behavior

### Response Structure

```json
{
  "id": "msg_...",
  "type": "message",
  "role": "assistant",
  "content": [
    {"type": "text", "text": "The capital of France is Paris."}
  ],
  "model": "claude-sonnet-4-20250514",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 25,
    "output_tokens": 15
  }
}
```

### Stop Reasons — ⚠️ Exam Critical

| `stop_reason` | Meaning |
|---|---|
| `end_turn` | Claude finished its response naturally |
| `max_tokens` | Response was cut off at the token limit |
| `stop_sequence` | A custom stop sequence was hit |
| `tool_use` | Claude wants to call a tool — **you must handle this** |

> **Exam tip:** If `stop_reason` is `tool_use`, the content array will contain a `tool_use` block. You must execute the tool and send back a `tool_result`.

---

## 3. Streaming

### Why Streaming?
- Better UX — users see text appear token-by-token
- Lower perceived latency for long responses
- Same total time, but first token arrives faster

### Python Streaming

```python
with client.messages.stream(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Tell me a story"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Server-Sent Events (SSE)
When using the raw HTTP API with `"stream": true`, responses come as SSE:
- `message_start` — initial message metadata
- `content_block_start` — beginning of a content block
- `content_block_delta` — incremental text chunks
- `content_block_stop` — end of a content block
- `message_delta` — final metadata (stop_reason, usage)
- `message_stop` — stream complete

---

## 4. Message Batches API

> **Exam favorite:** "When should you use the Batches API?"

### What It Is
- Send up to **100,000 requests** in a single batch
- Results processed asynchronously (up to 24 hours)
- **50% cheaper** than standard API calls
- Results retrievable via batch ID

### When to Use
- ✅ Large-scale data processing (50K documents overnight)
- ✅ Non-latency-sensitive workloads
- ✅ Bulk classification, summarization, extraction
- ❌ **NOT** for real-time user-facing applications
- ❌ **NOT** when you need immediate responses

```python
batch = client.batches.create(
    requests=[
        {
            "custom_id": "req-1",
            "params": {
                "model": "claude-sonnet-4-20250514",
                "max_tokens": 1024,
                "messages": [{"role": "user", "content": "Summarize this..."}]
            }
        }
        # ... up to 100,000 requests
    ]
)
```

---

## 5. Prompt Caching

### What It Does
- Caches repeated content (system prompts, large documents) across API calls
- Subsequent calls referencing cached content are **faster and cheaper**
- Cache has a TTL (time-to-live); refreshed on each use

### How to Use
Mark content blocks with `cache_control`:

```json
{
  "system": [
    {
      "type": "text",
      "text": "You are an expert assistant with access to the following 50-page document...",
      "cache_control": {"type": "ephemeral"}
    }
  ]
}
```

### When to Use
- ✅ Long system prompts repeated across many calls
- ✅ Large reference documents shared across conversations
- ✅ Multi-turn conversations with heavy context
- ❌ Unique, one-off requests

---

## 6. Vision (Multimodal)

Claude can process images alongside text:

```python
message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "base64",
                    "media_type": "image/png",
                    "data": "<base64_encoded_image>"
                }
            },
            {
                "type": "text",
                "text": "Describe this image."
            }
        ]
    }]
)
```

**Supported formats:** JPEG, PNG, GIF, WebP
**Image placement:** Images should come before the text that references them

---

## 7. Error Handling & Retry Logic

### Common HTTP Errors

| Status | Meaning | Action |
|---|---|---|
| 400 | Bad request (invalid params) | Fix request |
| 401 | Invalid API key | Check credentials |
| 403 | Forbidden (permissions) | Check access |
| 429 | Rate limited | Retry with backoff |
| 500 | Server error | Retry with backoff |
| 529 | API overloaded | Retry with backoff |

### Best Practice: Exponential Backoff

```python
import time

def call_with_retry(func, max_retries=5):
    for attempt in range(max_retries):
        try:
            return func()
        except anthropic.RateLimitError:
            wait = 2 ** attempt  # 1, 2, 4, 8, 16 seconds
            time.sleep(wait)
    raise Exception("Max retries exceeded")
```

> The Anthropic SDK has **built-in retry logic** with exponential backoff for 429 and 5xx errors.

---

## 📚 Official Resources

- [Messages API Reference](https://docs.anthropic.com/en/api/messages)
- [Getting Started Guide](https://docs.anthropic.com/en/api/getting-started)
- [Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Message Batches](https://docs.anthropic.com/en/docs/build-with-claude/message-batches)
- [Vision](https://docs.anthropic.com/en/docs/build-with-claude/vision)

---

## ✅ Key Takeaways for the Exam

1. Know the exact request/response structure of the Messages API
2. Understand all four `stop_reason` values and what to do for each
3. Know when to use Batches API (non-realtime, bulk, 50% cheaper) vs standard API
4. Understand prompt caching — when it helps and how to enable it
5. Know streaming SSE event types
6. Know error codes and retry strategy
