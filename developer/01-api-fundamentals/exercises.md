# 🛠️ API Fundamentals — Hands-On Exercises

> Build real things. Exam questions test practical understanding, not just theory.

---

## Exercise 1: Hello Claude

**Goal:** Make your first API call.

```python
# 1. Install the SDK
# pip install anthropic

# 2. Set your API key
# export ANTHROPIC_API_KEY="sk-ant-..."

# 3. Write the code:
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=256,
    messages=[
        {"role": "user", "content": "What are the three laws of robotics?"}
    ]
)

print(message.content[0].text)
print(f"Stop reason: {message.stop_reason}")
print(f"Input tokens: {message.usage.input_tokens}")
print(f"Output tokens: {message.usage.output_tokens}")
```

**Checkpoint:** You should see a natural language response, `stop_reason: end_turn`, and token counts.

---

## Exercise 2: Streaming Chat

**Goal:** Build a streaming response handler.

```python
import anthropic

client = anthropic.Anthropic()

print("Claude: ", end="")
with client.messages.stream(
    model="claude-haiku-3-20250418",
    max_tokens=512,
    messages=[
        {"role": "user", "content": "Explain quantum computing in simple terms."}
    ]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

print()  # newline at end
```

**Checkpoint:** Text should appear incrementally, not all at once.

---

## Exercise 3: Multi-Turn Conversation

**Goal:** Maintain conversation context across turns.

```python
import anthropic

client = anthropic.Anthropic()
conversation = []

def chat(user_message):
    conversation.append({"role": "user", "content": user_message})
    
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        system="You are a helpful Python tutor.",
        messages=conversation
    )
    
    assistant_message = response.content[0].text
    conversation.append({"role": "assistant", "content": assistant_message})
    return assistant_message

# Test multi-turn
print(chat("What is a list comprehension?"))
print("---")
print(chat("Can you show me a more complex example?"))
print("---")
print(chat("How does it compare to a regular for loop in performance?"))
```

**Checkpoint:** Claude should remember the previous context in each response.

---

## Exercise 4: System Prompt & Temperature

**Goal:** Experiment with system prompts and temperature.

```python
import anthropic

client = anthropic.Anthropic()

# Try different temperatures with the same prompt
for temp in [0.0, 0.5, 1.0]:
    response = client.messages.create(
        model="claude-haiku-3-20250418",
        max_tokens=256,
        temperature=temp,
        system="You are a creative poet. Write in a whimsical style.",
        messages=[{"role": "user", "content": "Write a haiku about programming."}]
    )
    print(f"\n--- Temperature {temp} ---")
    print(response.content[0].text)
```

**Checkpoint:** Lower temperature = more deterministic; higher = more creative/varied.

---

## Exercise 5: Error Handling

**Goal:** Handle common API errors gracefully.

```python
import anthropic

client = anthropic.Anthropic()

# Test 1: max_tokens too low
try:
    response = client.messages.create(
        model="claude-haiku-3-20250418",
        max_tokens=5,  # Very low limit
        messages=[{"role": "user", "content": "Write a long essay about AI."}]
    )
    print(f"Stop reason: {response.stop_reason}")  # Should be "max_tokens"
    print(f"Content: {response.content[0].text}")
except Exception as e:
    print(f"Error: {e}")

# Test 2: Invalid model
try:
    response = client.messages.create(
        model="claude-nonexistent-model",
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello"}]
    )
except anthropic.NotFoundError as e:
    print(f"Model not found: {e}")
except anthropic.BadRequestError as e:
    print(f"Bad request: {e}")
```

---

## Exercise 6: Vision — Image Analysis

**Goal:** Send an image to Claude for analysis.

```python
import anthropic
import base64
import httpx

client = anthropic.Anthropic()

# Download a sample image
image_data = base64.standard_b64encode(
    httpx.get("https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Cat03.jpg/1200px-Cat03.jpg").content
).decode("utf-8")

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=512,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "base64",
                    "media_type": "image/jpeg",
                    "data": image_data
                }
            },
            {
                "type": "text",
                "text": "Describe this image in detail. What do you see?"
            }
        ]
    }]
)

print(response.content[0].text)
```

---

## 🎯 Self-Check Questions

After completing the exercises, you should be able to answer:

1. What's the difference between `stop_reason: end_turn` and `stop_reason: max_tokens`?
2. How do you maintain conversation history across multiple API calls?
3. What happens if you don't pass `max_tokens`?
4. What's the difference between the `system` parameter and a user message that says "You are..."?
5. Which error code means you're being rate limited?
