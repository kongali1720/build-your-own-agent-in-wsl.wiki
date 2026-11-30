# Command Guardrails

`run_safe_wsl_command` in `tools/guard.py` protects shell execution inside WSL:

- Rejects empty or whitespace-only commands with `"Error: empty command."`. 
- Enforces an explicit allowlist of safe read-only commands and blocks unsafe commands with a `"Blocked:"` prefix.
- Catches `subprocess.TimeoutExpired` and reports the timeout threshold clearly.
- Uses `truncate_output` to cap oversized command outputs.
