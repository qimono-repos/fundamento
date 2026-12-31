---
title: "A URL is an API"
type: concept
status: living
created: 2026-12-31
updated: 2026-12-31
---

# A URL is an API

An address that others have saved is an interface: changing it is a breaking
change, even when no file behind it changes. In a team of AI teammates it matters
more, because every chat keeps its own copy and only a person can go round and
correct them.

## What happened

On 31 December 2026 we planned to rename `the-porketo` to `borso`. Claude wrote
two issues: first rename, then tell the nine LLM teammates. Albert Gruning saw
the order and stopped it.

The plan followed what the work needs: the new address must exist before you can
share it. The right question was who depends on the old one. The cost would have
been one click on GitHub, then nine errands for one person, perhaps on a phone
with 4G while a market is moving. The worst reader would not even complain: it
would read old news and sound confident.

## The order

| Step | What | Done when |
|---|---|---|
| 1. Announce | old address, future address, deadline | every reader answers "ready" and lists where it saved the old one |
| 2. Overlap | both addresses work | the old one still opens after the move |
| 3. Move | rename, then update the live links | the new address opens |
| 4. Confirm | tell every reader it is in force | each one repeats a line from the new page |
| 5. Retire | the old address goes | nobody uses it |

The web has a standard for step 1: the
[Sunset header, RFC 8594](https://www.rfc-editor.org/rfc/rfc8594.html), with
which a server says when an address will probably stop answering.

GitHub gives step 2 for free: after a rename, web links and git keep working. It
ends when somebody creates a new repository with the old name, and it does not
cover GitHub Pages or actions hosted in the repository
([GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)).

## Better: one front door

Announcing well still means nine messages at every move. So give the readers one
address that never changes, and let that page point to the current one. The next
move is then one edited line.

The first one is [the front door of THE-PORKETO](../knowledge-transfer/the-porketo-door.md).
It removes a second timebomb too: the handoff file has the month in its name.

## Make failure loud

Every voice starts with the "Last updated" time it read. Eight equal times and
one different one show who is lost, in the messages a person reads anyway.

## Before you rename anything

1. Who has saved this address, and who has to correct each copy?
2. Can they all be warned before the date? Somebody is always away.
3. How will we notice a reader who missed it?

## Related

- [The front door of THE-PORKETO](../knowledge-transfer/the-porketo-door.md): the idea in use.
- [Single source of truth](single-source-of-truth.md): nine saved copies are nine truths.
- [Find the right branch](../knowledge-transfer/find-the-branch.md): `HEAD` is a front door for branches.
- [P5. Naming](../policies/P5-naming.md): a good first name saves the move.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/a-url-is-an-api.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/a-url-is-an-api.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
