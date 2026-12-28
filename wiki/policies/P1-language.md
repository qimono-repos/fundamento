---
title: "P1. Language"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-28
---

# P1. Language

Adopted 2026-12-09 (Paramaribo, UTC-3).

- **Rule A:** everything that can be written in a language other than Python
  should be written in a language other than Python.
- **Rule B:** everything that can be written in Lisp should be written in Lisp.

Rule B implies rule A wherever a Lisp can do the job, so together they mean:
**Lisp by default, Python only where Lisp cannot reasonably go, other languages
only where a platform demands them.**

These rules are directions and goals, not barriers. They say which way
Qimono (TM) leans when choosing a language; the use cases below record which
direction each project took and why.

## How to apply it

"Can be written" means "can be written without rebuilding an ecosystem that
only exists somewhere else".

1. **Default: Clojure.** The most complete Lisp for building applications
   today. Its dialects follow the platform: Clojure (JVM), ClojureDart
   (Flutter: mobile and watches), ClojureScript (web).
2. **Other Lisps where they are the platform's own:** Guile where Guix is the
   platform (channels, packages, Guix-native tools: it builds from source in
   the Qimono (TM) Guix channel with no extra toolchain), Emacs Lisp (the
   editor), Hy (a Lisp, it calls Python libraries directly).
3. **A non-Lisp language, with a written reason**, one of:
   - the ecosystem exists only there (Qiskit, PyTorch, PySCF and OpenFermion,
     mature NumPy and SciPy numerics);
   - the platform mandates it (Swift on iOS, Kotlin on Android);
   - a speed-critical core (C or Rust);
   - a mathematical claim that must be proved ([Lean](../concepts/lean.md)). No Lisp we use
     has a library like Mathlib.
4. Write the reason as one line in the project README, for example
   "Python because NumPy and SciPy numerics".

## Use cases on record

| Project | Language | Reason |
|---|---|---|
| ARANGXU engine (in FIDI) | Python | NumPy and SciPy numerics (FIDI `wiki/plan.md`, D4) |
| ARANGXU fixture generator | Python | PySCF and OpenFermion exist only in Python |
| FIDI `rust/pq-probe`, `rust/zumi-core` | Rust | memory-safe TLS client for untrusted servers; post-quantum-only rustls provider, shared by ZUMI through UniFFI (FIDI `wiki/proposals/rust-sim-core.md`, `specs/zumi/ZUMI-003-pq-transport.md`) |
| dotfiles `rust/card-check`, `rust/git-pq-check` | Rust | raw disk writes without `unsafe`; one check for Linux, macOS and Windows; both print EDN for Babashka ([dotfiles](https://github.com/qimono-repos/dotfiles/pull/4)) |
| ZUMI (in FIDI) `android/` | ClojureDart (Lisp, clause 1); Kotlin only inside Flutter plugins | Lisp route for Android and Wear OS through Flutter: Tiles and complications (`wear_os_tiles`), haptic primitives (`haptic_kit`) and the watch UI (`wear_plus`) are reachable from Dart, so from ClojureDart; their Kotlin is plugin code, not ours. To be confirmed by a spike on the Galaxy Watch 5 (FIDI `specs/zumi/`) |
| FIDI MCP server (`guile/fidi/mcp.scm`) | Guile Scheme (Lisp) | lives in Guix; JSON-RPC messages map onto association lists ([MCP](../concepts/mcp.md), [P14](P14-mcp-out-of-the-box.md)) |
| FUNDAMENTO `tools/wiki-rank.bb` | Clojure via Babashka (Lisp, clause 1) | a small script that starts fast and needs no build ([wiki rank](../concepts/wiki-rank.md)) |
| Arena `arena/lean` (in Kad-VANTEJO) | Lean 4 | proofs behind error bars, checked by a compiler ([Lean](../concepts/lean.md)) |

## The canon

What Albert Gruning reaches for first (his list, 2026-12-27). Languages, libraries and
frameworks on one shelf, on purpose: the question is "what do we know well", not "what kind
of thing is it".

| Tool | What it is | Where it goes |
|---|---|---|
| Lisp | language family | everything, by default (rule B) |
| Rust | language | speed-critical or memory-safe cores |
| Kotlin | language | Android, when the platform demands it |
| Q# | language | quantum programs, next to Qiskit |
| Qiskit | Python library | quantum circuits and IBM hardware |
| React Native | framework | mobile. New apps start in ClojureDart, so say why in the README |
| Ansible | automation tool | setting up our own machines. First use still to come |
| Lean | language and proof assistant | mathematics that must be right |

The canon says what we are good at. The rules above still decide what a new project uses.

## Decided questions

- Hy counts as a Lisp under rule B (decided 2026-12-15).
- The default is Clojure, not Guile; Guile stays the language of Guix itself
  (decided 2026-12-15).

## Open questions

- Do existing projects (PROXORA, TORCXO, RAKONTU) migrate, or does the rule
  apply to new work only?

## Related

- [Lean](../concepts/lean.md): what a proof covers, and what it does not.
- [P8. Anti-web](P8-non-web-first.md): the platform often decides which Lisp.
- [Where things live](../knowledge-transfer/where-things-live.md): the projects named above.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P1-language.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P1-language.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
