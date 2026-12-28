---
title: "P17. One change, one commit, one why"
type: policy
status: proposed
created: 2026-12-28
updated: 2026-12-28
---

# P17. One change, one commit, one why

Proposed 2026-12-28 (Paramaribo, UTC-3). Albert decides by merging it.

**A pull request does one thing, and lands on `trunk` as one commit (squash merge)
whose message says why.** History is not a trophy. It is worth what its messages say.

## The commit message

```text
Watch skill: find why a watch does not connect

Why: three pairing codes were spent on a network that could never work.
What: a program that names the cause, and rules for guiding the person.
Checked: 15 of 15 states with a simulated adb. Not checked: a real watch.
Refs: QIM-79

Co-authored-by: Claude_at_Qimono <claude@qimono.vip>
```

Four short lines. Whoever wrote the pull request writes them, and GitHub should be set
to use the pull request's title and description for a squash.

**Keep the `Co-authored-by` lines.** After a squash they are what remains of who
worked on it.

## Exceptions

1. **Joining a repository into a monorepo:** merge commit. Squashing it erased the
   members' history once (FIDI #38).
2. **A pull request that really holds several changes:** split it. If that is not
   possible, merge commit.

Pages that go straight to `trunk` (wiki) follow the same message rule, shorter.

## Why

- Albert: big companies squash, and a person needs one good summary per change, not
  every step on the way.
- **Our own log agrees.** Of FIDI's 425 commits (merges left out, 2026-12-28), only 101
  explain anything beyond their title.
- **Agents do use history, and the small ones use it most.** Adding the commit behind a
  buggy line raised repairs [by 51% and 64%](https://arxiv.org/html/2511.01047) for two
  weaker models, and by 4.4%, not significant, for a stronger one. Those tests gave
  the exact place of the bug. The small ones are the kind we ship.
- **Commits with one purpose helped a little** in [one study](https://arxiv.org/html/2610.11593v1):
  three to five points for two models with the best split, about nothing for some
  newer ones, no significance reported. So: one purpose per commit, not many commits.

What we do **not** claim: that Git history gets a project discovered by AI. We found
no evidence for that.

## Related

- [P4](P4-always-commit-push.md): commit and push always. On a branch, commit as messily as you like.
- [P13](P13-project-management.md): the Linear issue in `Refs`.
- [Writing for agents](../concepts/writing-for-agents.md): the message has the same readers.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P17-one-change-one-commit.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P17-one-change-one-commit.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
