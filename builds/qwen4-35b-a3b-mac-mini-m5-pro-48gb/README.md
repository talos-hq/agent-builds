---
type: build
title: "Qwen4-35B-A3B on a Mac mini M5 Pro (48 GB)"
description: "Serve Qwen4-35B-A3B to Hermes with mlx-vlm 0.8.6 (66-69 tok/s); TensorFold 1.5.1 was about 5x slower"
hardware: "Mac mini, Apple M5 Pro, 48 GB unified memory"
os: "macOS 27.3.1"
model: "Qwen4-35B-A3B"
engine: "mlx-vlm 0.8.6"
rejected: "TensorFold 1.5.1 (TFQ-3.55)"
agent: "Hermes"
source: "customer report"
tested: 2026-12-31
verified_by_talos: false
---

# Qwen4-35B-A3B on a Mac mini M5 Pro (48 GB)

**Use mlx-vlm 0.8.6, not TensorFold 1.5.1.** The customer measured 66–69 tok/s decode on
mlx-vlm and 12–14 tok/s on TensorFold running alone.

Full customer report, unedited: [`report.md`](report.md). Talos has not reproduced it.

## The build

| Part | Value |
|---|---|
| Model | `mlx-community/Qwen4-35B-A3B-4bit` |
| Engine | mlx-vlm 0.8.6 in a Python 3.12 venv |
| Memory | ~34.6 GB peak, so don't load a second model server on 48 GB |
| Context | 131,072, set in the client config |
| Hermes setting | `agent.reasoning_effort: low` |

```bash
mlx_vlm.server --model mlx-community/Qwen4-35B-A3B-4bit --port 8080 --host 127.0.0.1
```

## If you see this

| Symptom | Cause and fix |
|---|---|
| HTTP 500 from the model server when Hermes calls it | Qwen4's chat template has no `medium` reasoning effort. Set `agent.reasoning_effort: low`. |
| `mlx-lm` won't load the model | `model_type` is `qwen4_moe`, a vision-language checkpoint. Use mlx-vlm 0.8.6 or newer. |
| TensorFold returns empty `content` | Thinking used up `max_tokens`. Pass `chat_template_kwargs: {"enable_thinking": false}` or raise the limit. |
| TensorFold refuses requests with 503 | Memory pressure, seen with mlx-vlm also loaded. Run one server at a time. |
| TensorFold truncates long sessions | Its default context here is 8,192. Set a larger one. |

## Talos notes on the evidence

These are our comments, not the customer's.

- **The speed gap is large enough to act on, but the test is narrow:** one five-word prompt,
  60–100 output tokens, 3 repeats. It says nothing about long-context or agent workloads.
- **The quants differ** (MLX 4-bit vs TFQ 3.55), so this compares two setups, not just two
  engines. TFQ 4.05 and 4.60 were not tested.
- **The checkpoint sizes need checking.** At the stated bit widths, 35B parameters would take
  roughly 16–18 GB. The report gives ~37 GB for the MLX shards, and 37.45 GiB downloaded but
  23.89 GiB of weights for TensorFold.
- **Still to test:** a long-context prompt, a real Hermes tool-calling session, and TFQ 4.60.
