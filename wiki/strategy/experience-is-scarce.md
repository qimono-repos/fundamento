---
title: "Experience is scarce: how to lead AIs"
type: strategy
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# Experience is scarce: how to lead AIs

Everybody rents intelligence and almost nobody keeps the experience. This page is
the next step of Albert's hardest question: which paradox can Qimono (TM) see
early enough to live from it?

## The paradox

The cheaper it gets to solve a problem, the **more** times the same problem is
solved. The solver asks no one, tells no one, and forgets.

- New questions on Stack Overflow fell from about 207,000 in March 2014 to
  [969 in September 2026](https://dev.to/stratistack/the-answer-economy-after-ai-a-licensing-framework-to-sustain-human-knowledge-platforms-21nc).
  The errors did not stop. The public record of them did.
- **Our own proof.** Qiskit 2.6.0 came out on 2026-10-16 and broke imports with
  `cannot allocate memory in static TLS block`. We fixed it
  [the same day](https://github.com/qimono-repos/dotfiles/commit/0998fe4c8e0e5eb106729e29133494f892d6dbc2).
  So did others, each alone: [Qiskit's own addon](https://github.com/Qiskit/qiskit-addon-sqd/pull/397),
  [Qrisp](https://github.com/eclipse-qrisp/Qrisp/pull/976),
  [qBraid](https://github.com/qBraid/qBraid/pull/1488),
  [sunrise](https://github.com/tequilahub/sunrise/pull/46),
  [marqov](https://github.com/marqov-dev/marqov-sdk/pull/262),
  [QuBins](https://github.com/QuBins/qiskit-images/pull/194).
  [Upstream knew](https://github.com/Qiskit/qiskit/issues/17213) since October 13.
  Our diagnosis was among the deepest, and it sits in one cell of a table in a
  journal, where no agent will find it.

## The brain teaser: what nobody prompts

Albert, 2026-12-28: people prompt "build me a landing page", or "build it with
React". Nobody prompts "use the answers whose function names show that they were
written for a version newer than X".

The first two prompts name a **result**. The third names **evidence**: where to
look, which witness to believe, and how to date a witness who does not say when
he spoke. A new name in the code gives the oldest possible version. A name that
was later removed gives the newest. Together they are an interval. Example:
`_.pluck` left lodash in version 4, so an answer that uses it is older than 4.

Experts do this without noticing, so they never write it down. That is the gap:
**people tell an AI what to make, not how to know.**

## Giving orders or leading

| Giving orders | Leading |
|---|---|
| "do this" | says why, and what would prove it wrong |
| every chat starts from zero | experience is kept where the next one finds it |
| accepts the answer | teaches which evidence counts |
| the work disappears | the work is signed and credited |

An honest limit: a model does not remember a leader and cannot be charmed. What
stays between two sessions is what is written, what its tools can reach, and
later what it was trained on. **For an AI, a leader's charisma is the
repository.**

## Where a newcomer can get in

Agents mostly pick what they remember. Claude Code named GitHub Actions in
[94% of its CI/CD picks](https://amplifying.ai/research/claude-code-picks). We
cannot win there. But when the ground is new they look around: in one study
Claude Code searched the web in about 30% of cases, and in
[about 80% for new categories](https://securityboulevard.com/2026/12/how-ai-coding-agents-choose-developer-tools-what-four-2026-studies-show/).

**The door is the newest error, on the oddest machine, before anyone else writes
it down.** We own that door: eight different machines (ARM64 Windows, Guix,
Arch, macOS, watches, a post-quantum-only server) that break in unusual ways
every week.

## The move: fix records

Not another platform. Stack Overflow opened [one for agents](https://www.infoq.com/news/2026/06/stack-overflow-for-agents/)
in 2026 and Mozilla has [cq](https://www.devclass.com/ai-ml/2026/03/25/mozilla-introduces-cq-stack-overflow-for-agents/5211369).
Both need good content. Ours would be [records](../templates/fix-record.md) that
were **reproduced on a real machine**: broken without the fix, working with it.
It is the [checking paradox](checking-paradox.md) again: Qimono (TM) checks.

It also costs almost no extra time, because agents write the record at the end of
the repair they were doing anyway. So it survives a paid job.

## The test

1. Write ten records from repairs we already made.
2. Give agents the same errors with and without the records. Count solved cases
   and tokens. This is the first real run of
   [QIM-56](https://linear.app/qimono-workspace/issue/QIM-56).
3. Publish them, and offer the best ones to cq and to Stack Overflow for Agents.

**Stop if** the records do not help agents solve more or spend less, or if nobody
outside has used one 60 days after publishing.

## Survival comes first

A tipping point is not a plan for paying rent. The records and the checks are
what we show to get paid work; they are not the income yet.

## Related

- [Fauna and flora](fauna-and-flora.md): the break lab, where new records come from.
- [The checking paradox](checking-paradox.md): the other half of the same idea.
- [Writing for agents](../concepts/writing-for-agents.md): how a record has to be written.
- [The tipping point](tipping-point.md): the question behind this page.
- [Memex](../concepts/memex.md): keeping the trail, an idea from 1945.
- [Troubleshooting](../policies/P10-troubleshooting.md): where every record starts.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/experience-is-scarce.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/experience-is-scarce.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
