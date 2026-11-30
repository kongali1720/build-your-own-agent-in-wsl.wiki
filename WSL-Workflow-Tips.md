# WSL Workflow Tips

- Keep the repository inside the Linux filesystem (`~/build-your-own-agent-in-wsl`) for fast file I/O and clean permissions.
- Activate `.venv` before running `wsl-agent` or `pytest`.
- Use single-block `cat << 'EOF'` commands when updating scripts or documentation files.
