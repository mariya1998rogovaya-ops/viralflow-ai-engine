# ViralFlow AI Engine v1.0

A minimal Node.js backend for the first ViralFlow AI feature: generating three short-form video scripts through an OpenAI-compatible chat-completions API. The example configuration is pre-set for OpenRouter Free Models Router; the provider can be changed through environment variables.

## Requirements
- Node.js 20+
- An API key from an AI provider that supports the OpenAI-compatible `/chat/completions` endpoint and JSON output

## Suggested starting provider: OpenRouter Free Models Router

OpenRouter provides an OpenAI-compatible API. The `openrouter/free` router selects an available free model; availability and rate limits can vary. Check current limits and terms before relying on it. Do not send confidential client or personal information.

Example settings in `.env.example`:
- `AI_BASE_URL=https://openrouter.ai/api/v1`
- `AI_MODEL=openrouter/free`

## Run locally
1. Copy `.env.example` to `.env`.
2. Add your NEW OpenRouter key to `AI_API_KEY` in the server environment (do not use the key previously pasted into chat; revoke it). Never put the key in frontend code or commit it to Git.
3. Set `AI_BASE_URL` and `AI_MODEL` for your provider if needed.
4. Run `npm start`.
5. Check `GET http://localhost:8787/health`.

This starter intentionally does not include authentication, database persistence, billing, or the personal unlimited entitlement yet. Those must be implemented server-side before a public launch. The included in-memory rate limit is a basic development safeguard, not production-grade abuse protection.

## Generate scripts

`POST http://localhost:8787/api/reels/generate`

```json
{
  "topic": "3 ways to make your morning routine easier",
  "platform": "Instagram Reels",
  "language": "English",
  "audience": "Busy professionals",
  "style": "Warm, energetic, practical",
  "duration": "30 seconds",
  "goal": "Increase saves and shares"
}
```

Successful response:

```json
{
  "scripts": [
    {
      "title": "...",
      "hook": "...",
      "voiceover": "...",
      "visual_beats": ["..."],
      "caption": "...",
      "hashtags": ["..."],
      "call_to_action": "..."
    }
  ],
  "meta": { "platform": "Instagram Reels", "language": "English", "model": "..." }
}
```

## Important
- API keys are read only from server environment variables.
- The service returns a clear `AI_NOT_CONFIGURED` response until a key is configured; it does not fake successful AI output.
- Configure `ALLOWED_ORIGINS` to the exact deployed frontend origin(s) before deployment.
- Add authentication, persistent storage, provider spend limits, robust distributed rate limiting, logging/monitoring, and subscription enforcement before public launch.
