# Allowlist Design

`tools/guard.py` uses an explicit command allowlist instead of blocklisting dangerous commands.

- Only approved read-only diagnostic commands (such as `pwd`, `ls`, `whoami`, `date`, `uname`) pass.
- Commands outside the allowlist are rejected immediately with a `Blocked:` prefix.
- Keep the allowlist minimal and audit every addition carefully.
