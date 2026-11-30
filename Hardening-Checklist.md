# Hardening Checklist

Before deploying or sharing changes:

- [ ] Confirm `tools/guard.py` only allows intended commands.
- [ ] Verify `timeout` and output truncation limits match workload needs.
- [ ] Ensure `.env`, tokens, and local state files are excluded from Git.
- [ ] Confirm all tests pass with `PYTHONPATH=. python3 -m pytest -v`.
