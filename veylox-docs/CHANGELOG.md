# Changelog

## 0.1.1 (unreleased)

### Fixed

- Google Gemini keys in the newer `AQ.` format are now detected. Previously they raised `UnknownKeyError` unless you passed `provider="gemini"`.

## 0.1.0 (2026-11-30)

### Fixed after code review

- `verify()` now catches bad OpenRouter keys (OpenRouter's model list is public, so it checks `/key` instead).
- Anthropic streams report input tokens (taken from `message_start`) as well as output tokens.
- A 404 or 400 is only `ModelNotFoundError` when the provider's message names the requested model. A bare 404, such as from a wrong `base_url`, is a `ProviderError` that includes the URL.
- Tighter matching of error messages, so an unrelated 400 isn't misread as a missing model or a bad key.
- New `PermissionDeniedError` for HTTP 403 (valid key, access refused). Previously 403s were reported as a rejected key.
- `"error": null` in a stream chunk is no longer treated as a failure.
- Extras that would overwrite veylox's own fields (`stream`, plus Gemini's `contents` and `systemInstruction`) are rejected. A Gemini `generationConfig` extra is merged instead of replacing veylox's settings.
- Clear `InvalidRequestError`s for `stop=5`, NaN or infinite `temperature`/`top_p`, a bad `timeout`, and a non-string `provider=`.
- `stream_async()` gives "did you mean" model suggestions like the other methods.
- Keys shorter than 16 characters are fully masked (`***`).
- `connect(verify=True)` closes its connection if verification fails.
- A prompt Gemini blocks raises `InvalidRequestError` instead of returning an empty reply.
- Gemini `tunedModels/...` names work.
- The publish workflow refuses a tag that doesn't match the package version.
- `timeout` accepts `None` (no limit) and `httpx.Timeout` objects as well as seconds.
- A model name is matched as a whole word, so short names and empty segments can't match unrelated text. A proxy 404 that echoes the request path is treated as a wrong URL, not a missing model.

### Added

- First release: `veylox.connect()` detects the provider from the key (OpenAI, Anthropic, Gemini, Groq, Mistral, OpenRouter).
- `chat`, `stream`, `list_models`, `verify` and their `_async` versions.
- `client.provider` / `client.provider_info` / `veylox.detect_provider()`.
- Typed errors with "did you mean" model suggestions.
