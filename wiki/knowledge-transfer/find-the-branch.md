---
title: "Find the right branch"
type: kt
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Find the right branch

Qimono (TM) works on `trunk`, not on `main` or `master`. Not every repository has moved yet, so never guess: ask the repository, or use `HEAD`, which always means its default branch.

## Why this page exists

On 2026-12-26 a new AI teammate tried to read our files. It guessed `main`, then `master`, found neither, and never tried `trunk`. The habit is reasonable, because most GitHub repositories use `main`. Our entry pages simply did not say otherwise.

A wrong guess has two outcomes. A missing branch gives a 404, which at least is loud. A frozen `main` answers with old content, which is worse, because nothing looks wrong.

## The rule

1. Try `trunk` first.
2. If you do not know the branch, use `HEAD` in the address.
3. New repositories start on `trunk`.
4. If you find both `trunk` and `main`, `main` is a frozen copy. Do not read it, commit to it or link to it.

## How to do it

| You have | Do this |
|---|---|
| only web fetch | `https://raw.githubusercontent.com/qimono-repos/<repo>/HEAD/<path>` |
| git | `git ls-remote --symref https://github.com/qimono-repos/<repo> HEAD` |
| the GitHub command line | `gh repo view qimono-repos/<repo> --json defaultBranchRef` |

`HEAD` works because it is a pointer that each repository keeps to its own default branch. The address stays right even after a branch is renamed.

## Where each repository stands

Checked on 2026-12-26 with `git ls-remote`. The commands above win if this list is old.

- **On `trunk`:** fundamento, lancxu, fidi, stilo, torcxo, proxora, qu, the-porketo, mit-x-pro-wiki, mit-prox-rd, guwaby.
- **Moving to `trunk`:** dotfiles. Work already happens on `trunk`; `main` is frozen.
- **Still on `main`:** rakontu, elstaru, guwaby-mono, guwabyvega, the-match, QimonoPortfolio, qimono-repos.

## Related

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
