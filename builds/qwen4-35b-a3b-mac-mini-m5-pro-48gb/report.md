# TensorFold 1.5.1 vs mlx-vlm on Qwen4-35B-A3B — Mac mini M5 Pro (48 GB), Dec 31 2026

A one-evening head-to-head test: can TensorFold's speculative-decoding engine beat
the MLX/`mlx-vlm` stack that was already serving Qwen4-35B-A3B on an M5 Pro Mac mini?
Short answer: **no — TensorFold was 4–5× slower on this model and chip.**

---

## Machine & setup

| | |
|---|---|
| Hardware | Mac mini, **Apple M5 Pro, 48 GB unified memory**, macOS 27.3.1 (Golden Gate) |
| Model | **Qwen4-35B-A3B** (MoE, `qwen4_moe` family) — the same model both sides |
| Baseline engine | **mlx-vlm 0.8.6** (Python 3.12 venv), `mlx_lm.server`-style OpenAI server, model `mlx-community/Qwen4-35B-A3B-4bit` (7 shards, ~37 GB) |
| Challenger | **TensorFold 1.5.1 native** (macOS arm64 release archive, sha256 verified), `TensorFold/Qwen4-35B-A3B-TFQ-3.55` (37.45 GiB pull) |
| Serving | OpenAI-compatible `/v1/chat/completions`, loopback, same prompt, temperature default (mlx-vlm: greedy-ish default; TensorFold: exact/sampling "exact") |
| Test date | 2026-12-31 |

## Results

Prompt used for the decode benchmark: `"Say hello in five words."`, `max_tokens` 60–100,
3 repeats each, warm servers.

| Metric | mlx-vlm 0.8.6 | TensorFold 1.5.1 (TFQ-3.55) |
|---|---:|---:|
| **Decode speed** | **66–69 tok/s** | **11–17 tok/s** |
| 100-token reply wall time | ~1.5 s | ~6 s (≈ 5.8–6.2 s) |
| Prefill — first (cold) request, 28 tok | ~1.5 s | 1.2 s |
| Prefill — warm/cached | ~0.1–0.3 s (cache hit 304 tok/s) | 0.15–0.42 s |
| Time to first token (warm) | — | 0.27–0.42 s |
| Peak memory | **~34.6 GB** | 26.5 GB startup budget (reported weights 23.89 GiB) |
| Load → ready | ~60–90 s | **20.0 s** |
| Default context | 131,072 (set in client config) | **8,192** (engine default; no cost adapter for this family) |
| Speculative drafting | n/a (no drafting) | MTP + copies: 43 rounds, 95 drafted, 56 accepted → **acceptance 57–64%, 2.3 tok/round** |
| Answer quality on this prompt | `"Hello there, how are you?"` (8 tok, no reasoning text) | `"Hello, nice to meet you."` (thinking off); with defaults it spends the whole budget in `reasoning_content` and `content` comes back empty |

### What we saw on the TensorFold side (raw observations)

- **TensorFold loaded fast** (20 s to ready) and its **prefill was fine** — but decode is
  bandwidth/compute bound and drafting only yielded ~2.3 tokens per verify round
  (57–64 % acceptance), so its headline speculative-decoding win didn't materialise on
  this model + chip.
- **Memory pressure warnings**: while the mlx-vlm server was also loaded (it holds ~34.6 GB),
  the 48 GB machine went into "warning", then "critical — new requests refused with 503".
  After stopping mlx-vlm completely, TensorFold alone ran at 12–14 tok/s — so the slowdown
  is real, not just contention.
- **Default `thinking: on`**: with `max_tokens` 100 the reply fills `reasoning_content`
  and leaves `content` empty; you must pass
  `chat_template_kwargs: {"enable_thinking": false}` or raise `max_tokens`.
- **TFQ 3.55 is a lower-bit quant** than the MLX 4-bit checkpoint (3.55 bpw vs ~4.6 bpw
  TFQ-4.60 variant) — the HF card's KL table puts it a little further from the BF16 gold
  model. If trying TensorFold, test TFQ 4.05 or 4.60 first, not 3.55.
