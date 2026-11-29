# Domain 3: Model Selection & Optimization

> **Weight:** ~10% of exam | **Priority:** 🟡 Medium

---

## 1. Claude Model Family

### Current Models Overview

| Model | Tier | Best For | Relative Speed | Relative Cost |
|---|---|---|---|---|
| **Claude Opus** | Flagship | Complex reasoning, research, multi-step analysis | Slowest | Highest |
| **Claude Sonnet** | Balanced | Production workloads, coding, general tasks | Medium | Medium |
| **Claude Haiku** | Lightweight | Fast classification, routing, simple tasks | Fastest | Lowest |

> **Exam tip:** Know when to recommend each model. The exam presents scenarios and asks which model is the best fit.

### Decision Framework

```
Is the task complex (multi-step reasoning, research, creative writing)?
  → Yes → Opus
  → No → Is latency critical (real-time chat, autocomplete)?
           → Yes → Haiku
           → No → Sonnet (default production choice)
```

---

## 2. Model Selection Scenarios

### Use Opus When:
- Complex analysis requiring deep reasoning
- Research tasks requiring synthesis of many sources
- Creative writing where quality is paramount
- Multi-step planning and strategy
- Tasks where accuracy matters more than speed/cost

### Use Sonnet When:
- General production API workloads
- Code generation and review
- Document summarization
- Balanced quality/speed/cost requirements
- **Default choice when unsure**

### Use Haiku When:
- Real-time user-facing chat with low latency needs
- Simple classification or categorization
- Intent routing (determining which workflow to trigger)
- Content moderation / screening
- High-volume, low-complexity tasks
- **Cost-sensitive applications**

---

## 3. Extended Thinking

### What It Is
- A capability where Claude performs explicit reasoning in a `thinking` block before responding
- The thinking process is visible (or can be hidden) and helps with complex tasks
- Uses additional tokens for the thinking portion

### When to Use
- ✅ Complex math or logic problems
- ✅ Multi-step reasoning tasks
- ✅ Code debugging that requires careful analysis
- ✅ Tasks where you want to see Claude's reasoning process
- ❌ Simple factual questions
- ❌ Latency-sensitive applications (thinking adds time)

### How to Enable

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000  # max tokens for thinking
    },
    messages=[{"role": "user", "content": "Solve this complex problem..."}]
)

# Response includes thinking blocks
for block in response.content:
    if block.type == "thinking":
        print(f"Thinking: {block.thinking}")
    elif block.type == "text":
        print(f"Answer: {block.text}")
```

---

## 4. Cost Optimization Strategies

### Token-Level Optimization
- **Be concise in prompts** — remove unnecessary words
- **Use `max_tokens` appropriately** — don't set 4096 when you need 200
- **Summarize conversation history** — replace old turns with summaries

### Feature-Level Optimization
| Strategy | Savings | Tradeoff |
|---|---|---|
| **Prompt Caching** | Reduced cost on repeated context | Slight complexity |
| **Message Batches API** | 50% cheaper | Not real-time (up to 24h) |
| **Smaller model (Haiku)** | Significantly cheaper | Less capable |
| **Tiered model routing** | Use Haiku for simple, Sonnet for complex | Routing logic needed |

### Tiered Routing Pattern

```python
def route_to_model(user_input):
    """Use Haiku to classify, then route to the right model."""
    # Step 1: Classify complexity with Haiku (cheap & fast)
    classification = client.messages.create(
        model="claude-haiku-3-20250418",
        max_tokens=50,
        messages=[{
            "role": "user",
            "content": f"Classify this as 'simple' or 'complex': {user_input}"
        }]
    )
    
    complexity = classification.content[0].text.strip().lower()
    
    # Step 2: Route to appropriate model
    if complexity == "simple":
        model = "claude-haiku-3-20250418"    # Fast & cheap
    else:
        model = "claude-sonnet-4-20250514"  # More capable
    
    return client.messages.create(
        model=model,
        max_tokens=1024,
        messages=[{"role": "user", "content": user_input}]
    )
```

---

## 5. Latency Optimization

### Strategies to Reduce Latency
1. **Use streaming** — First token arrives faster
2. **Use a smaller model** — Haiku is fastest
3. **Reduce output length** — Shorter `max_tokens`
4. **Use prompt caching** — Cached prompts process faster
5. **Parallelize independent calls** — Use async/concurrent requests
6. **Avoid unnecessary conversation history** — Trim old turns

### Measuring Performance

```python
import time

start = time.time()
response = client.messages.create(
    model="claude-haiku-3-20250418",
    max_tokens=256,
    messages=[{"role": "user", "content": "Quick question..."}]
)
latency = time.time() - start

print(f"Latency: {latency:.2f}s")
print(f"Tokens/sec: {response.usage.output_tokens / latency:.0f}")
```

---

## 📚 Official Resources

- [Models Overview](https://docs.anthropic.com/en/docs/about-claude/models)
- [Extended Thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [Pricing](https://www.anthropic.com/pricing)

---

## ✅ Key Takeaways for the Exam

1. **Sonnet = default production choice**, Haiku = fast/cheap, Opus = maximum capability
2. Know the **scenario → model mapping** — exam gives you a business case, you pick the model
3. **Extended thinking** adds reasoning quality but costs more tokens and time
4. **Tiered routing** (Haiku classifies → routes to Sonnet/Opus) is a key optimization pattern
5. **Batches API** is 50% cheaper but only for non-realtime workloads
6. Always consider the **latency vs cost vs quality** triangle
