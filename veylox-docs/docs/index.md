# veylox

**One key. Every model.**

veylox is a small Python library that takes an API key from any major LLM provider, works out which provider it belongs to, and gives you a client for every model behind it. You call the same simple methods whatever the provider.

```python
import veylox

client = veylox.connect("sk-ant-...")   # any supported key
print(client.provider)                  # "anthropic"

reply = client.chat("Explain recursion in one sentence.", model="claude-sonnet-4-5")
print(reply)
```

## Why veylox?

Other multi-provider libraries make you say which provider you're using, through model prefixes like `"openai/gpt-4o"` or a separate client class per provider. veylox reads that from the key itself.

- **No provider setup.** The key decides the provider.
- **Same methods everywhere.** [`chat`](guide/chat.md), [`stream`](guide/streaming.md), [`list_models`](guide/models.md), `verify`, and an [`_async`](guide/async.md) version of each.
- **Clear errors.** Missing parameters are caught before any request is sent, and mistyped model names come back with "did you mean" suggestions. See [Handling errors](guide/errors.md).
- **Lightweight.** One dependency (`httpx`). Fully typed.
- **Safe by default.** Your full key never appears in printed objects, logs or error messages.

## Supported providers

| Provider | Key looks like | `client.provider` |
|---|---|---|
| OpenAI | `sk-...`, `sk-proj-...` | `"openai"` |
| Anthropic | `sk-ant-...` | `"anthropic"` |
| Google Gemini | `AIza...` or `AQ....` | `"gemini"` |
| Groq | `gsk_...` | `"groq"` |
| Mistral | 32 letters and digits | `"mistral"` |
| OpenRouter | `sk-or-...` | `"openrouter"` |

Next: [Getting started](getting-started.md).
