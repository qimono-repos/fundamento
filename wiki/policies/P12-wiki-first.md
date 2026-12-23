---
title: "P12. Wiki first"
type: policy
status: adopted
created: 2026-12-21
updated: 2026-12-21
---

# P12. Wiki first

Adopted 2026-12-21 (Paramaribo, UTC-3).

**Every Qimono (TM) repository keeps its knowledge in a `wiki/` folder that
agents read first and maintain. There is no `docs/` folder.**

## Why

Qimono (TM) projects are [agents first](../concepts/agents-first.md). An
[LLM wiki](../concepts/llm-wiki.md) is our alternative to RAG: knowledge is
written once, linked, and kept current, instead of being searched for again on
every question.

## The minimum

```
wiki/
  README.md   why this wiki exists and how to use it
  index.md    one line per page; agents read this first
  log.md      append-only: what changed and when
```

## What each repository does

| The repository has | Do this |
|---|---|
| `docs/` | Rename it to `wiki/` with `git mv`, fix every link and path that used it, add the three files above |
| neither | Open a pull request named **FEATURE: Adding a llm-friendly Wiki** with the `wiki/` folder and its README |
| `wiki/` | Check it has the three files |

Agents do this proactively: when you work in a repository that does not comply,
open the pull request without being asked. Albert Gruning merges.

Before renaming, search for `docs/` in code, CI and packaging. If a tool only
accepts `docs/` (GitHub Pages can be one), keep it for that tool alone and write
the reason in `wiki/README.md`.

## Related

- [P11. Agent files](P11-agent-files.md)
- [Zettelkasten](../concepts/zettelkasten.md): how one page is written.
- [Repository rollout](../knowledge-transfer/repository-rollout.md)

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P12-wiki-first.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P12-wiki-first.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
