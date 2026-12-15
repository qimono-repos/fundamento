# P1. Language

Adopted 2026-12-09 (Paramaribo, UTC-3).

- **Rule A:** everything that can be written in a language other than Python
  should be written in a language other than Python.
- **Rule B:** everything that can be written in Lisp should be written in Lisp.

Rule B implies rule A wherever a Lisp can do the job, so together they mean:
**Lisp by default, Python only where Lisp cannot reasonably go, other languages
only where a platform demands them.**

## How to apply it

"Can be written" means "can be written without rebuilding an ecosystem that
only exists somewhere else".

1. **Default: Guile.** It is Guix's own language, so it builds from source in
   the Qimono (TM) Guix channel with no extra toolchain.
2. **Other Lisps when the platform needs them:** Clojure (JVM), ClojureDart
   (Flutter mobile), Emacs Lisp (the editor), Hy (a Lisp that calls Python
   libraries directly).
3. **A non-Lisp language only with a written reason**, one of:
   - the ecosystem exists only there (Qiskit, PyTorch, PySCF and OpenFermion,
     mature NumPy and SciPy numerics);
   - the platform mandates it (Swift on iOS, Kotlin on Android);
   - a speed-critical core (C or Rust).
4. Write the reason as one line in the project README, for example
   "Python because NumPy and SciPy numerics".

## Exceptions on record

| Project | Language | Reason |
|---|---|---|
| ARANGXU engine (in FIDI) | Python | NumPy and SciPy numerics (FIDI `docs/plan.md`, D4) |
| ARANGXU fixture generator | Python | PySCF and OpenFermion exist only in Python |
| FIDI `rust/pq-probe` | Rust | memory-safe TLS client for untrusted servers; post-quantum-only rustls provider (FIDI `docs/proposals/rust-sim-core.md`) |
| ZUMI (in FIDI) `android/` | Kotlin | platform mandates it: Wear OS Tiles, haptic primitives, foreground services (FIDI `specs/zumi/`, D-ZUMI-2) |
| ZUMI (in FIDI) `apple/` | Swift | platform mandates it: watchOS apps ship inside an iPhone app (FIDI `specs/zumi/ZUMI-008-apple.md`) |
| ZUMI (in FIDI) `rust/zumi-core` | Rust | the same post-quantum-only rustls provider as the probe, shared by Android and Apple through UniFFI (FIDI `specs/zumi/ZUMI-003-pq-transport.md`) |

## Open questions

- Is Hy acceptable as "Lisp" under rule B?
- Do existing projects (PROXORA, TORCXO, RAKONTU) migrate, or does the rule
  apply to new work only?
