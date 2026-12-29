---
title: "Zettelkasten"
type: concept
status: living
created: 2026-12-21
updated: 2026-12-28
---

# Zettelkasten

A Zettelkasten ("slip box" in German) is a collection of small notes, one idea
each, where the links matter as much as the notes. The best known one belonged
to the sociologist Niklas Luhmann, who worked with his for decades.

## The rules we take from it

1. **One idea per page.** If the title needs "and", it is probably two pages.
2. **Own words.** A pasted paragraph is a source, not a note. It goes in `raw/`.
3. **Say why you link.** "[P3](../policies/P3-fail-fast.md): rule Q2 as a policy" beats a bare link.
4. **No orphans.** Every page is reachable from the [index](../index.md) and from at least one other page.
5. **Structure grows.** Folders are only a coarse shelf. The links are the real structure.

## What we change

Luhmann numbered his slips and did all the linking by hand. We use readable file
names, and agents do the linking and the upkeep, which is the
[LLM wiki](llm-wiki.md) half of the system.

An explanation starts here, in the wiki. A README inside a code folder tends to collect
several ideas in one page that nothing links to. Example: the README of FIDI's Iron Pair
became four linked notes in
[pull request 47](https://github.com/qimono-repos/fidi/pull/47): what you see on the
watch, looking sideways, one qubit for each iron, and Python scripts with uv.

Policies are the exception to "one idea per page": a policy stays whole, because
people must be able to read a rule in one place.

## Related

- [LLM wiki](llm-wiki.md)
- [Memex](memex.md)
- [Note template](../templates/note.md)

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/zettelkasten.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/zettelkasten.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
