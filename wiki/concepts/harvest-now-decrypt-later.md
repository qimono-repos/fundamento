---
title: "Harvest now, decrypt later"
type: concept
status: living
created: 2026-12-21
updated: 2026-12-21
---

# Harvest now, decrypt later

An attacker can record encrypted traffic today and wait for a quantum computer
that opens it. So data that must stay secret for years is already at risk, even
if that computer does not exist yet.

## Consequences

- The day that matters is the day the data was **sent**, not the day the computer arrives.
- Upgrading later does not protect what was already recorded.
- Key exchange comes first, because it is what the harvester needs to break. Signatures protect the present moment, and a forged signature needs the computer to exist at that time.

The [Q-day game](../policies/P2-q-day-game.md) takes this to the limit on
purpose: play as if the computer exists and the harvest already happened.

## Related

- [P2. The Q-day game](../policies/P2-q-day-game.md)
- [P3. Fail fast, never fall back](../policies/P3-fail-fast.md)
- [The tipping point](../strategy/tipping-point.md): this fear is an overstory Qimono (TM) rides; encryption is being commoditized, authentication is the open half.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/harvest-now-decrypt-later.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/harvest-now-decrypt-later.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
