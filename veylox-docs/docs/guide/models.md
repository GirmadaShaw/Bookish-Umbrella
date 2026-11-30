# Models

## Which models can I use?

```python
client.list_models()
# ['gpt-4o', 'gpt-4o-mini', 'o3-mini', ...]
```

This asks the provider for every model your key can use and returns the ids sorted alphabetically. Any of these ids works as `model=` in `chat()` and `stream()`.

The list is fetched once and cached on the client. To fetch it again:

```python
client.list_models(refresh=True)
```

## Mistyped model names

If you ask for a model that doesn't exist, veylox raises `ModelNotFoundError` with suggestions from your model list:

```python
try:
    client.chat("Hi", model="gpt-4o-mnii")
except veylox.ModelNotFoundError as e:
    print(e)              # OpenAI doesn't have a model called 'gpt-4o-mnii'. ... Did you mean: gpt-4o-mini?
    print(e.suggestions)  # ['gpt-4o-mini']
```

## Gemini model names

Gemini's API calls models `models/gemini-2.5-flash`. veylox accepts that form as well as plain `gemini-2.5-flash`, and `list_models()` returns the plain form. Tuned models work too: pass `model="tunedModels/your-model"`.
