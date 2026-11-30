# Timeout and Truncation

Long-running or noisy commands in WSL can stall an agent loop or bloat context windows.

- Enforce a strict `timeout` on `subprocess.run` calls and return a clear timeout message on `subprocess.TimeoutExpired`.
- Apply `truncate_output` to cap standard output/error length while preserving diagnostic context.
