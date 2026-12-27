---
title: "Lean"
type: concept
status: living
created: 2026-12-27
updated: 2026-12-27
---

# Lean

[Lean](https://lean-lang.org) is a programming language in which a theorem is a type and a
proof is a program: if it compiles, the proof is right. At Qimono (TM), serious mathematics
written with AI comes with Lean code, or says plainly that it does not.

## Why now

A model can write a proof that reads well and is wrong. A person needs days to find the gap;
Lean needs minutes. Autumn 2026 showed both sides of that:

| Story | What happened | Lesson |
|---|---|---|
| Riemann hypothesis | A Lean proof was released on 20 November. A day later the Lean FRO and the Mathlib Initiative [certified](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) the statement and the proof, after independent rebuilds and several checkers | Trust moved from the author to a check that anyone can repeat |
| "Galactic" lattice algorithms | Anthropic published four papers with Lean code on 30 November: a quantum attack on some module-lattice problems, [far from practical against ML-KEM and ML-DSA](https://www.datacamp.com/blog/anthropic-post-quantum-cryptography-breakthrough) | Lean proves the theorem. How much it matters is a separate question |
| Factoring, the problem behind RSA | Google's Cogentic claimed a proven speed limit on 25 November, with a constant of 105 where the practical method has 1.92. Its Lean code [was not public on 3 December](https://postquantum.com/security-pqc/cogentic-factoring-proof/) | "We have a Lean proof" counts when others can compile it |

*Galactic* means faster only for inputs so large that nobody will ever use it. None of these
results breaks RSA-2048 or today's post-quantum standards, so [our reasons for post-quantum
work](harvest-now-decrypt-later.md) stay the same.

## What Lean does not tell you

1. **Whether the statement says what the paper says.** A true theorem about the wrong thing
   compiles too ([arXiv 2610.08144](https://arxiv.org/abs/2610.08144) discusses this for
   Navier-Stokes). A person reads the statement.
2. **Whether the assumptions hold in the world.** Lean can prove an error bar formula. It
   cannot know if your molecule fulfils its conditions.
3. **Whether it was finished.** `sorry` compiles with a warning, and `axiom` assumes anything.
   Ask with `#print axioms`: only `propext`, `Classical.choice` and `Quot.sound` are normal.

So a paper sorts its claims in three: **proved** (Lean), **measured** (we ran it), and
**believed** (a source or a judgment, named).

## How we use it

- For claims that carry a decision: error bars, bounds, security arguments. Not for
  everything: a test is often cheaper.
- First use: the [arena](https://github.com/qimono-repos/kadvantejo/tree/trunk/arena/lean),
  where every team proves two bounds and one theorem of its own.
- Quantum computing in Lean exists too:
  [Lean-QuantumAlg](https://arxiv.org/abs/2610.30216) and
  [Shor's algorithm](https://arxiv.org/abs/2607.14082). We have not tried them yet.

## Smallest example

```lean
theorem twice_is_even (n : Nat) : ∃ k, n + n = 2 * k :=
  ⟨n, by omega⟩
```

The first line is the claim. `⟨n, …⟩` hands over the `k`, and `omega` does the arithmetic.
Try it at [live.lean-lang.org](https://live.lean-lang.org), then change `2` to `3` and watch
it refuse.

## Related

- [P1. Language](../policies/P1-language.md): where Lean stands next to Lisp, and why it is an exception.
- [Quantum-benchmarked](quantum-benchmarked.md): the same honesty for speed claims, where the check is a measurement.
- [Harvest now, decrypt later](harvest-now-decrypt-later.md): the cryptography that those "galactic" papers are about.
- [Arena roster](../onboarding/arena-roster.md): the teams that must write it.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/lean.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/lean.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
