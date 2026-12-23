---
title: "P14. MCP out of the box"
type: policy
status: adopted
created: 2026-12-23
updated: 2026-12-23
---

# P14. MCP out of the box

Adopted 2026-12-23 (Paramaribo, UTC-3).

**Every group monorepo ships one MCP server and one command-line tool, named
after the group, and every MCP server answers `summarize_this_project`.** A new
repository starts with that minimum on day one, the same way it starts with
`AGENTS.md` (P11) and `wiki/` (P12).

One MCP per group, not per old repository: the group is the unit people and
agents ask about (P13: group = Linear initiative = one monorepo). A member that
already has its own MCP server keeps it; the group server sits on top.

## The minimum

1. **Server name = monorepo name.** The MCP server and the command-line tool are
   named after the group's naming-game name (P5), lowercase ASCII, X-system
   included, the same as the monorepo: `fidi`, `kadvantejo`, `borso`, `marko`,
   `trovu`, plus `fundamento` and `lancxu`. The Esperanto-born name is what
   people type.
2. **One prompt, `summarize_this_project`,** with no arguments. Clients show MCP
   prompts as slash commands, so in Claude Code it is
   `/mcp__<monorepo>__summarize_this_project`, for example
   `/mcp__kadvantejo__summarize_this_project`.
3. **The same topic in the how-to tool,** for clients that only call tools:
   `<monorepo>_howto` answers `summarize_this_project` with the same text.
4. **The answer is one page:**
   - what the group is, and what its name means;
   - its members, and which of them have their own MCP server;
   - its honest status: what works today, what does not yet;
   - where to go next: README, wiki index, Linear project.
5. **No secrets, no network.** The summary is read from the repository itself
   and works offline.
6. **Written in a Lisp.** The MCP server is implemented in a Lisp language
   (P1): Clojure by default (Babashka is a good fit for a small stdio server),
   or Guile Scheme as in FIDI. Another language only if no Lisp is possible for
   that project, and the pull request says why.

## Where the summary comes from

Single source of truth: the summary is built from, or kept in step with, the
monorepo's `README.md`, `AGENTS.md` and `wiki/index.md`. When those change, the
summary changes in the same pull request. A summary that disagrees with the
README is a bug.

## Reference implementation

FIDI, merged in [qimono-repos/fidi#42](https://github.com/qimono-repos/fidi/pull/42):
`guile/fidi/howto.scm` holds the topics (the first one is
`summarize_this_project`), and `guile/fidi/mcp.scm` serves them as the
`fidi_howto` tool and as the `howto` and `summarize_this_project` prompts
(`prompts/list`, `prompts/get`). It is Guile Scheme, a Lisp, as rule 6 asks.
Copy it.

## Knowledge repositories

FUNDAMENTO and LANCXU are markdown, not software. Their MCP server can be tiny, and
still in a Lisp: `summarize_this_project` returns the README's opening and the
wiki index. It
still counts as out of the box.

## Member servers

A member that already ships an MCP server (PROXORA, for example) keeps it, under
its own name (`proxora`). It adds `summarize_this_project` for itself when it is
next touched. The group server names it in its summary, so an agent can find it.

## Rollout

One server per monorepo, so one Linear issue per group:

| Monorepo | Server and CLI | Status |
|---|---|---|
| `fidi` | `fidi` | done (fidi#42); the monorepo is merged (fidi#38) |
| `kadvantejo` (QU, PROXORA, TORCXO, ELSTARU, course repos) | `kadvantejo` | to do; PROXORA's own server stays |
| `borso` (THE-PORKETO, QimonoPortfolio, porketo76) | `borso` | to do |
| `marko` (STILo, RAKONTU) | `marko` | to do |
| `trovu` (GUWABY) | `trovu` | to do |
| `lancxu` | `lancxu` | to do (tiny) |
| `fundamento` | `fundamento` | to do (tiny) |

Each "to do" becomes a Linear issue in that group's initiative (P13).

## Related

- [Model Context Protocol (MCP)](../concepts/mcp.md): what MCP is, and the reasons behind this policy.
- [P1 Language](P1-language.md): why the server is written in a Lisp.
- [P5 Naming](P5-naming.md): where the server's name comes from.
- [P11 Agent files](P11-agent-files.md) and [P12 Wiki first](P12-wiki-first.md): the other day-one files of a repository.
- [P13 Project management](P13-project-management.md): the rollout issues live in Linear.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P14-mcp-out-of-the-box.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P14-mcp-out-of-the-box.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
