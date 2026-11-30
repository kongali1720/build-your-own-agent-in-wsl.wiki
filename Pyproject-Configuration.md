# Pyproject Configuration

`pyproject.toml` centralizes build metadata, Python version requirements, dependencies, and console entry points.

- Exposes `wsl-agent = "agent.cli:main"` under `[project.scripts]`.
- Declares `pytest` under `[project.dependencies]`.
- Targets Python `>=3.10`.
