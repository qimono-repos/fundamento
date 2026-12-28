---
title: "The local model as a scout"
type: concept
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# The local model as a scout

Albert's debate, 2026-12-28: what gives a visiting agent (Claude Code, Codex, any
other) more advantage?

- `AGENTS.md` alone, or
- `AGENTS.md`, our MCP server, and a small local model that shows where the light
  switches are?

**Answer so far: all three, if each does its own job.** The evidence comes from
others. We have not measured it on our repositories yet.

## What the studies found

| Question | Result |
|---|---|
| Does `AGENTS.md` alone help? | [Barely](https://arxiv.org/html/2602.11988v3). Files written by developers: +2.4% solved, not significant, up to 19% more cost. Written by an LLM: slightly worse, 20 to 23% more cost |
| Is it a good map of the repository? | **No.** Overviews did not get agents to the right file sooner |
| Can a small model scout for a big one? | [Yes](https://arxiv.org/pdf/2611.33098). With MiniCPM5-2B, laptop size, a frontier model solved 30 of 50 tasks, against 29 alone, for **34% of its cost** |
| Does the small model work without instructions? | **No.** Without a short instruction file, the same pair solved 22 of 50 |

The last two rows settle the debate. The scout saves the money, and a few lines in the
instruction file make the scout safe. They are not rivals.

The price: the median task took 38 minutes instead of 25, and tasks that were already
small sometimes cost more. With Claude Opus 5.5 the cost fell less, to 69%.

## Who does what

| Part | Job | Not its job |
|---|---|---|
| `AGENTS.md` | rules that nobody can guess, and one line: "ask the scout first" | a tour of the repository |
| MCP server and command | exact answers: status, how-to, diagnosis | long texts loaded at the start |
| Local model | reads a lot, returns a short answer **with file and line** | deciding, or writing the final change |
| Visiting agent | decides and writes | reading everything |

**File and line are not optional.** A small model will sometimes be wrong. With the
source next to the answer, the big one can check it cheaply.

## What we would build

One more verb for each group's command (P14): `fidu ask "where is the pairing code?"`,
also as an MCP tool. It runs the local model over the wiki and the code on disk, and
returns at most a few lines with their sources.

## The test

Extend [QIM-56](https://linear.app/qimono-workspace/issue/QIM-56): the same questions
with nothing, with `AGENTS.md`, with the MCP server added, and with the scout added.
Count correct answers, paid tokens and minutes. The model ships anyway; the test tells
us what it may be trusted with.

## Related

- [Batteries included](../strategy/batteries-included.md): how the model arrives.
- [Skills that guide people](skills-that-guide-people.md): the same model, offline, with a person.
- [Agents first](agents-first.md) and [MCP](mcp.md): the layers it joins.
- [Writing for agents](writing-for-agents.md): what the scout reads.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/local-model-as-scout.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/local-model-as-scout.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
