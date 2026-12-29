---
title: "Rust documentation that runs"
type: concept
status: living
created: 2026-12-28
updated: 2026-12-28
---

# Rust documentation that runs

In Rust, documentation is Markdown and its code examples are tests. An example that goes
stale fails the build, so readers, people and agents, can trust it.

## The shape of a good comment

1. One sentence that says what the item does.
2. Why somebody would use it, or the trap to avoid.
3. `# Examples`: code that `cargo test` runs.
4. `# Errors`: which error, and when. For every function that returns `Result`.
5. `# Panics` and `# Safety`, when there is something to say.

## What the fence decides

| Fence | What happens |
|---|---|
| none | compiled and run |
| `no_run` | compiled only, for code that needs the network or hardware |
| `text` | shown as it is. Every ASCII drawing needs it ([P18](../policies/P18-draw-the-circuit.md)) |

## Let the machine keep it

- `#![warn(missing_docs)]` finds public items without documentation.
- In CI, `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` fails on those and on broken links.

## A pretend device beats a mock of every call

Hide the hardware behind a small trait and write a simulated one. In `card-check` the
pretend card can lie about its size in two ways, so the test covers a counterfeit card that
nobody here owns. The same pretend card serves the tests, the example in the documentation
and the `--demo` that a person can run with no hardware.

## Where we use it

- [FIDI, `pq-probe`](https://github.com/qimono-repos/fidi/pull/49): 17 undocumented items to none.
- [dotfiles, `card-check` and `git-pq-check`](https://github.com/qimono-repos/dotfiles/pull/4).

On 2026-12-28 these were the only two repositories with Rust, among the active ones we looked at.

## Related

- [P1](../policies/P1-language.md): when Rust is the right language.
- [Writing for agents](writing-for-agents.md): the same reader, in prose.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/rust-docs-that-run.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/rust-docs-that-run.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
