---
title: "P3. Fail fast, never fall back"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-21
---

# P3. Fail fast, never fall back

Adopted 2026-12-09 (Paramaribo, UTC-3).

If the post-quantum path is not available, stop with an error. Never add a
classical fallback "just in case":

- no classical key exchange group or algorithm offered next to the
  post-quantum one (TLS: only `X25519MLKEM768`; SSH: only
  `mlkem768x25519-sha256`);
- no classical-only signature accepted where an ML-DSA one is expected;
- no skipped verification, no "warn and continue";
- no Guix substitutes for anything that decides trust.

Concrete settings that follow from this:

- nginx: `ssl_protocols TLSv1.3;` and `ssl_ecdh_curve X25519MLKEM768;` with
  nothing after it. `X25519MLKEM768:X25519` is a dealbreaker: the second
  group is exactly the classical fallback a harvester waits for.
- Git: SSH only, pinned to `mlkem768x25519-sha256`; HTTPS, HTTP and git://
  transports disabled, because Git cannot pin TLS groups. Script:
  `qimono-repos/dotfiles`, `scripts/git-pq/`.

A client, server or build that cannot do post-quantum cannot talk to Qimono
(TM). That is the feature, not a bug.

Fleet settings, templates and checks: `qimono-repos/dotfiles`,
`fleet/FAIL-FAST-PQ.md`.

## Related

- [P2. The Q-day game](P2-q-day-game.md): where this rule comes from.
- [Security framework, not layer](../concepts/security-framework-not-layer.md): the wider idea.
- [P10. Troubleshooting](P10-troubleshooting.md): urgency never switches this policy off.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P3-fail-fast.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P3-fail-fast.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
