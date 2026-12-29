---
title: "Day 1 and week 1"
type: onboarding
status: living
created: 2026-12-09
updated: 2026-12-28
---

# Onboarding

## Day 1

- [ ] Read the [README](../../README.md), then the [index](../index.md) and every policy in it.
- [ ] Open this repository as an Obsidian vault ([how](../knowledge-transfer/open-the-vault.md)).
- [ ] Read the Q-day game ([P2](../policies/P2-q-day-game.md)); it explains most decisions you will meet.
- [ ] Get an SSH client that is OpenSSH 10 or newer and check
      `ssh -G example.invalid | grep kexalgorithms` starts with `mlkem768x25519-sha256`
      (`qimono-repos/dotfiles`, `fleet/SSH-POST-QUANTUM.md`).
- [ ] Get access to [Linear](https://linear.app/qimono-workspace) and read how we use it ([P13](../policies/P13-project-management.md)).
- [ ] Learn the one word that changes how agents behave: [TS](../policies/P10-troubleshooting.md).
- [ ] Read [how we use git](../knowledge-transfer/how-we-use-git.md) before your first commit.
- [ ] Clone with Git 2.29 or newer (this repository uses SHA-256 object IDs).

## Week 1

- [ ] Read FIDI's README and `wiki/plan.md` (`qimono-repos/fidi`).
- [ ] Run FIDI's tests and `bin/fidi check`; understand why it says "Not yet".
- [ ] Pick one open item from FIDI's `wiki/plan.md` with Albert Gruning.

## Roles

- [Key holder](role-key-holder.md)

## Related

- [Knowledge transfer](../knowledge-transfer/knowledge-transfer.md): how what you learn gets back in here.
- [Mission](../culture/mission.md), [Vision](../culture/vision.md) and [Lore](../culture/lore.md)

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/day-1-and-week-1.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/day-1-and-week-1.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
