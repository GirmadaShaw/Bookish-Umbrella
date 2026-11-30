# Handling errors

Every error veylox raises inherits from `veylox.VeyloxError`, so one `except` catches them all. Messages are written to be shown to people, and they never contain your full key.

```python
import veylox

try:
    reply = client.chat("Hi", model="gpt-4o-mini")
except veylox.AuthenticationError:
    print("The key was rejected. Is it correct, and not revoked?")
except veylox.PermissionDeniedError:
    print("The key works, but access was refused: check the model, your plan or region.")
except veylox.ModelNotFoundError as e:
    print(f"No such model. Did you mean: {e.suggestions}?")
except veylox.RateLimitError:
    print("Too many requests, or out of quota. Wait and retry.")
except veylox.VeyloxError as e:
    print(f"Something else went wrong: {e}")
```

## Error types

| Error | Raised when |
|---|---|
| `UnknownKeyError` | `connect()` can't tell which provider the key is for. Pass `provider=` |
| `InvalidRequestError` | A parameter is missing or invalid, the provider returned HTTP 400, or Gemini blocked the prompt |
| `AuthenticationError` | The provider rejected the key (HTTP 401, or Google's "API key not valid") |
| `PermissionDeniedError` | The key is valid but access was refused (HTTP 403): the model isn't enabled for your plan, or your region isn't supported. Don't replace the key; read the message |
| `ModelNotFoundError` | The model doesn't exist. `.suggestions` lists close matches. Only raised when the provider's message names your model; a bare 404 (often a wrong `base_url`) is a `ProviderError` |
| `RateLimitError` | Too many requests, or out of quota (HTTP 429) |
| `ProviderError` | The provider failed (HTTP 5xx), timed out, or couldn't be reached |

`UnknownKeyError` and `InvalidRequestError` are also `ValueError`s.

!!! note "Why 403 isn't an `AuthenticationError`"
    A 403 usually means your key is valid but not allowed to do this. If code that replaces keys on
    `AuthenticationError` also fired for 403s, it would throw away keys that work. Catch
    `PermissionDeniedError` separately, or catch `VeyloxError` for both.

## What every error carries

| Attribute | Meaning |
|---|---|
| `message` | Human-readable explanation (also `str(error)`) |
| `provider` | The provider involved, e.g. `"openai"`, when known |
| `status_code` | The HTTP status from the provider, when there was one |

## Retrying

veylox doesn't retry for you, so you decide what's safe to repeat. `RateLimitError` and `ProviderError` are usually worth retrying after a pause:

```python
import time

for attempt in range(3):
    try:
        reply = client.chat("Hi", model="gpt-4o-mini")
        break
    except (veylox.RateLimitError, veylox.ProviderError):
        time.sleep(2 ** attempt)
```
