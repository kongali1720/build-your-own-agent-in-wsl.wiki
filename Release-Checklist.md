# Release Checklist

- [ ] `python3 -m compileall -q agent tools memory examples tests` succeeds.
- [ ] `PYTHONPATH=. python3 -m pytest tests/test_agent_core.py -v` passes all tests.
- [ ] `wsl-agent --help` prints usage cleanly.
- [ ] `git status -sb` shows clean working tree synced with `origin/main`.
