# Code Style and Typing

Modules across the repository use explicit type annotations and clean helper boundaries.

- Use `from __future__ import annotations` for forward-compatible type hints.
- Keep pure helpers (`truncate_output`, `MemoryStore.load`/`save`) easy to unit test.
- Run `python3 -m compileall` before committing.
