---
title: "P4. Always commit, always push"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-21
---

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

## Related

- [P6. Writing and teamwork](P6-writing-teamwork.md): the handoff that goes with the push.
- [Single source of truth](../concepts/single-source-of-truth.md): git is where the work exists.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P4-always-commit-push.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P4-always-commit-push.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
