# P4. Always commit, always push

Adopted from `qimono-repos/dotfiles` (2026-12-09). Strengthened 2026-12-17.

**Uncommitted work and unpushed work are work not done.** Qimono (TM) is a
networked team (people and AI teammates on several machines) orchestrated by
git: work that stays on one machine does not exist for anyone else. Leaving
work unpushed is a fatal error, not an oversight.

After any change:

1. `git add` only the files you changed (never secrets or credentials);
2. `git commit` with a clear message;
3. `git pull --rebase` (always pull before you push);
4. `git push`.

**Do not ask whether to commit or push.** Committing and pushing are part of
the change itself, not a separate decision. Changes that need approval go
through a branch and a pull request, which is pushed too.

The only exceptions: an explicit instruction not to commit, or a change that
would commit a secret.
