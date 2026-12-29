---
title: "How we use git"
type: kt
status: living
created: 2026-12-28
updated: 2026-12-28
---

# How we use git

The protocol for every teammate, made of carbon or of silicon, in every Qimono (TM)
repository. One branch lives: `trunk`. Everything else is a short trip away from it and back.
Why we chose this: [trunk-based development](../concepts/trunk-based-development.md).

## The usual day

```mermaid
---
config:
  gitGraph:
    mainBranchName: trunk
---
gitGraph
  commit id: "trunk works"
  branch watch-skill
  commit id: "first try"
  commit id: "tests pass"
  checkout trunk
  merge watch-skill id: "feat: watch skill"
  branch fix-pairing
  commit id: "fix and test"
  checkout trunk
  merge fix-pairing id: "fix: pairing code"
  commit id: "docs: wiki note"
  commit id: "release" tag: "v0.1.0"
```

Each branch does one thing, returns to `trunk` as **one** commit (squash), and disappears. The
wiki note goes straight in. The release is a tag on `trunk`.

## Which way in?

```mermaid
flowchart TD
  A["I have a change"] --> B{"What is it?"}
  B -->|"a wiki page"| C["commit on trunk, push"]
  B -->|"code, a policy, AGENTS.md"| D["branch from trunk"]
  D --> E["commit and push, as often as you like"]
  E --> F["pull request: why, what, checked"]
  F --> G{"CI green?"}
  G -->|no| E
  G -->|yes| H["Albert reads and squashes"]
  H --> I["one commit on trunk, branch deleted by GitHub"]
```

## Step by step

```sh
git switch trunk && git pull --rebase       # 1. start from today's trunk
git switch -c fix-pairing                   # 2. one branch, one purpose
git add skills/watch.clj                    # 3. only the files you changed
git commit -m "fix(skills): name the wrong network"
git push -u origin fix-pairing              # 4. push at once (P4)
                                            # 5. open the pull request, wait for CI
git switch trunk && git pull --rebase       # 6. after the merge
git fetch --prune                           #    forget the branches GitHub deleted
git branch -D fix-pairing                   #    and your own copy
```

Step 6 needs the capital `-D`. After a squash, git does not see your commits on `trunk` and
says that the branch is not merged. Check that the pull request is, and then use it.

## The rules

1. **`trunk` always works.** If it breaks, fixing it or reverting comes before anything else.
2. **Start from `trunk`, return to `trunk`.** Never branch from another branch.
3. **Short.** Aim for the same day. If it grows past two days, split it.
4. **One purpose for each pull request.** The commit messages on the branch can be messy. The
   title and the description become the commit on `trunk`, so write those with care.
5. **Unfinished is fine, broken is not.** Merge a part that nobody can reach yet instead of
   keeping a branch open for weeks.
6. **Push always** ([P4](../policies/P4-always-commit-push.md)). Never ask whether to.
7. **Never rewrite `trunk`:** no force push. To undo something, `git revert`.
8. **The branch dies with the merge.** GitHub deletes it, so nobody ever cleans up by hand. "Restore branch" in the pull request
   brings it back.

## What goes straight to `trunk`

Wiki pages, the log and the wiki rank. They cannot break a build, and waiting would only make
them old. Policies and `AGENTS.md` change how everybody works, so they go by pull request, and
Albert decides by merging.

## Exceptions

- **Joining a whole repository into a monorepo:** a merge commit, so its history survives.
- **`archive/...` branches:** old work kept on purpose. Do not build on them or delete them.

## For an AI teammate

- **Never hand over a pull request that you have not just checked.** It must merge without
  conflicts and its checks must be green, today. If it does not, fix it first and then send the
  link. The older it is, the less you can trust it: every merge can break the ones still open.
  `gh pr list --json number,title,url,mergeable,updatedAt` shows it in one line. `UNKNOWN` means
  that GitHub is still working it out: ask again. After each merge, check the rest again.
- "No common history" is not a conflict that anybody can resolve: the branch is older than the
  repository's new history. Replay the change on a new branch from `trunk`.
- Before you write, look at the open pull requests. If one touches your files, build on it.
- Two agents in one repository means two branches and two folders: use `git worktree`.
- Commit as [your own author](../../AGENTS.md), and say in the pull request what you checked and
  what you did not.
- Do not merge your own pull request. Do not delete a branch that you did not create without a
  yes that names it.

## Related

- [Trunk-based development](../concepts/trunk-based-development.md): the idea, next to Git flow and GitHub flow.
- [Find the right branch](find-the-branch.md): why it is called `trunk`, and how to move an old clone.
- [Create a repository](create-a-repository.md): a new one is born with these settings.
- [P17, one change, one commit](https://github.com/qimono-repos/fundamento/pull/17): the shape of the squashed commit, waiting for Albert.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/knowledge-transfer/how-we-use-git.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/knowledge-transfer/how-we-use-git.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
