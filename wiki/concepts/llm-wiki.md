---
title: "LLM wiki"
type: concept
status: living
created: 2026-12-21
updated: 2026-12-21
---

# LLM wiki

An LLM wiki is a set of linked markdown pages that an agent writes and keeps
current. Knowledge is compiled once into the wiki, instead of being looked up in
raw documents on every question.

## Where it comes from

Andrej Karpathy described the pattern in April 2026
([gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)).
It has three layers:

| Layer | In this repository | Who writes it |
|---|---|---|
| Raw sources | [`raw/`](../../raw/README.md) | nobody edits them after they arrive |
| Wiki | `wiki/` | agents, reviewed by people |
| Schema | [`AGENTS.md`](../../AGENTS.md) | people, rarely |

## Compared with RAG

| | RAG | LLM wiki |
|---|---|---|
| When the thinking happens | on every question | once, when a source arrives |
| What it needs | embeddings, a vector store, a retriever | markdown and git |
| Contradictions | show up at random | found and written down |
| Who can read it | mostly the machine | people and agents, the same pages |
| Where it stops working | scales to huge collections | the index must stay readable in one go |

That last row is the honest limit. If the index outgrows what an agent can read
at once, split it or add search. We are far from there.

## Related

- [Zettelkasten](zettelkasten.md): the shape of one page.
- [Memex](memex.md): the ancestor.
- [P12. Wiki first](../policies/P12-wiki-first.md): the rule that spreads this to every repository.
- [Wiki rank](wiki-rank.md): how we measure which pages carry weight and which get used.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/llm-wiki.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/llm-wiki.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
