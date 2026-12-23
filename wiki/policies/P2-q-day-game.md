---
title: "P2. The Q-day game"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-21
---

# P2. The Q-day game

Adopted 2026-12-09 (Paramaribo, UTC-3). Full text with every consequence:
`qimono-repos/fidi`, `wiki/threat-model-qday.md`.

## The game

Play as if these are true today:

1. A quantum computer with more than 1000 logical qubits exists and runs
   Shor's algorithm: every RSA, ECDH, ECDSA and Ed25519 private key can be
   computed from its public key.
2. A bad actor has already harvested everything harvestable: recorded
   sessions, published public keys, signed artifacts.
3. Nobody else has a quantum-safe end-to-end project, toolset and framework.
   Qimono (TM) and FIDI are the answer.

## The rules it gives us

| Rule | Meaning |
|---|---|
| Q1 | No trust decision rests on classical cryptography alone. |
| Q2 | Fail fast, never fall back (policy P3). |
| Q3 | Truth comes from ML-DSA signatures on content, not from the transport: "TLS for privacy, ML-DSA for truth". |
| Q4 | Every secret that crossed a classical channel is already known: rotate it. |
| Q5 | Trust anchors arrive out of band (paper, SD card, in person). |
| Q6 | Build from source, no substitutes, for anything that decides trust. |
| Q7 | The Guix revision we use is pinned and attested. |

Hybrids are fine only when the post-quantum half carries the security
(ML-DSA-65+Ed25519 composite signatures, ML-KEM+X25519 hybrid key exchange).

## Related

- [P3. Fail fast](P3-fail-fast.md): rule Q2 as a policy.
- [Harvest now, decrypt later](../concepts/harvest-now-decrypt-later.md): why the game starts "today".
- [Role: key holder](../onboarding/role-key-holder.md): who holds the trust anchor.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P2-q-day-game.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P2-q-day-game.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
