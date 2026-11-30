# CLI Reference

`agent/cli.py` exposes the `wsl-agent` console script.

## Flags

- `--prompt` (required) — Prompt sent to the agent.
- `--max-steps` (default `5`) — Maximum loop iterations; values below `1` clamp to `1`.
- `--system-prompt` (default `"You are a concise, helpful WSL assistant."`) — System instruction sent to the model.
