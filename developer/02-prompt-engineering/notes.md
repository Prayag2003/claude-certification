# Domain 2: Prompt & Context Engineering

> **Weight:** ~18% of exam | **Priority:** 🔴 High

---

## 1. Fundamentals of Prompting Claude

### The Messages Structure

Claude uses a **multi-turn conversation** format:

```json
{
  "system": "You are an expert financial analyst.",
  "messages": [
    {"role": "user", "content": "Analyze this quarterly report..."},
    {"role": "assistant", "content": "Based on the data..."},
    {"role": "user", "content": "What about the revenue trends?"}
  ]
}
```

**Key rules:**
- Messages must **alternate** between `user` and `assistant`
- The conversation must **start with a `user` message**
- `system` prompt is separate from the messages array
- System prompt sets the overall behavior and persona

### System Prompt vs User Message

| Aspect | System Prompt | User Message |
|---|---|---|
| Purpose | Set persona, rules, constraints | Specific task or question |
| Persistence | Applied to entire conversation | Per-turn input |
| Priority | Higher instruction weight | Normal weight |
| Use for | "You are...", rules, format specs | "Please do...", questions |

---

## 2. Core Prompting Techniques

### Be Clear and Specific

❌ **Bad:** "Help me with this data"
✅ **Good:** "Analyze the following CSV data and return the top 5 products by revenue in a markdown table with columns: Product Name, Revenue, Growth %"

### Use XML Tags for Structure

XML tags are Claude's preferred way to organize prompt sections:

```xml
<instructions>
Analyze the customer feedback and categorize each item.
Return results as JSON.
</instructions>

<categories>
- positive
- negative  
- neutral
- feature_request
</categories>

<feedback>
{{USER_FEEDBACK_HERE}}
</feedback>

<output_format>
[{"text": "...", "category": "...", "confidence": 0.0-1.0}]
</output_format>
```

> **Exam tip:** XML tags help separate instructions from data, which also helps prevent prompt injection.

### Role Prompting

Assign Claude a specific role for domain expertise:

```
You are a senior backend engineer with 15 years of experience in distributed systems.
You review code for correctness, performance, and security vulnerabilities.
When you find issues, explain them clearly and provide fixed code.
```

---

## 3. Few-Shot Prompting

Provide examples to teach Claude the exact format and behavior you want:

```
Classify the sentiment of each review.

Review: "This product changed my life! Absolutely amazing."
Sentiment: positive

Review: "Terrible quality, broke after one day."
Sentiment: negative

Review: "It's okay, nothing special but gets the job done."
Sentiment: neutral

Review: "{{NEW_REVIEW}}"
Sentiment:
```

**When to use few-shot:**
- Complex or unusual output formats
- Domain-specific classification tasks
- When zero-shot results aren't consistent enough
- Edge cases that need explicit demonstrations

**When zero-shot is fine:**
- Simple, well-defined tasks
- When instructions are very clear
- General knowledge questions

---

## 4. Chain-of-Thought (CoT) Prompting

Ask Claude to reason step-by-step before giving a final answer:

```
Solve this problem step by step, showing your reasoning:

A store offers 20% off all items. If an item costs $85 and there's
an additional 10% member discount applied after the sale price,
what is the final price?

Think through each step before giving the final answer.
```

**Variants:**
- **Explicit CoT:** "Think step by step"
- **Structured CoT:** "First, identify X. Then, calculate Y. Finally, conclude Z."
- **Extended Thinking:** Use the `thinking` parameter (model feature) for complex reasoning

---

## 5. Prompt Chaining

Break complex tasks into sequential steps where each step's output feeds the next:

```
Step 1: Extract all dates from the document → dates list
Step 2: For each date, identify the associated event → date-event pairs
Step 3: Sort chronologically and format as timeline → final output
```

**Implementation:**

```python
# Step 1
step1 = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": f"Extract all dates from: {document}"}]
)

# Step 2 — uses Step 1 output
step2 = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": f"Match events to dates: {step1.content[0].text}"}]
)
```

**Benefits:**
- Each step is simpler and more reliable
- Easier to debug which step fails
- Can use different models for different steps (Haiku for simple, Sonnet for complex)

---

## 6. Structured Outputs

### Requesting JSON

```
Extract the following information from the text and return it as JSON:
- name (string)
- age (integer)
- skills (array of strings)

Text: "John is a 32-year-old developer who knows Python, JavaScript, and Rust."

Return ONLY valid JSON, no other text.
```

### Prefilling (Assistant Turn Prefill)

Start the assistant's response to force a specific format:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Extract info as JSON: ..."},
        {"role": "assistant", "content": "{"}  # Prefill forces JSON output
    ]
)
```

> **Exam tip:** Prefilling with `{` is a key technique for enforcing JSON output. The model continues from where you started.

### Validation Pattern

```python
import json

response = client.messages.create(...)
try:
    data = json.loads(response.content[0].text)
    # Validate against expected schema
    assert "name" in data
    assert isinstance(data["age"], int)
except (json.JSONDecodeError, AssertionError) as e:
    # Retry or handle the error
    pass
```

---

## 7. Context Window Management

### What Is the Context Window?
- Total token budget for input + output combined
- Different models have different limits (check docs for current values)
- **Input tokens** = system prompt + all messages + tools
- **Output tokens** = Claude's response (bounded by `max_tokens`)

### Optimization Strategies

1. **Summarize older turns** — Replace early conversation history with a summary
2. **Use prompt caching** — Cache repeated content (system prompt, reference docs)
3. **Be concise in instructions** — Remove redundant text
4. **Chunk large documents** — Process in sections if they exceed the window
5. **Use `max_tokens` wisely** — Don't set it higher than needed

### Token Counting

```python
# The response includes token usage
response = client.messages.create(...)
print(f"Input: {response.usage.input_tokens}")
print(f"Output: {response.usage.output_tokens}")

# Use the token counting API for estimation before sending
count = client.messages.count_tokens(
    model="claude-sonnet-4-20250514",
    messages=[...],
    system="..."
)
print(f"Estimated input tokens: {count.input_tokens}")
```

---

## 8. Advanced Techniques

### Prompt with Constraints

```
Rules:
1. Response must be under 100 words
2. Use only information from the provided context
3. If the answer isn't in the context, say "Information not available"
4. Do not make assumptions or use external knowledge
```

### Handling Ambiguity

```
If the user's request is ambiguous or unclear:
1. Identify what's unclear
2. List the possible interpretations
3. Ask a clarifying question
Do NOT guess or assume the user's intent.
```

### Output Guards

```
Before returning your final answer:
1. Verify it answers the user's actual question
2. Check that all numbers and facts are from the provided data
3. Ensure the format matches the requested output format
4. Remove any preamble like "Sure!" or "Here's..."
```

---

## 📚 Official Resources

- [Prompt Engineering Overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Be Clear & Direct](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-and-direct)
- [Use Examples](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-examples)
- [Chain of Thought](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)
- [Use XML Tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
- [Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)

---

## ✅ Key Takeaways for the Exam

1. **System prompt** has higher priority than user messages — use it for rules and persona
2. **XML tags** are the preferred way to structure prompts for Claude
3. **Prefilling** the assistant response with `{` forces JSON output
4. **Few-shot** > zero-shot when you need consistent, specific formats
5. **Prompt chaining** breaks complex tasks into reliable sequential steps
6. Know how to **count and manage tokens** — it's a cost and reliability concern
7. Always **validate structured outputs** programmatically
