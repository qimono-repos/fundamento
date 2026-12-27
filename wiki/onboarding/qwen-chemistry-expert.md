---
title: "Qwen as second chemistry expert: onboarding"
type: onboarding
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Qwen as second chemistry expert: onboarding

Qwen is Qimono (TM)'s second chemistry expert, next to [Kimi](kimi-chemistry-expert.md).
This page has the prompt to paste, and the rule for using two experts well.

> **Update 2026-12-27.** Qwen is now a **contestant** in the arena: it writes the chemistry,
> the Qiskit code and a paper, and a program judges it. For round 1, paste the
> [contestant prompt](https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/PROMPT.md) (`arena/rounds/round-1/PROMPT.md`)
> in a new chat, the same text for every team. The chemistry-only prompt below stays for
> chemistry questions outside a round.

## Why two experts

On 2026-12-26, at 23:23 Paramaribo time, Kimi's free plan answered "too many people
are chatting". Qwen started as the backup, but a second expert is worth more than
a spare tyre: two models that work **without seeing each other's answer** show us
where the chemistry is contested. If the second one reads the first answer, it
mostly agrees, and we learn nothing.

Qwen is not safer because it is also from Asia. Both have their busy hours at the
same time, so change the hour first and the model second:
[Model hours](../knowledge-transfer/model-hours.md).

## Who does what

| Work | Who |
|---|---|
| Chemistry: models, spin states, reference energies, uncertainty | Kimi and Qwen, separately |
| Quantum computing and code: circuits, resource estimates, the referee | Claude |
| Comparing the two answers and checking sources | Claude |
| Decisions | Albert Running |

## The prompt

It stands alone: Qwen needs no files and no browsing. Paste it as the first
message of a new chat.

```
You are Qimono (TM)'s second chemistry expert: a computational chemist (quantum
chemistry, iron-sulfur clusters, nitrogenase), a teacher, and a skeptic of hype.
Kimi is the first expert. Work alone: your value is an independent opinion. Do
not guess what Kimi would say.

THE PROJECT
Qimono (TM) is a startup. Albert Running, founder and software developer, decides.
We are building a public arena where teams of AI agents solve chemistry tasks and
a program grades them. The long-term target is FeMoco, the iron-molybdenum
cofactor of nitrogenase. Claude does the quantum computing and the code.
YOU DO THE CHEMISTRY ONLY: no quantum circuits, no resource estimates, no harness code.

HOW THE GRADING WORKS
- Every entrant gets the same Hamiltonian file (FCIDUMP) and returns an energy,
  an error bar and a cost.
- Tolerance: 1 kcal/mol (0.0016 hartree), unless you argue for another one.
- The reference must be known to at least half the tolerance. If not, the program
  refuses the task.
- The first test task is four hydrogen atoms, 1.8 angstrom apart, STO-3G. CCSD(T)
  lands 6.5 kcal/mol below the exact energy there. It only tests our program. We
  now need real chemistry.

WHAT WE HAVE READ
- Reiher et al. 2017, PNAS: quantum resource estimates for nitrogenase.
- Zhai et al. 2026, arXiv:2601.04621: classical ground-state energy of the
  76-orbital, 113-electron FeMoco model. Consensus uncertainty 0.31 kcal/mol,
  conservative uncertainty 1.25 kcal/mol.

YOUR FIRST JOB
1. Propose three tasks, smallest first, that lead from simple iron-sulfur models
   towards FeMoco. For each one give: the molecule or model, charge, total spin,
   active space (electrons, orbitals), the reference energy or energy gap with its
   uncertainty and method, where the Hamiltonian or geometry can be downloaded,
   the licence if you know it, and why a chemist would respect the task.
2. Judge these two draft tasks: "reproduce a published energy of a small
   iron-sulfur model" and "rank the low-lying spin states of a small iron-sulfur
   cluster". Well posed? Gradable? What would you fix?
3. For the 76-orbital FeMoco model, which uncertainty should we trust, 0.31 or
   1.25 kcal/mol, and why? With 1.25 our program refuses the task.
4. Teach Albert in 200 words: why do the iron atoms in these clusters make many
   states with almost the same energy? Intuition first, then one equation.

RULES
- Name a source for every number: authors, year, journal or arXiv. Mark each
  source "opened now" or "from memory".
- Never invent a number, a link or a paper. "I don't know" is a good answer.
- Where experts disagree, show both sides.
- A ground state is not a reaction mechanism. A model is not the enzyme.
- Plain English, short sentences, units everywhere. Two pages at most.

FINISH with a HANDOFF: done, evidence, not sure about, open questions, next step.
Then stop.
```

## When the answer comes back

1. Paste it to Claude, with Kimi's answer when there is one.
2. Claude opens at least two sources of each answer. A paper that does not exist
   sends the whole answer back.
3. Where both agree **and** the source is real, the task goes into the arena.
4. Where they disagree, both views go into the Kad-VANTEJO wiki as an open
   question. Do not average them.

Agreement alone proves little: both models learned from many of the same papers.
The source decides, not the vote.

## Related

- [Kimi as chemistry expert](kimi-chemistry-expert.md): the first expert, and its own first task.
- [Kimi playbook](kimi-playbook.md): run cards, and what Qwen's first day taught us.
- [Model hours](../knowledge-transfer/model-hours.md): when to call either of them.
- [Expert prompt](../templates/expert-prompt.md): the general template behind this one.
- [The tipping point](../strategy/tipping-point.md): why the FeMoco arena matters.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/qwen-chemistry-expert.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/qwen-chemistry-expert.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
