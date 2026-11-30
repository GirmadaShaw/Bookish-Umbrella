# Async

Every network method has an async version with an `_async` suffix. Each takes the same arguments as its sync version and returns the same kind of result.

| Sync | Async |
|---|---|
| `client.chat(...)` | `await client.chat_async(...)` |
| `client.stream(...)` | `async for chunk in client.stream_async(...)` |
| `client.list_models()` | `await client.list_models_async()` |
| `client.verify()` | `await client.verify_async()` |

```python
import asyncio
import veylox

async def main():
    client = veylox.connect("gsk_...")

    reply = await client.chat_async("Hi!", model="llama-3.3-70b-versatile")
    print(reply)

    async for chunk in client.stream_async("Count to five.", model="llama-3.3-70b-versatile"):
        print(chunk, end="", flush=True)

asyncio.run(main())
```

## Running requests in parallel

```python
async def ask_all(client, questions, model):
    replies = await asyncio.gather(*(client.chat_async(q, model=model) for q in questions))
    return [r.text for r in replies]
```

!!! note
    The async methods open a fresh connection for each call, so one client works across separate `asyncio.run()` calls without any setup.
