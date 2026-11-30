# Troubleshooting Imports

- **Numeric module names:** Use `importlib.import_module("examples.05_memory")` rather than `from examples.05_memory import ...` because `05_memory` starts with digits.
- **Module shadowing:** Avoid leaving a stray `agent.py` file in the repository root alongside the `agent/` package directory.
- **Subpackage discovery:** Keep `__init__.py` files inside `agent/`, `tools/`, and `memory/`.
