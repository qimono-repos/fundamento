---
title: "P15. Batteries included"
type: policy
status: proposed
created: 2026-12-28
updated: 2026-12-28
---

# P15. Batteries included

Proposed 2026-12-28 (Paramaribo, UTC-3). Albert decides
([QIM-57](https://linear.app/qimono-workspace/issue/QIM-57)).

**Every new group monorepo works on its own after one command, and that
includes a small language model that runs offline in at most 4 GB of RAM.** No
account, no API key, no network after the first run.

Decided by Albert before this page: new projects embed an offline local model,
about 4 GB of RAM at most. The rest is a proposal. Reasons and sources are in
[Batteries included, the brainstorm](../strategy/batteries-included.md).

## The rules

1. **The repository carries the recipe, not the cake.** A lock file,
   `models.edn`, names one model file. Weights never enter Git, and never Git
   LFS.
2. **A pin is a SHA-256.** A tag is not a pin, and neither is a file name: two
   files called `Q4_K_M` of the same model can differ in size and content.
3. **`<group>u pull` fetches it** (the U rule, [P14](P14-mcp-out-of-the-box.md)).
   It checks size and hash before the file gets its final name. On a mismatch
   it deletes the download and stops ([P3](P3-fail-fast.md)).
4. **One pin per initiative, one copy per machine,** in `~/.qimono/models/`,
   named by hash. Initiatives that pin the same file share it.
5. **The licence allows redistribution,** and the lock file states it.
6. **4 GB is measured, not read off a file size:** peak memory of the engine
   while it does the chores below, with the context length the lock file sets.
7. **If a script can do the chore, a script does it.** Broken links and orphans
   are found by code, every time, for free. The model gets what code cannot do.

## The lock file

```clojure
{:model   "to be chosen, see below"
 :url     "https://..."     ; one exact file, at a fixed revision
 :bytes   0
 :sha256  "..."
 :licence "Apache-2.0"
 :context 8192}
```

Once [QIM-58](https://linear.app/qimono-workspace/issue/QIM-58) is done, the
lock file gets an ML-DSA signature and `pull` refuses a file without one. Until
then the pin is only as trustworthy as the Git commit that holds it, and we say
so.

## The chores

| Chore | Who does it | Right means |
|---|---|---|
| Questions over the wiki | model, given the pages | the fact is right and the page is named; "not in the wiki" when it is not |
| Summary of a changed page | model | nothing in it that the page does not say |
| Contradictions between two pages | model | finds the planted ones, invents none |
| Broken links, orphans, missing frontmatter | script | exact |
| `summarize_this_project` | script, as in P14 | must work before `pull` has ever run |

The same model with the wiki is the floor baseline of the arena
([QIM-55](https://linear.app/qimono-workspace/issue/QIM-55)): a team that cannot
beat it has added nothing.

## Choosing the model

Shortlist: Qwen3.5-2B, Qwen3.5-4B, Gemma 4 E2B, all Apache 2.0. **Not measured
yet.** The pass marks are written here first, so the results cannot bend them:

1. Peak memory at most 4 GB at 8192 tokens of context. Over it: out.
2. Never invents an answer when the wiki has none, in at least 9 of 10 trick
   questions. Below it: out.
3. Of those left, the most right answers over 30 wiki questions wins.
4. Within two answers of each other, the smaller file wins.

## The engine

Proposed: **llama.cpp**. It runs the exact file it is pointed at, so the bytes
we checked are the bytes that run, and the file in the shared store is the only
copy. Ollama is friendlier for people, but manages its own store under its own
names. Anyone who has it may use it; `pull` does not need it.

## Existing repositories

This binds new group monorepos. An existing one adopts it when it next gets a
release, through a Linear issue in its initiative (P13). `fidi` goes first.

## Not decided here

Where the public installer lives, and whether that needs an exception to P3:
[QIM-72](https://linear.app/qimono-workspace/issue/QIM-72).

## Related

- [Batteries included, the brainstorm](../strategy/batteries-included.md): the reasons, the numbers and the sources behind these rules.
- [P3. Fail fast](P3-fail-fast.md): why a wrong hash stops instead of warning.
- [P14. MCP out of the box](P14-mcp-out-of-the-box.md): the `u` command that gains `pull`.
- [P12. Wiki first](P12-wiki-first.md): the wiki is what makes a small model useful.
- [The tipping point](../strategy/tipping-point.md): why the first ten minutes decide.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P15-batteries-included.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P15-batteries-included.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
