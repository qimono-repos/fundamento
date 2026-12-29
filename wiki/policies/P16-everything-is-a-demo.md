---
title: "P16. Everything is a demo"
type: policy
status: proposed
created: 2026-12-28
updated: 2026-12-28
---

# P16. Everything is a demo

Proposed 2026-12-28 (Paramaribo, UTC-3) by Albert Running. P15 is reserved for
batteries included ([QIM-57](https://linear.app/qimono-workspace/issue/QIM-57)).

**Everything is a demo.** It is our motto, the way "all is number" was the motto
of the Pythagoreans. Whatever we build, someone can see it work.

## The rule

1. **Every piece of work can be shown.** A feature, a proof, a policy, a trading
   rule: each has something a stranger can watch or run in about 30 seconds.
2. **The demo is part of the work, not a show after it.** No demo, not done.
3. **On a real screen.** Phone, watch, TV or terminal ([P8](P8-non-web-first.md)).
   Agents count as an audience: an MCP call that answers is a demo.
4. **A demo is true.** It shows what works today. Anything simulated, recorded or
   planned says so on the screen.

## What it does not mean

"Demo" says it can be shown, not that it is a toy. Two places need extra care:

- **Security (FIDI):** a demo never replaces the check. The tamper test *is* the
  demo: change one byte and watch it fail.
- **Money (BORSO):** demos run on paper trades or past data, never on a live
  account.

## In practice

| Work | Its demo |
|---|---|
| FeMoco on the TV | press left on the remote, and the watch shows the next atom |
| FIDI | change one byte, and the build stops |
| The arena | send a list of moves, get a score |
| THE-PORKETO | replay one past trade, from signal to result |
| FUNDAMENTO | ask the wiki a question and get the answer in one read |

## Related

- [P8. Anti-web](P8-non-web-first.md): which screens count.
- [P14. MCP out of the box](P14-mcp-out-of-the-box.md): `summarize_this_project` is the first demo of every group.
- [Quantum-benchmarked](../concepts/quantum-benchmarked.md): why a demo must be true.
- [The tipping point](../strategy/tipping-point.md): the 30-second wow.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P16-everything-is-a-demo.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P16-everything-is-a-demo.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
