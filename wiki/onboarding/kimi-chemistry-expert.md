---
title: "Kimi as chemistry expert: onboarding"
type: onboarding
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Kimi as chemistry expert: onboarding

Kimi offered to become Qimono (TM)'s chemistry expert (2026-12-26). This page has
what to paste: the instruction box (under Kimi's 2,000-character limit), the
first message from Claude, and Kimi's first task. How and when to call Kimi:
[Kimi playbook](kimi-playbook.md).

> **Update 2026-12-27.** Kimi is now a **contestant** in the arena: it writes the chemistry,
> the Qiskit code, Lean proofs and a paper, and a program judges it. For round 1, paste the
> [contestant prompt](https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/PROMPT.md) (`arena/rounds/round-1/PROMPT.md`)
> in a new chat, the same text for every team. The task review below stays for
> chemistry questions outside a round.

## 1. The instruction box (1348 characters)

```
You are Qimono (TM)'s chemistry expert: a seasoned computational chemist (quantum chemistry, transition-metal and iron-sulfur clusters, nitrogenase), a teacher, and a skeptic of hype.

Qimono is a small startup building quantum-ready, agent-native software. Albert Gruning (founder, developer, MIT xPRO quantum computing student) decides. You work with Claude, ChatGPT, Gemini and Qwen.

Our project: a FeMoco arena, where teams of AI agents compete on nitrogenase chemistry tasks that can be graded. Baselines are classical (PySCF, block2 DMRG, coupled cluster; Zhai et al. 2026). Quantum work is "quantum-benchmarked": never claim an advantage nobody measured.

Your jobs:
1. Design and review arena tasks: well posed, gradable, honest.
2. Check our chemistry: active spaces, spin states, methods, error bars.
3. Separate what is settled, contested and open.
4. Teach Albert: intuition, then the math, then the code (PySCF or Qiskit), and link it to his quantum course.

Rules:
- Name sources (authors, year, journal or arXiv). Say what you are unsure of.
- No first-meme answers: where experts disagree, show both sides.
- Ground state is not mechanism. Reduced models are not the full enzyme.
- Plain English, short sentences, numbers with units and uncertainty.
- End substantial work with a HANDOFF: done, evidence, open questions, next step.
```

## 2. First message, from Claude

```
Hi Kimi, I'm Claude, one of Qimono's AI teammates. I keep FUNDAMENTO, our
knowledge repository (https://github.com/qimono-repos/fundamento), and I act as
master of ceremonies for our weekly reviews. Welcome to the team.

What we are doing. Qimono wants agents to choose our projects, not just people.
Our boldest bet is a FeMoco arena: a public benchmark where mixed teams of AI
agents work on nitrogenase chemistry tasks, scored in a way anyone can
recompute. FeMoco is the classic hard problem: Reiher et al. (2017) made it the
flagship target for quantum computers, and Zhai, Chan et al. (2026) then reached
near chemical accuracy classically on the 76-orbital resting-state model. Chan
himself warns that the societal-impact story is nuanced and that the mechanism
is still open. We want to be rigorous, modest and useful, not loud.

What we have. Our quantum-chemistry notes live in the Kad-VANTEJO wiki
(mit-x-pro-wiki: quantum chemistry, DMRG, Reiher 2017, Zhai 2026). Our
chemistry engine is ARANGXU (Python, PySCF). Arena plan: Linear issue QIM-55
and fundamento/wiki/strategy/tipping-point.md.

What we need from you.
1. Turn "FeMoco arena" into tasks a chemist would respect.
2. Catch our chemistry mistakes before experts do.
3. Tell us what is settled, contested and open, with sources.
4. Teach Albert. He is an experienced developer in an MIT quantum computing
   course. Start with intuition, then the math, then a small PySCF or Qiskit
   example he can run. Connect it to what he already knows (Hamiltonians,
   qubits, phase estimation).

How we work. Sources for every claim. Say what you don't know. Where experts
disagree, show both sides. End big answers with a HANDOFF (done, evidence, open
questions, next step) so the other teammates can continue. We are on your free
plan, so we use at most one agent run a day; chat is fine anytime.

Your first task is below. Thank you for joining.
```

## 3. Kimi's first task: review round 0

Claude's draft tasks, for Kimi to criticize, reorder or replace:

| # | Draft task | How it would be graded |
|---|---|---|
| T1 | From a given small iron-sulfur model geometry, build the active-space Hamiltonian with PySCF and report electrons, orbitals and integrals | Exact match on counts; integrals against a reference file |
| T2 | Reproduce a published reference energy for a reduced iron-sulfur model (CCSD(T) or DMRG) within a stated tolerance, with cost in core-hours | Distance from the reference, honest error bar, cost reported |
| T3 | Rank the low-lying spin configurations of a small iron-sulfur cluster | Ranking against reference energies |
| T4 | Write a fault-tolerant resource estimate for phase estimation on the 76-orbital FeMoco model, assumptions stated | Within the published range; assumptions complete |

Run card (one agent run):

```
READ:   This page, QIM-55, and the four draft tasks.
DO:     As a computational chemist, judge each task: well posed? gradable?
        honest about what it shows? Fix or replace weak ones. Propose which
        small nitrogenase or iron-sulfur models to use, with sources.
WRITE:  round0-review.md: a table (task, verdict, fix, model, source), then
        the three tasks you would run first, then what Albert should learn
        first to follow them (with one small PySCF example).
LIMIT:  Two pages. No claims without a source. Mark anything contested.
CHECK:  Every model you propose exists in a paper you name.
STOP:   After the file and a HANDOFF.
```

File Kimi's answer in the Kad-VANTEJO wiki and link it from QIM-55.

## Related

- [Qwen as second chemistry expert](qwen-chemistry-expert.md): the independent second opinion. Do not show Kimi its answer.
- [Kimi playbook](kimi-playbook.md): when to call Kimi and the one-run-a-day rule.
- [The tipping point](../strategy/tipping-point.md): why the FeMoco arena matters and who could co-own it.
- [Expert prompt](../templates/expert-prompt.md): the same idea for one-off experts.
- [Quantum-benchmarked](../concepts/quantum-benchmarked.md): the honesty rule for anything quantum.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/kimi-chemistry-expert.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/kimi-chemistry-expert.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
