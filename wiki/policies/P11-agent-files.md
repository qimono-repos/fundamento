---
title: "P11. Agent files"
type: policy
status: adopted
created: 2026-12-21
updated: 2026-12-21
---

# P11. Agent files

Adopted 2026-12-21 (Paramaribo, UTC-3).

**Every Qimono (TM) repository has an `AGENTS.md` with the content and a
`CLAUDE.md` that is one line pointing to it.**

## AGENTS.md

The single source of truth for any agent, from any vendor. It has at least:

1. a summary of the repository: what it is, what it is not, how to run it;
2. a link to FUNDAMENTO;
3. a link to the repository's own wiki index ([P12](P12-wiki-first.md));
4. the name of its Linear project ([P13](P13-project-management.md));
5. local rules, only where they add to FUNDAMENTO.

Block to paste in every repository:

```markdown
## Qimono (TM) rules

This repository follows [FUNDAMENTO](https://github.com/qimono-repos/fundamento),
the policies of Qimono (TM). Read its `AGENTS.md` first.
If the human says "TS" or "troubleshooting", follow policy P10 at once.
Project knowledge: [wiki/index.md](wiki/index.md).
Work is tracked in Linear, team QIM, project NAME (policy P13).
```

## CLAUDE.md

One line, nothing more:

```markdown
Follow [AGENTS.md](AGENTS.md).
```

Claude Code looks for `CLAUDE.md`; other tools look for `AGENTS.md`. Two files
with content would drift apart, so one of them only points.

## The only exception

FUNDAMENTO does not link to itself. It still has its `CLAUDE.md`.

## Related

- [Single source of truth](../concepts/single-source-of-truth.md)
- [P12. Wiki first](P12-wiki-first.md)
- [Repository rollout](../knowledge-transfer/repository-rollout.md): which repositories comply today.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P11-agent-files.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P11-agent-files.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
