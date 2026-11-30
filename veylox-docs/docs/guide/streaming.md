# Streaming

`client.stream()` takes the same arguments as [`chat()`](chat.md), but gives you the reply piece by piece as the model writes it.

```python
for chunk in client.stream("Write a short poem about the sea.", model="gemini-2.5-flash"):
    print(chunk, end="", flush=True)
```

Each piece is a [`StreamChunk`](../reference/types.md):

| Field | Meaning |
|---|---|
| `text` | The new text in this piece (`str(chunk)` gives the same) |
| `finish_reason` | Set on the last piece |
| `usage` | Token counts, on the last piece when the provider sends them |
| `raw` | The provider's raw event |

## Collecting the full text

```python
pieces = []
for chunk in client.stream("Tell me a joke", model="llama-3.3-70b-versatile"):
    pieces.append(chunk.text)
full_text = "".join(pieces)
```

## Errors while streaming

- Invalid arguments raise `InvalidRequestError` as soon as you call `stream()`, before the loop starts.
- Errors from the provider (bad key, unknown model, ...) raise when the loop starts.
- If the provider fails partway through (for example, Anthropic's "overloaded"), the loop raises `ProviderError` instead of ending quietly.

With Anthropic, the last chunk's `usage` has both input and output token counts. veylox combines the counts Anthropic sends at the start and the end of the stream.
