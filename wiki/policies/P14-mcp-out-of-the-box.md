---
title: "P14. MCP out of the box"
type: policy
status: adopted
created: 2026-12-23
updated: 2027-01-01
---

# P14. MCP out of the box

Adopted 2026-12-23 (Paramaribo, UTC-3).

**Every group monorepo ships one MCP server and one command-line tool, both
named with the Esperanto root of the group's name and the ending `-u`. Every MCP server
answers `summarize_this_project` as its mandatory first topic.** A new
repository starts with that minimum on day one, the same way it starts with
`AGENTS.md` (P11) and `wiki/` (P12).

This is the **U rule**: `<root>u` is the shared CLI command and MCP server
identity. **The `-u` replaces the ending of the name; it is never added after
it.** The MCP topic is addressed through that identity, for
example `/mcp__semu__summarize_this_project`. The `u` is part of the
interface name, not part of the repository's canonical name.

### Why `-u`: the Esperanto behind it

An Esperanto word is a root plus an ending, and the ending says what the word
does. The same root takes one ending at a time:

| Ending | Makes | Example |
|---|---|---|
| `-o` | a noun, the thing | *borso*, an exchange |
| `-i` | the infinitive, "to ..." | *fidi*, to trust |
| `-u` | the command form, "do it!" | *borsu!*, *fidu!* |

So the repository is the thing (`borso`), and its server and command are the
order to act (`borsu`). `borsou` is not an Esperanto word: it keeps the noun
ending and puts a second one behind it.

One MCP per group, not per old repository: the group is the unit people and
agents ask about (P13: group = Linear initiative = one monorepo). A member that
already has its own MCP server keeps it; the group server sits on top.

## The minimum

1. **CLI and server name = root + `-u`.** Take the canonical group/monorepo
   name from the naming game (P5), keep its lowercase ASCII spelling (including
   documented X-system spelling), remove the ending (`-o`, `-i` or `-a`) and
   write `-u` in its place. Examples: `fidi` → `fidu`, `kadvantejo` →
   `kadvanteju`, `borso` → `borsu`, `marko` → `marku`, and `fundamento` →
   `fundamentu`. A name that already ends in `-u` stays as it is: `trovu`,
   `lancxu`. The repository keeps its canonical name; the `-u` form is the
   shared interface identity people type.
2. **One mandatory first prompt, `summarize_this_project`,** with no
   arguments. Clients show MCP prompts as slash commands, so in Claude Code it
   is `/mcp__<root>u__summarize_this_project`, for example
   `/mcp__kadvanteju__summarize_this_project` or
   `/mcp__trovu__summarize_this_project`.
3. **The same topic in the how-to tool,** for clients that only call tools:
   `<root>u_howto` answers `summarize_this_project` with the same text.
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

FIDI, merged in [qimono-repos/fidi#42](https://github.com/qimono-repos/fidi/pull/42),
is the protocol and implementation reference. Its current public identity is
`fidi`; applying this policy's U rule means the group interface identity becomes
`fidu`. The implementation and client configuration must be migrated together
(or retain a temporary `fidi` compatibility alias during migration). The
`summarize_this_project` topic remains the first topic. Copy the small Guile
Scheme implementation pattern in `guile/fidi/howto.scm` and
`guile/fidi/mcp.scm`.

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

| Monorepo | U-rule server and CLI | Status |
|---|---|---|
| `fidi` | `fidu` | implemented under legacy name; migrate identity/configuration |
| `kadvantejo` (QU, PROXORA, TORCXO, ELSTARU, course repos) | `kadvanteju` | to do; PROXORA's own server stays |
| `borso` (THE-PORKETO, QimonoPortfolio, porketo76) | `borsu` | in progress: [handoff](https://github.com/qimono-repos/the-porketo/blob/trunk/borsu/HANDOFF.md) |
| `marko` (STILo, RAKONTU) | `marku` | to do |
| `trovu` (GUWABY) | `trovu` | to do; the name already ends in `-u` |
| `lancxu` | `lancxu` | to do (tiny; the name already ends in `-u`) |
| `fundamento` | `fundamentu` | to do (tiny) |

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
