---
title: "Single source of truth"
type: concept
status: living
created: 2026-12-21
updated: 2026-12-21
---

# Single source of truth

A single source of truth (SST) means each fact is written in exactly one place,
and everywhere else links to it. Two copies agree on the day they are made and
then drift.

## Where we use it

- `AGENTS.md` holds the content; `CLAUDE.md` is one line that points to it ([P11](../policies/P11-agent-files.md)).
- Startup rules live in FUNDAMENTO; other repositories link here.
- Tasks live in Linear, not in a file next to the code ([P13](../policies/P13-project-management.md)).
- Work exists where it is pushed, not on one laptop ([P4](../policies/P4-always-commit-push.md)).

When two pages disagree, do not pick one in silence. Create a Linear
issue that starts with "Decide:" ([P13](../policies/P13-project-management.md)).

## Related

- [P11. Agent files](../policies/P11-agent-files.md)
- [A URL is an API](a-url-is-an-api.md): what happens when an address has nine copies.
- [Zettelkasten](zettelkasten.md)

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/single-source-of-truth.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/single-source-of-truth.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
