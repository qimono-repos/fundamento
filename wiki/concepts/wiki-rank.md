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

3. **Reader feedback: "Was this useful?".** Every page ends with four boxes,
   like the "was this page helpful?" widget of documentation sites:
   Useful, Outdated, Incomplete, Other (with a note). In Obsidian a tick edits
   the file, so it travels with the next commit. `bb tools/wiki-rank.bb --harvest`
   turns each tick into a `hits.tsv` line (`who` = `human`, `source` = `useful`,
   `outdated`, `incomplete` or `other`) and clears the boxes, so the next reader
   starts fresh and the counts keep adding up. Useful counts as a hit; the other
   three go to "Flagged by readers" in [rank.md](../rank.md), and each becomes a
   fix or a Linear issue. On GitHub, where boxes in files are not clickable, the
   footer links to a pre-filled issue in LANCXU, which lands in Linear Triage.

   The footer links to this page by full URL on purpose: a relative link from
   every page would hand this page PageRank it did not earn.

**Score = 0.5 × links + 0.5 × hits**, each scaled to 0..1. Links say what the
wiki treats as central; hits say what is useful. A page high on links and low on
hits is central but unread; low on links and high on hits deserves more links.

## How to run it

From the repository root, with [Babashka](https://babashka.org) (a Lisp, per
[P1](../policies/P1-language.md)):

```
bb tools/wiki-rank.bb --harvest > wiki/rank.md
```

Without `--harvest` it only reports and touches no page.

Run it at the end of any change to the wiki, and in the weekly review
([GTD at Qimono (TM)](gtd-at-qimono.md)).

## Limits

- Hits are self-reported. Agents log them because `AGENTS.md` asks; people tick
  the box at the bottom of a page, or add a line by hand.
- Obsidian keeps no read counts, so human reading is invisible unless someone
  ticks a box.
- Two people ticking the same box before a harvest count once. Harvest often.
- PageRank on about fifty pages is a hint, not a law. Use it to spot orphans and
  neglected pages, not to rank people's work.

## Related

- [LLM wiki](llm-wiki.md): the wiki this measures, and why it replaces RAG.
- [Zettelkasten](zettelkasten.md): links are the point; wiki rank counts them.
- [Memex](memex.md): Bush's trails between documents are what PageRank walks.
- [Single source of truth](single-source-of-truth.md): a page with many hits is a fact worth keeping in one place.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/wiki-rank.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
