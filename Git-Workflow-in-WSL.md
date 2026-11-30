# Git Workflow in WSL

Keep the main repository and `.wiki` clone cleanly synchronized:

```bash
cd ~/build-your-own-agent-in-wsl
git status -sb
git log -n 5 --oneline
```

Use focused commit messages and verify `git status -sb` after pushing.
