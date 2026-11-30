# Build Your Own Agent in WSL

A practical guide to building, guarding, persisting, testing, and running a tool-calling AI agent inside **WSL (Windows Subsystem for Linux)** with Python.

## Core Modules

- `agent/loop.py` — Tool-calling agent loop, JSON argument validation, and `max_steps` enforcement.
- `agent/cli.py` — CLI entry point (`wsl-agent`), `.env` loader, and `--max-steps` clamping.
- `tools/guard.py` — Command allowlist enforcement, timeout handling, empty input checks, and output truncation.
- `memory/store.py` — JSON-backed message history persistence and `max_messages` trimming.
- `examples/05_memory.py` & `examples/06_ship.py` — Persistent memory workflow and CLI shipping example.
- `tests/test_agent_core.py` — Unit test suite covering guardrails, memory, loop execution, and CLI flags.

## Wiki Navigation

- [[Getting-Started]]
- [[Architecture-Overview]]
- [[Agent-Loop]]
- [[CLI-Reference]]
- [[Command-Guardrails]]
- [[Memory-Store]]
- [[Testing-and-CI]]
- [[Packaging-and-Shipping]]
