---
title: "P18. Draw the circuit"
type: policy
status: adopted
created: 2026-12-28
updated: 2026-12-28
---

# P18. Draw the circuit

Decided by Albert Gruning, 2026-12-28 (Paramaribo, UTC-3). In force when merged.

**A function that builds or changes a quantum circuit draws that circuit in plain ASCII
in its documentation comment.** It applies in every Qimono (TM) project and in every
language with documentation comments. The table below says where to write it in each one.

Ugly is fine. A person must see what the function does at a glance, without running it.

## The alphabet

| Draw | Means |
|---|---|
| `q0: ---` | one row for each qubit, q0 on top, time from left to right |
| `[X]` `[H]` `[RZ(t)]` | a gate, with its parameter |
| `o` over `(+)` | CNOT: control over target, joined by <code>&#124;</code> |
| `[M]` | measurement |
| `[pair]` | a circuit drawn in another function, by its name |

## Python

```python
def quantum_pair():
    """Two spins that always disagree: (|01> - |10>) / sqrt(2), up to a global sign.

    q0: ---[X]---[H]---o---
                       |
    q1: ---[X]--------(+)--
    """
```

## TypeScript

```typescript
/**
 * One up, one down, and nothing shared between them.
 *
 * ```text
 * q0: ---[X]---
 * q1: ---------
 * ```
 */
function ordinaryPair(): Circuit {
```

## Rust

````rust
/// Prepares two spins that always disagree: (|01> - |10>) / sqrt(2).
///
/// ```text
/// q0: ---[X]---[H]---o---
///                    |
/// q1: ---[X]--------(+)--
/// ```
pub fn quantum_pair() -> State {
````

Never forget the word `text`: `cargo test` compiles a block without a language as Rust,
and the drawing fails the build (seen with cargo 1.100.1, 2026-12-28).

## Where to write it in each language

| Language | Documentation comment | Put the drawing in |
|---|---|---|
| Python | docstring, `"""` | the text, indented |
| TypeScript, JavaScript | `/** */` | a `text` fence |
| Rust | `///`, and `//!` for a module | a `text` fence, always |
| Kotlin | KDoc, `/** */` | a `text` fence |
| C# | `/// <summary>` | `<code>` inside `<remarks>` |
| Q# | `///` | a `text` fence |
| Clojure, ClojureDart | the docstring, between the name and the arguments | the text, indented |

## Rules

1. **Circuit and drawing change in the same commit.** A wrong drawing is worse than none.
2. **Compare it with the tool.** In Qiskit, `print(qc.draw("text"))` shows the real circuit.
3. **ASCII only**, no box characters: it survives any font, terminal and small screen.
4. **Big circuits:** draw one block and say how often it repeats, for example `x 12 layers`.
5. **A circuit that depends on an argument:** draw each case, or the smallest one and say so.
6. A test that builds a circuit for one line needs no drawing.

## Why

- A person reads a circuit as a picture. `qc.cx(0, 1)` has to be decoded first.
- The drawing sits where the editor shows it, on hover, in the generated docs and in a review.
- An agent reads the same comment and can compare the drawing with the code.

First used in [FIDI's Iron Pair](https://github.com/qimono-repos/fidi/blob/trunk/lab/iron-pair/iron_pair.py).
Existing code gets its drawings when somebody touches the function.

## Related

- [P6](P6-writing-teamwork.md): how we write.
- [P1](P1-language.md): which language a project uses.
- [Teaching mode](../concepts/teaching-mode.md): the same idea, for people who are learning.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P18-draw-the-circuit.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P18-draw-the-circuit.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
