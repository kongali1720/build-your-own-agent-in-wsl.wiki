# Architecture Overview

The repository separates execution control, command safety, state persistence, and CLI parsing into focused packages:

- `agent/` — Orchestrates model calls, tool invocations, and command-line flags.
- `tools/` — Enforces safe subprocess execution inside WSL.
- `memory/` — Persists conversation turns on disk in JSON format.
- `examples/` — Demonstrates multi-turn memory and packaged execution workflows.
- `tests/` — Validates behavior deterministically with scripted fake clients and monkeypatching.
