# Chatting

`client.chat()` sends a conversation to a model and returns the full reply.

## A single prompt

```python
reply = client.chat("What is the capital of Japan?", model="gpt-4o-mini")
print(reply)   # Tokyo.
```

## A conversation

Pass a list of messages. Each one has a `role` (`"system"`, `"user"` or `"assistant"`) and its `content` text:

```python
reply = client.chat(
    [
        {"role": "system", "content": "You are a concise assistant."},
        {"role": "user", "content": "Hi!"},
        {"role": "assistant", "content": "Hello! How can I help?"},
        {"role": "user", "content": "What is the capital of Japan?"},
    ],
    model="claude-sonnet-4-5",
)
```

Instructions can go in a `"system"` message or in the `system=` parameter. If you use both, the `system=` text comes first. veylox sends system instructions however each provider expects them.

## Parameters

| Parameter | Required | Meaning |
|---|---|---|
| `messages` | yes | A prompt string, or a list of `{"role", "content"}` dicts |
| `model` | yes | The model to use. See [Models](models.md) |
| `system` | | Instructions for the model |
| `max_tokens` | | Maximum reply length in tokens |
| `temperature` | | Randomness: 0 is focused, higher is more creative |
| `top_p` | | Nucleus sampling, from 0 to 1 |
| `stop` | | A string, or list of strings, that ends the reply when generated |
| `**extra` | | Any provider-specific option, passed through unchanged |

veylox checks these before sending anything. A missing `model` or a negative `temperature`, for example, raises `veylox.InvalidRequestError` straight away.

!!! note "Anthropic and `max_tokens`"
    Anthropic requires `max_tokens` on every request. If you leave it out, veylox sends 4096.

### Provider-specific options

Anything veylox doesn't know about goes straight into the request body:

```python
client.chat("Pick a number", model="gpt-4o-mini", seed=42)          # OpenAI
client.chat("Hi", model="gemini-2.5-flash", safetySettings=[...])   # Gemini
```

A few names are reserved because veylox sets them itself: `stream` (use [`stream()`](streaming.md) instead), and for Gemini, `contents` and `systemInstruction`. Passing one raises `InvalidRequestError`.

A Gemini `generationConfig` extra is merged with the settings veylox builds from `max_tokens`, `temperature` and so on. If both set the same field, the veylox parameter wins:

```python
client.chat("Hi", model="gemini-2.5-flash", max_tokens=200,
            generationConfig={"thinkingConfig": {"thinkingBudget": 0}})
```

## The reply

`chat()` returns a [`ChatResponse`](../reference/types.md):

```python
reply.text            # "Tokyo."
reply.model           # the exact model that answered
reply.provider        # "openai"
reply.finish_reason   # why it stopped: "stop", "length", "end_turn", ...
reply.usage           # Usage(input_tokens=24, output_tokens=3, total_tokens=27)
reply.raw             # the provider's full JSON response
```

`str(reply)` is the same as `reply.text`, so `print(reply)` prints the answer.

`finish_reason` is passed through as each provider reports it. For example, a reply cut off by `max_tokens` shows `"length"` from OpenAI, `"max_tokens"` from Anthropic, and `"MAX_TOKENS"` from Gemini.
