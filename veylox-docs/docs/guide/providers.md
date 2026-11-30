# Keys and providers

## How detection works

When you call `veylox.connect(key)`, veylox reads the key's format. It makes no network call.

| Key looks like | Provider |
|---|---|
| starts with `sk-ant-` | Anthropic |
| starts with `sk-or-` | OpenRouter |
| starts with `sk-` (including `sk-proj-`) | OpenAI |
| starts with `gsk_` | Groq |
| starts with `AIza` | Google Gemini |
| exactly 32 letters and digits | Mistral |

Prefixes are checked most specific first, so an Anthropic key (`sk-ant-...`) is never mistaken for an OpenAI key (`sk-...`).

Your key is only ever sent to the provider it belongs to.

## Which provider is my key for?

```python
client = veylox.connect(key)

client.provider        # "groq"
client.provider_info
# ProviderInfo(id='groq', name='Groq', base_url='https://api.groq.com/openai/v1',
#              key_hint='gsk_...x9Q2', detected_by='prefix')
```

| `provider_info` field | Meaning |
|---|---|
| `id` | Short id, same as `client.provider` |
| `name` | Display name, e.g. `"Google Gemini"` |
| `base_url` | Where requests are sent |
| `key_hint` | Masked key, safe to print or log |
| `detected_by` | `"prefix"` if detected from the key, `"explicit"` if you passed `provider=` |

To check a key without making a client:

```python
veylox.detect_provider("AIza...")      # "gemini"
veylox.supported_providers()           # ['openai', 'anthropic', 'gemini', 'groq', 'mistral', 'openrouter']
```

## When detection fails

If veylox can't recognise the key, `connect()` raises `veylox.UnknownKeyError`. If you know which provider the key belongs to, say so:

```python
client = veylox.connect(key, provider="gemini")
```

`provider=` also accepts a few familiar names: `"google"` means `"gemini"`, `"claude"` means `"anthropic"`, and `"chatgpt"` means `"openai"`.

## Proxies and gateways

If you send traffic through a proxy that speaks a provider's API, point veylox at it:

```python
client = veylox.connect(key, provider="openai", base_url="https://my-gateway.example.com/v1")
```

## Timeouts

veylox waits up to 60 seconds for a provider. To change that:

```python
client = veylox.connect(key, timeout=120)                          # seconds
client = veylox.connect(key, timeout=None)                         # no limit
client = veylox.connect(key, timeout=httpx.Timeout(10, read=300))  # separate limits
```

## Closing connections

A client keeps its connections open so repeat calls are faster. Close it when you're done, or use it as a context manager:

```python
with veylox.connect(key) as client:
    print(client.chat("Hi", model="gpt-4o-mini"))
```
