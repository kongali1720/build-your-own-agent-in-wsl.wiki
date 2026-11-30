# Security Considerations

- Never execute arbitrary unvalidated shell strings without allowlist checks.
- Keep `timeout` bounded on subprocess execution to prevent hung commands.
- Avoid committing `.env` files or secrets to Git.
