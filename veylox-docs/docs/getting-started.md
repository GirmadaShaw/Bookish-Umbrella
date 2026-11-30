# Getting started

## Install

```bash
pip install veylox
```

veylox needs Python 3.10 or newer, and its only dependency is `httpx`.

## Your first request

```python
import veylox

client = veylox.connect("YOUR_API_KEY")
print(client.provider)          # which provider the key belongs to

reply = client.chat("Say hello in French.", model="gpt-4o-mini")
print(reply)                    # Bonjour !
```

Three things happened there:

1. **`veylox.connect(key)`** looked at the key's format and picked the provider. No network call was made.
2. **`client.chat(...)`** sent your prompt to that provider in its own API format.
3. **`print(reply)`** printed the reply text. `reply` also has `.usage`, `.finish_reason` and `.raw`.

!!! tip "Don't hard-code keys"
    Read the key from an environment variable instead of putting it in your code:

    ```python
    import os
    client = veylox.connect(os.environ["MY_LLM_KEY"])
    ```

## Not sure which model to use?

Ask the provider which models your key can use:

```python
client.list_models()
```

## Check the key before you rely on it

```python
client = veylox.connect(key, verify=True)
```

`verify=True` makes one free call that needs a valid key (listing models; for OpenRouter, reading the key's details) and raises `veylox.AuthenticationError` if the provider rejects the key.

## Where next

- [Keys and providers](guide/providers.md): how detection works and how to override it
- [Chatting](guide/chat.md): every parameter `chat()` takes
- [Streaming](guide/streaming.md): print replies as they're written
- [Handling errors](guide/errors.md): what can go wrong and how to catch it
