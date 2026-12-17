# Crosby 1.0.0 — Technical Configuration Guide

## Server options

Run `core\bin\crosby_server.exe --help` for the installed binary's authoritative options. Examples below are not universal recommendations. Relative paths refer to the distribution root.

| Option | Purpose |
|---|---|
| `--port N` | Listening port; default 17719 |
| `--bind 127.0.0.1` | Loopback |
| `--settings FILE` | Persistent settings file |
| `--save-settings` | Save selected port and exit |
| `--profile-root DIRECTORY` | Local optimization profiles |
| `--prepare-root DIRECTORY` | Native preparation cache |
| `--worker-root DIRECTORY` | Worker files |
| `--api-key-file FILE` | Optional local API authentication |

## Generation and context

| Parameter | Guidance |
|---|---|
| `max_tokens` or `max_completion_tokens` | Set an explicit output budget; default 512 when omitted, including reasoning. Do not send both. |
| `reasoning_effort` | Use `low` for a concise initial test; `auto` is the default. Effect depends on the model/template. |
| `temperature`, `top_p` | Adjust only when supported by the selected runtime. Hold them constant for comparisons. |
| `context`, `context_capacity`, `auto_context` | Native model-load settings; physical capacity and backend limits apply. |

Use a budget consistent with prompt, history and effective context. Generic context planning supports up to 32,768 tokens in this version. Model-declared context is not a guaranteed allocation. Query runtime capabilities before using optional features.

## Auto-Tweak and advanced tuning

Start with `backend: auto` and a dedicated local profile directory. The runtime can reuse validated profiles. MTP depth, verification windows, expert-cache placement, PCIe balance and CPU worker counts are interacting implementation-level controls. A portable public override contract for every internal worker flag has not been established. Do not copy another machine's raw profile or private worker recipe; use the installed CLI help and supported API fields. No claim is made that every backend exposes the same controls.

## Benchmarking

Record model file/quantization, backend, hardware, driver, actual context, input/output token counts, reasoning level and sampling. Compare identical prompts and budgets over repeated runs, check output quality, and distinguish native decode throughput from end-to-end throughput. Preserve the last working profile before experimenting. Avoid releasing private profiles, prompts, local paths or logs.
