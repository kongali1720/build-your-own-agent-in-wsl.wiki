# Troubleshooting Pytest

- Run with `PYTHONPATH=.` so top-level packages (`agent`, `tools`, `memory`, `examples`) resolve cleanly.
- Match `max_steps` assertions to actual step counts: `--max-steps 0` clamps to `1` step.
- Mock `subprocess.run` via `monkeypatch` to test `TimeoutExpired` deterministically without sleeping.
