---
title: "Find the right branch"
type: kt
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Find the right branch

**`trunk` is the default branch of every Qimono (TM) repository. No exceptions.** A repository that opens on `main` or `master` is a bug to fix, not a case to support.

## Why this page exists

On 2026-12-26 a new AI teammate tried to read our files. It guessed `main`, then `master`, found neither, and never tried `trunk`. The habit is reasonable, because most GitHub repositories use `main`. Our entry pages simply did not say otherwise.

A wrong guess has two outcomes. A missing branch gives a 404, which at least is loud. A frozen `main` answers with old content, which is worse, because nothing looks wrong.

## The rule

1. Read, commit and link on `trunk`.
2. New repositories start on `trunk`: [create a repository](create-a-repository.md).
3. If a repository opens on another branch, tell Albert at once and move it: rename its default branch to `trunk`.
4. If both `trunk` and `main` exist, `main` is dead. Do not read it, commit to it or link to it.

This is a breaking change, decided on 2026-12-26. Old links and clones that use `main` are expected to break, and we fix them forward.

## When an address must survive a mistake

`HEAD` means "the default branch", whatever it is called.

| You have | Do this |
|---|---|
| only web fetch | `https://raw.githubusercontent.com/qimono-repos/<repo>/HEAD/<path>` |
| git | `git ls-remote --symref https://github.com/qimono-repos/<repo> HEAD` |
| the GitHub command line | `gh repo view qimono-repos/<repo> --json defaultBranchRef` |

`HEAD` works because it is a pointer that each repository keeps to its own default branch. The address stays right even after a branch is renamed.

## Move an old clone

```bash
git branch -m main trunk
git fetch origin
git branch -u origin/trunk trunk
git remote set-head origin -a
```

Write `master` instead of `main` if that was the old name. In dotfiles, `trunk` was a new branch, so there it is `git fetch origin` and `git switch trunk`.

To make `trunk` the name in every repository you create from now on:

```bash
git config --global init.defaultBranch trunk
```

## Related

- [How we use git](how-we-use-git.md): what to do once you are on `trunk`.
- [Where things live](where-things-live.md): which repository to open in the first place.
- [Onboarding brief for any LLM](../onboarding/onboarding-Qimono-llm.md): carries the short version of this rule.
- [Always commit, always push](../policies/P4-always-commit-push.md): what to do once you are on the right branch.
- [Agents first](../concepts/agents-first.md): why an entry page must not depend on a lucky guess.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/knowledge-transfer/find-the-branch.md).
