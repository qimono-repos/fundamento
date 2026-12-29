---
title: "Trunk-based development"
type: concept
status: living
created: 2026-12-28
updated: 2026-12-28
---

# Trunk-based development

Everybody puts small changes into one shared branch, the trunk, many times a week. Branches
exist for hours or a day or two, so nobody works for long on an old picture of the project. It
is how Qimono (TM) works: [the protocol](../knowledge-transfer/how-we-use-git.md).

## Three ways to work

| | Git flow | GitHub flow | Trunk-based (ours) |
|---|---|---|---|
| Branches that live forever | `main` and `develop` | `main` | `trunk` |
| Other branches | feature, release, hotfix | one for each change | one for each change |
| How long they live | often weeks | as long as the review takes | hours, two days at most |
| Where a change goes | to `develop`, later to `main` | to `main`, by pull request | to `trunk`, by pull request. Wiki pages directly |
| A release is | a release branch, merged twice | a deploy | a tag on `trunk` |
| Unfinished work | waits in its branch | waits in its branch | goes in, where nobody can reach it yet |
| Good for | several versions supported at once | web services | small teams that move fast |

## Git flow, in a picture

```mermaid
---
config:
  gitGraph:
    mainBranchName: main
---
gitGraph
  commit id: "1.0" tag: "1.0"
  branch develop
  commit id: "start"
  branch feature
  commit id: "week 1"
  commit id: "week 2"
  checkout develop
  merge feature
  branch release
  commit id: "polish"
  checkout main
  merge release tag: "1.1"
  checkout develop
  merge release
```

One feature crosses four branches to reach its users. Vincent Driessen described it in 2010,
for software with numbered versions. In 2020 he added a note to
[his own article](https://nvie.com/posts/a-successful-git-branching-model/): teams that deliver
continuously should take something simpler, such as GitHub flow.

## So is ours GitHub flow?

Nearly. The buttons are the same: branch, pull request, merge, delete
([GitHub's own steps](https://docs.github.com/en/get-started/using-github/github-flow)). Two things
make it trunk-based:

1. **Time is a rule.** GitHub flow does not say how long a branch may live. We do.
2. **Releases come from `trunk`**, with a tag, and what is not ready stays out of reach instead
   of out of `trunk`.

The people behind [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/) also call the
two very similar. If a teammate knows GitHub flow, tell them: the same, but quicker.

## Why we chose it

- **Agents forget, `trunk` does not.** A new session reads `trunk`. Work that waits in a branch
  does not exist for it.
- **Small changes can be read.** One person reviews what many agents write.
- **Fewer conflicts.** Two branches that live a day rarely meet. Two that live a month always do.
- **The research points the same way.** DORA recommends
  [three or fewer active branches](https://dora.dev/capabilities/trunk-based-development/) in a
  repository and merging at least once a day.

## Where we still fall short

On 2026-12-28 FUNDAMENTO had five open pull requests, all waiting for a decision. That is above
DORA's three. The cure is to decide sooner or to close them.

## When we would choose something else

If Qimono (TM) had to support version 1 and version 2 for different customers, `trunk` alone
would not be enough. Then we would cut a release branch from a tag, fix on `trunk` first and
copy the fix over. The rest of the protocol would stay.

## Related

- [How we use git](../knowledge-transfer/how-we-use-git.md): the steps, with the diagram of a normal day.
- [P4](../policies/P4-always-commit-push.md): unpushed work does not exist. The same idea on one machine.
- [Agents first](agents-first.md): why the state of the project must be readable in one place.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/trunk-based-development.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/trunk-based-development.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
