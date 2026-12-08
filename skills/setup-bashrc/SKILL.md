---
name: setup-bashrc
description: Recreate the user's ~/.bashrc shortcuts (git helpers, pnpm dk, rm -rf rk, and 3-letter SSH server aliases) after a PC reset or fresh Windows/Git Bash setup.
---

# Setup `~/.bashrc` Shortcuts

Use this skill whenever the user asks to recreate, restore, or set up their `~/.bashrc` shortcuts on a new or reset PC.

## Steps

1. Write the following configuration to `~/.bashrc` (on Windows: `C:\Users\<username>\.bashrc`), preserving any existing unrelated entries if appropriate or creating the file fresh on a new PC:

```bash
# Git Shortcuts
co() {
  if [ -z "$*" ]; then
    echo "Error: commit message required."
    echo "Usage: co <message>"
    return 1
  fi
  git add . && git commit -m "$*"
}

alias gp="git push"
alias gu="git pull"

# rimraf: recursively force remove files or directories
rk() {
  if [ -z "$1" ]; then
    echo "Usage: rimraf <path...>"
    return 1
  fi
  rm -rf "$@"
}

# dk: shortcut for pnpm run <script>
dk() {
  pnpm run "$@"
}

# SSH Server Shortcuts
alias ev1='ssh -i "$HOME/.ssh/elitedev-oracle.key" ubuntu@80.225.228.93'
alias ev2='ssh -i "$HOME/.ssh/elitedev-oracle.key" ubuntu@161.118.162.230'
alias shv='ssh -i "$HOME/.ssh/oracle_server.key" ubuntu@137.23.32.172'
alias aws='ssh -i "$HOME/.ssh/aws-server.pem" ubuntu@13.201.131.6'
```

2. Remind the user to:
   - Ensure their SSH key files (`elitedev-oracle.key`, `oracle_server.key`, `aws-server.pem`) are placed in `~/.ssh/`.
   - Run `source ~/.bashrc` in Git Bash (or open a new terminal) to activate all shortcuts.
