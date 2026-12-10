# P4. Always commit, always push

Adopted from `qimono-repos/dotfiles` (2026-12-09).

Uncommitted work is work not done. After any change:

1. `git add` only the files you changed (never secrets or credentials);
2. `git commit` with a clear message;
3. `git pull --rebase` (always pull before you push);
4. `git push`.

The only exceptions: an explicit instruction not to commit, or a change that
would commit a secret.
