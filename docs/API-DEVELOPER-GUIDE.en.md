# Crosby 1.0.0 — API Developer Guide

The native local API and OpenAI-compatible chat interface use the same local server. Default base URL: `http://127.0.0.1:17719/v1`. Keep local binding unless separately securing network access.

| Method | Endpoint |
|---|---|
| GET | `/health` |
| GET | `/v1/models` |
| POST | `/v1/chat/completions` |
| GET | `/crosby/v1/capabilities` |
| GET | `/crosby/v1/hardware` |
| GET | `/crosby/v1/runtime/devices` |
| POST | `/crosby/v1/runtime/plan` |
| GET | `/crosby/v1/models/status` |
| POST | `/crosby/v1/models/load` |
| POST | `/crosby/v1/models/unload` |
| POST | `/crosby/v1/context/plan` |
| GET | `/crosby/v1/telemetry` |
| POST | `/crosby/v1/cancel` |

## Model loading

Example for a compatible generic GGUF. Replace the path with an existing model file. Optimized MoE loading uses `provider: strata` and may require a prepared cache key and an allocatable context capacity; inspect capabilities and the runtime plan before using it.

```json
{
  "model_path": "D:/Models/example.gguf",
  "backend": "auto",
  "provider": "generic",
  "auto_context": true
}
```

POST this JSON to `/crosby/v1/models/load`. Check `/crosby/v1/models/status` and use the exact `id` from `/v1/models` once loaded. POST `{}` to `/crosby/v1/models/unload` when idle.

## Chat request

```json
{
  "model": "YOUR_LOADED_MODEL_ID",
  "messages": [{"role": "user", "content": "What is the capital of Germany?"}],
  "max_tokens": 8192,
  "reasoning_effort": "low",
  "stream": true,
  "stream_options": {"include_usage": true}
}
```

Send to `POST /v1/chat/completions`. The 8192 budget is an example, not a universal setting. `max_completion_tokens` is an alternative; do not send both. Without a budget the default is 512 generated tokens, including reasoning. Omitted reasoning defaults to `auto`; effects depend on the model/template.

For streaming, read `delta.content` as visible text and `delta.reasoning_content` separately. Handle usage-only chunks, `finish_reason` and `[DONE]`. Usage must be requested explicitly for streaming; non-streaming returns usage. Native metrics may not be present in SSE. `finish_reason: length` indicates exhausted budget and may occur before visible output. Context overflow can return HTTP 400; messages are not silently dropped. Choose a suitable context and budget, rather than automatically retrying.

## Supported scope

The chat API implements a subset of the OpenAI interface; native OpenAI tool/function calls are not supported in this version. Model management is via Crosby's native endpoints; the model list is not an on-disk catalog. Client-specific defaults can differ. The application must send suitable generation parameters and interpret the returned fields. Local inference does not incur cloud-provider API fees. Unsupported requests should be surfaced to the user rather than silently modified.
