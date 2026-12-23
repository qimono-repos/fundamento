---
title: "Wiki rank"
type: concept
status: living
created: 2026-12-23
updated: 2026-12-23
---

# Wiki rank

Wiki rank is FUNDAMENTO's PageRank-alike: a score for every wiki page that shows
which parts of this second brain carry the most weight and which are actually
used. The report is [rank.md](../rank.md); the code is `tools/wiki-rank.bb`.

## Why

The rule of thumb (Albert Gruning, 2026-12-23): **every time an answer comes from
this wiki instead of an internet search, the wiki is doing its work.** Wiki rank
makes that visible: which pages answer questions, which are orphans, and how
often the wiki beats the web.

## Two signals

1. **Links: PageRank.** Google's original idea (Brin and Page, 1998): a page is
   important if important pages link to it. Here the "web" is the markdown links
   between wiki pages, plus `AGENTS.md` and `README.md`. Damping 0.85, as in the
   paper. Links from `wiki/index.md` count, but not in the "linked from" column,
   because the index links to everything.
2. **Hits: use.** [hits.tsv](../hits.tsv) gets one line each time a person or an
   agent answers something from a page:

   ```
   date        who      page                         source  question
   2026-12-23  claude   wiki/culture/mission.md      wiki    why MCP is the primary interface
   2026-12-23  claude   -                            web     current MCP spec revision
   ```

   `source` is `wiki` when the page answered, `web` when an internet search was
   needed instead. A `web` line is a gap: after it, file what was found as a page
   (the Query operation in `AGENTS.md`).

**Score = 0.5 × links + 0.5 × hits**, each scaled to 0..1. Links say what the
wiki treats as central; hits say what is useful. A page high on links and low on
hits is central but unread; low on links and high on hits deserves more links.

## How to run it

From the repository root, with [Babashka](https://babashka.org) (a Lisp, per
[P1](../policies/P1-language.md)):

```
bb tools/wiki-rank.bb > wiki/rank.md
```

Run it at the end of any change to the wiki, and in the weekly review
([GTD at Qimono (TM)](gtd-at-qimono.md)).

## Limits

- Hits are self-reported. Agents log them because `AGENTS.md` asks; people can
  add a line by hand, or not at all.
- Obsidian keeps no read counts, so human reading is invisible unless logged.
- PageRank on about fifty pages is a hint, not a law. Use it to spot orphans and
  neglected pages, not to rank people's work.

## Related

- [LLM wiki](llm-wiki.md): the wiki this measures, and why it replaces RAG.
- [Zettelkasten](zettelkasten.md): links are the point; wiki rank counts them.
- [Memex](memex.md): Bush's trails between documents are what PageRank walks.
- [Single source of truth](single-source-of-truth.md): a page with many hits is a fact worth keeping in one place.
