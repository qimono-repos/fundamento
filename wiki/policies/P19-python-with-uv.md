---
title: "P19. Python with uv"
type: policy
status: adopted
created: 2026-12-28
updated: 2026-12-28
---

# P19. Python with uv

Decided by Albert Gruning, 2026-12-28 (Paramaribo, UTC-3). In force when merged.

**Where a Qimono (TM) project uses Python, [uv](https://docs.astral.sh/uv/) runs it: on
laptops, in CI and in our instructions.** [P1](P1-language.md) still decides whether
Python is the right language at all.

## What to do

| You have | Do this |
|---|---|
| One script | name its versions [at the top of the file](https://docs.astral.sh/uv/guides/scripts/), then `uv run script.py` |
| A project with `pyproject.toml` | commit `uv.lock`, then `uv run <command>` |
| GitHub Actions | `astral-sh/setup-uv` pinned to a commit, a fixed uv version, `uv run --locked` for projects |
| A new version of a package | edit `pyproject.toml`, run `uv lock`, commit both |

## Why

1. **One command.** `uv run` makes the environment, gets the Python and runs the program.
   A person or an agent cannot forget a step.
2. **The same versions everywhere.** `uv.lock` holds exact versions and hashes for every
   platform. `--locked` [fails](https://docs.astral.sh/uv/concepts/projects/sync/) when it is
   out of date, which is [P3](P3-fail-fast.md). pip's own `pip lock` is
   [still experimental](https://pip.pypa.io/en/stable/cli/pip_lock/), and its lock is only
   guaranteed for the Python version and platform that made it.
3. **Less waiting.** Our measurement, median of 5 runs:

| Install time | pip 26.3.1 | uv 0.13.12 |
|---|---|---|
| NumPy and SciPy, empty cache | 1.96 s | 0.71 s |
| NumPy and SciPy, warm cache | 2.07 s | 0.07 s |
| Qiskit, empty cache | 2.69 s | 0.97 s |
| Qiskit, warm cache | 2.73 s | 0.08 s |

Measured on 2026-12-28 on a 2-core Linux machine with Python 3.13, a new environment for
each run. A few single runs were much slower for both, probably the network: up to 10.3 s
for pip, 6.9 s for uv. The first import took the same time with both. Chart and raw data:
[FIDI pull request 48](https://github.com/qimono-repos/fidi/pull/48).

In CI the first run gained little: the Iron Pair job took 12 s with pip and 11 s with uv,
3 of them to save uv's cache. The locked versions are the stronger reason.

## Exceptions

- **Guix:** Python and its packages come from Guix, built from source.
- **A machine where uv cannot be installed:** use pip there, and write the reason in the README.
- **Instructions for people outside Qimono (TM)**, such as a fix record: show the command they
  already use. Many use pip.

## The risk we accept

On 2026-03-19 OpenAI [announced it would acquire Astral](https://blog.jetbrains.com/pycharm/2026/03/openai-acquires-astral-what-it-means-for-pycharm-users/),
the maker of uv. uv is open source with a permissive license, so it can be forked. Our way out
is short: `pyproject.toml` is a Python standard, and `uv export` writes a requirements file
that pip can install.

## Related

- [P1](P1-language.md): Lisp by default, Python where the ecosystem requires it.
- [P3](P3-fail-fast.md): fail when the lock is wrong.
- [Python with uv, in FIDI](https://github.com/qimono-repos/fidi/blob/trunk/wiki/python-scripts-with-uv.md): the working examples.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P19-python-with-uv.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P19-python-with-uv.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