- **Context window default is only 8,192**; plan on passing a larger context explicitly
  (mlx-vlm served 131,072 fine).
- **Privacy note for the values-sensitive:** TensorFold ships cloud connectors and a fleet
  console; run CLI only / Minimal mode, and never enable connectors on a machine holding
  private data.
- **Tool-call reliability** was the open objection from an earlier assessment (reports of
  fabricated tool results in TensorFold's own agent framework, unresolved). Irrelevant to
  this speed test — Hermes was doing the tool calling here — but worth testing before
  trusting its agent features.

## Verdict

**Keep mlx-vlm 0.8.6 on the M5 Pro 48 GB.** TensorFold 1.5.1 runs Qwen4-35B-A3B
correctly (bit-exact mode reported) but is ~4–5× slower in decode on this hardware/model,
with a smaller default context and memory pressure when co-resident with the baseline
server. The marketing numbers (90–320 tok/s on M5 Max/Ultra) do not transfer to an
M5 Pro 48 GB on this MoE model.

## Reproduce (for the curious)

```bash
# TensorFold 1.5.1 native (Apple silicon)
V=1.5.1
curl -fLO https://github.com/ashhart/TensorFold/releases/download/v$V/tensorfold-$V-macos-arm64.tar.gz
curl -fLO https://github.com/ashhart/TensorFold/releases/download/v$V/tensorfold-$V-macos-arm64.tar.gz.sha256
shasum -a 256 -c tensorfold-$V-macos-arm64.tar.gz.sha256
tar -xzf tensorfold-$V-macos-arm64.tar.gz
cd tensorfold-$V-macos-arm64
bin/tensorfold-native pull TensorFold/Qwen4-35B-A3B-TFQ-3.55   # 37.45 GiB
bin/tensorfold-native serve TensorFold/Qwen4-35B-A3B-TFQ-3.55 --port 8081 --host 127.0.0.1
#   curl 127.0.0.1:8081/v1/chat/completions  -d '{"model":"Qwen4-35B-A3B-TFQ-3.55","messages":[{"role":"user","content":"Say hello in five words."}],"max_tokens":60}'
```

```bash
# Baseline: mlx-vlm 0.8.6 in a Python 3.12 venv, model mlx-community/Qwen4-35B-A3B-4bit
mlx_vlm.server --model mlx-community/Qwen4-35B-A3B-4bit --port 8080 --host 127.0.0.1
#   curl 127.0.0.1:8080/v1/chat/completions  -d '{"model":"mlx-community/Qwen4-35B-A3B-4bit","messages":[{"role":"user","content":"Say hello in five words."}],"max_tokens":60}'
```

Gotchas that cost us time, in case you hit them:
- `mlx-lm` (text-only) doesn't load Qwen4 — its `model_type` is `qwen4_moe` (a vision-language
  checkpoint). Use `mlx-vlm ≥ 0.8.6` (chips with `mlx_vlm/models/qwen4_moe`), on Python ≥ 3.10.
- Qwen4's chat template accepts only reasoning efforts `xhigh | high | low | off` — Hermes
  sent `medium` and got HTTP 500. Set `agent.reasoning_effort: low`.
- Qwen4's native context is `max_position_embeddings: 1,048,576` (from `config.json`), not the
  32k class default.
- On macOS, `curl | bash` installers need OpenSSL 3 (LibreSSL lacks Ed25519 verify); the
  TensorFold release tarball path above avoids Homebrew entirely.

## Sources
- tensorfold.dev, github.com/ashhart/TensorFold v1.5.1 release (Dec 29 2026)
- huggingface.co/TensorFold/Qwen4-35B-A3B-TFQ-3.55 and TFQ 4.05/4.60 model cards
- huggingface.co/mlx-community/Qwen4-35B-A3B-4bit, huggingface.co/Qwen/Qwen4-35B-A3B
- All numbers above measured locally on the M5 Pro 48 GB described; no vendor claims used.
