![FUNDAMENTO: the manifesto, policies and onboarding of Qimono](assets/fundamento-logo.jpg)

# FUNDAMENTO

**The knowledge base of Qimono (TM): onboarding, knowledge transfer, culture and
policies, in one wiki for people and agents.**

This is not a software project. It is the ground the projects stand on (FIDI,
ARANGXU, TORCXO, ELSTARU and the rest). The name is Esperanto for *foundation*;
[the story is in the lore](wiki/culture/lore.md).

## AI first: a wiki, not RAG

**This repository is written to be read by agents first.** An agent that arrives
with no memory reads one index, opens the few pages it needs, and answers with
links.

- **Not RAG.** No embeddings, no vector store, no retriever. Knowledge is written once, linked, and kept current, instead of being searched for again on every question.
- **The pattern** is Andrej Karpathy's [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), a descendant in spirit of the [Memex](wiki/concepts/memex.md). The notes follow the [Zettelkasten](wiki/concepts/zettelkasten.md) method: one idea per page, linked.
- **People win too.** The same pages open as an [Obsidian](https://obsidian.md) vault.

Every Qimono (TM) repository works this way: see
[P11](wiki/policies/P11-agent-files.md) and [P12](wiki/policies/P12-wiki-first.md).

## Branch: `trunk`

**`trunk` is the default branch of every Qimono (TM) repository. No exceptions.** Reading over the web? Start with these:

- <https://raw.githubusercontent.com/qimono-repos/fundamento/trunk/AGENTS.md>
- <https://raw.githubusercontent.com/qimono-repos/fundamento/trunk/wiki/index.md>

A repository that opens on `main` or `master` is a bug:
[what to do](wiki/knowledge-transfer/find-the-branch.md).

## Start here

| You are | Go to |
|---|---|
| new at Qimono (TM) | [Day 1 and week 1](wiki/onboarding/day-1-and-week-1.md) |
| an AI teammate | [AGENTS.md](AGENTS.md), then the [index](wiki/index.md) |
| chasing a bug right now | say `TS` and see [P10](wiki/policies/P10-troubleshooting.md) |
| looking for a rule, a story or a project | the [index](wiki/index.md) |
| looking for what to do next | [Linear](https://linear.app/qimono-workspace/project/fundamento-2c2455df452a), and [P13](wiki/policies/P13-project-management.md) for how we use it |
| handing something over | [Knowledge transfer](wiki/knowledge-transfer/knowledge-transfer.md) |

## Open it in Obsidian

```bash
git clone git@github.com:qimono-repos/fundamento.git
```

Obsidian, **Open folder as vault**, choose `fundamento`. No plugins needed.
[More](wiki/knowledge-transfer/open-the-vault.md).

## Layout

```
AGENTS.md    the rules and the schema of the wiki
CLAUDE.md    one line that points to AGENTS.md
wiki/        the knowledge: start at wiki/index.md
raw/         immutable sources the wiki is written from
skills/      skills for AI teammates
assets/      images
off-topic-podcast/  scripts for the YouTube video journal
```

The repository uses **SHA-256 Git object IDs** (chosen at creation, it cannot
change). Git's default SHA-1 has known collision attacks, and a repository about
trust should not identify its own history with it. You need Git 2.29 or newer.

## Changing FUNDAMENTO

Policies, the mission and the vision are meant to be stable. To change one, open
a pull request that says what changes and why; Albert Gruning decides. Every
change is dated in the file (Paramaribo time, UTC-3). The rest of the wiki grows
freely.

## Licence

AGPL-3.0-or-later, like the rest of Qimono (TM) (see [LICENSE](LICENSE)).
