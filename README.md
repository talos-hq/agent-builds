# agent-builds

Tested setups for running agents: which model, engine, hardware and settings work together,
what was tried and rejected, and the evidence. Check here before choosing a local model stack
for a client.

## Builds

| Build | Hardware | Model | Use | Rejected | Tested |
|---|---|---|---|---|---|
| [Qwen4-35B-A3B on a Mac mini M5 Pro](builds/qwen4-35b-a3b-mac-mini-m5-pro-48gb/README.md) | Apple M5 Pro, 48 GB | Qwen4-35B-A3B | mlx-vlm 0.8.6, 66–69 tok/s | TensorFold 1.5.1, 12–14 tok/s | 2026-12-31 |

## Search

From a checkout, search for a chip, model, engine or error message:

```bash
grep -rni "m5 pro" builds/
```

Without a checkout:

```bash
gh search code --repo talos-hq/agent-builds "TensorFold"
```

## Add a build

See [`AGENTS.md`](AGENTS.md) for the layout and rules.
