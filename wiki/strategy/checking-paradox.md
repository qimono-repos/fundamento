---
title: "The checking paradox: our Jevons bet"
type: strategy
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# The checking paradox: our Jevons bet

The cheaper it gets to produce an answer, the more it is worth to know whether
the answer is right. This page asks what history says about startups that see
such a paradox early, and what Qimono (TM) can do with it.

## The question

Albert Running, 2026-12-28: some people suffered the Jevons paradox and others
noticed it. We want to be the ones who discover the paradox and profit from it.

**Jevons, 1865:** engines that needed less coal did not save coal. They made
steam worth using in more places, and Britain burned more. When something gets
cheap, look for what gets scarce next to it.

## Three times somebody noticed

| Case | What got cheap | What got scarce | Who gained, and how |
|---|---|---|---|
| Boulton and Watt, 1770s | pumping water with less coal | a number both sides accept for the coal saved | They charged [one third of the fuel saved](https://goobi.tib.eu/viewer/!fulltext/1029262349/40) against the old engine. It paid well, and Cornish miners [grew hostile](https://access.archive-ouverte.unige.ch/access/metadata/3e97fb2f-5b16-4d03-86bf-878289817a6c/download) |
| [Lean's Engine Reporter](https://en.wikipedia.org/wiki/Lean%27s_Engine_Reporter), 1810 | engine designs | knowing which engine was really best | A monthly public table, with the counter in a locked box. Efficiency went from about 20 to 90 million by 1840, and it was published until 1904 |
| [Underwriters Laboratories](https://ul.org/timeline), 1894 | electric light and wiring | knowing which device will not burn the house | A young engineer, two employees and 350 dollars of equipment, backed by fire insurers. Its mark became a condition of trust |

Lean's Reporter is our arena, two centuries early: same rules for everyone, a
sealed meter, public results. It is even called Lean, like the
[proof checker](../concepts/lean.md) we already use.

## The same shape today

- **Cheap:** answers, code, papers and pull requests written by models.
- **Scarce:** checking them. In a 2026 survey, [96% of developers](https://www.sonarsource.com/state-of-code-developer-survey-report.pdf)
  did not fully trust AI-written code, and the report calls verification the new
  bottleneck.
- **Even the exams are gamed.** One audit found [cheating by the test harness](https://arxiv.org/pdf/2604.11806)
  behind all the top entries of two well-known agent benchmarks.

**Our bet: be the locked box.** Not the best model, not the most code: the place
where a claim can be checked by anyone, and the check cannot be forged.

We did not see it, but we were already building it: FIDI means *to trust* and
checks who signed; the arena checks whether an answer is right; Lean checks a
proof; [quantum-benchmarked](../concepts/quantum-benchmarked.md) refuses claims
nobody measured. One sentence covers them all: **Qimono (TM) checks.**

## Opportunities, best first

1. **Signed score cards for agents.** An arena result anyone can recompute,
   signed with ML-DSA ([QIM-61](https://linear.app/qimono-workspace/issue/QIM-61)).
   It joins the arena and FIDI into one product.
2. **Tasks with an exact answer.** Small chemistry has one, computed in under a
   second. Most benchmarks ask a model to judge a model; ours asks physics.
3. **A checking service through MCP.** An agent sends a claim and gets yes, no or
   "cannot tell", with reasons, and no signup.
4. **Paid checking, later.** Charge for the check, never for the verdict.

## Why this may be wrong

- **It is a hypothesis.** A 2026 paper on [cheap machine evaluation](https://arxiv.org/pdf/2610.01231)
  says so, and expects the scarce parts to be good criteria, evidence and
  independence, not the number of checks.
- **Jevons is wobbling in AI itself.** Since late July 2026 token use rose 89%
  while spending [stayed flat](https://techcrunch.com/2026/12/09/ais-jevons-paradox-may-be-losing-steam/).
  So do not bet on volume alone.
- **We are not alone.** Gray Swan and others already measure how often agents
  cheat. Our corner is exact science plus signatures that survive Q-day.
- **The checker must be boring and fair.** Boulton and Watt measured their own
  savings and made enemies. Lean measured other people's engines and lasted
  94 years.

## How we will know

- **Good sign:** an agent or a person we never contacted sends an entry, or
  quotes one of our score cards.
- **Bad sign:** by the end of March 2027, only teams that Albert pasted a prompt
  into have entered. Then the bet, or the way we offer it, is wrong.

## What GPT-2 and the waitlist teach

- OpenAI held back the largest GPT-2 in 2019 and [the press overreacted](https://spectrum.ieee.org/for-centuries-people-dreamed-of-a-machine-that-can-produce-language-then-openai-made-one).
  Attention came from a door that stayed closed. Ours is real: sealed molecules
  with a published fingerprint. Announce the seal and the opening date.
- GPT-3 spread because the few people let in [posted demos](https://www.digitaltrends.com/cool-tech/gpt-3-ai-revolution/).
  Invite a few builders and make the result easy to show.
- Never fake danger or scarcity. A startup that sells checking has only its word.

## Related

- [Experience is scarce](experience-is-scarce.md): the next step, how to lead AIs and what to collect.
- [The tipping point](tipping-point.md): the wider question this page answers a part of.
- [Quantum-benchmarked](../concepts/quantum-benchmarked.md): the habit of claiming only what we measured.
- [Lean](../concepts/lean.md): proofs a machine checks.
- [Arena roster](../onboarding/arena-roster.md): who competes, who judges.
- [The Q-day game](../policies/P2-q-day-game.md): "TLS for privacy, ML-DSA for truth".

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/checking-paradox.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/checking-paradox.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
