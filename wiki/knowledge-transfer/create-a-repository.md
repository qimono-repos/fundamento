---
title: "Create a repository"
type: kt
status: living
created: 2026-12-26
updated: 2026-12-28
---

# Create a repository

**Every new Qimono (TM) repository is born with `trunk` as its default branch.** This applies to people and agents alike, and the one supported way to do it is the `new-repo` script in dotfiles.

## The steps

1. **Name it** with the [naming game](../policies/P5-naming.md). Check first that it is not a member of an existing group: a member gets a folder in its monorepo, not a repository.
2. **Create it** with the script, from a clone of [dotfiles](https://github.com/qimono-repos/dotfiles/tree/trunk/scripts/new-repo):

   ```sh
   bb scripts/new-repo/new-repo.clj my-project --public --description "What it is"
   ```

3. **Check it.** The script fails if GitHub opens the repository on anything but `trunk`. If you had to create it another way, run the check yourself:

   ```sh
   gh api repos/qimono-repos/my-project --jq .default_branch
   ```

4. **Merged branches go away.** The script turns on "Automatically delete head branches". Since 2026-12-28 it is on in every active repository of the startup. A deleted branch can be restored from its pull request.
5. **Register it** in [where things live](where-things-live.md), and give it a project in Linear ([P13](../policies/P13-project-management.md)).

## If you cannot run the script

Start with `git init --initial-branch=trunk`, commit, create an **empty** repository on GitHub and push `trunk` first.

The first branch pushed to an empty repository becomes its default. So do not let GitHub add a README or a licence: that creates the first branch with GitHub's own default name, which is how a `main` sneaks in.

An agent that can do neither does not create the repository. It asks Albert.

## Why a script and not only a rule

On 2026-12-26 we found 59 of 114 repositories on another branch. Nobody chose that: the tools have their own default, and a rule only works when somebody remembers it. The script makes the right branch the easy path, and checks the result instead of trusting it.

## Related

- [Find the right branch](find-the-branch.md): the rule this page keeps true.
- [Agent files](../policies/P11-agent-files.md) and [Wiki first](../policies/P12-wiki-first.md): the files the script writes for you.
- [Fail fast](../policies/P3-fail-fast.md): why the script pushes over SSH only and stops on a wrong branch.
- [Where things live](where-things-live.md): where the new repository gets listed.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/knowledge-transfer/create-a-repository.md).
