---
title: "P14. MCP out of the box"
type: policy
status: proposed
created: 2026-12-23
updated: 2026-12-23
---

# P14. MCP out of the box

Proposed 2026-12-23 (Paramaribo, UTC-3). Albert Gruning decides.

**Every Qimono (TM) project ships an MCP server, and every MCP server answers
`summarize_this_project`.** A new repository starts with that minimum on day
one, the same way it starts with `AGENTS.md` (P11) and `wiki/` (P12).

## The minimum

1. **Server name = project name.** The MCP server is named after the project's
   naming-game name (P5) in lowercase ASCII, X-system included: `fidi`,
   `lancxu`, `proxora`, `torcxo`. The command-line tool uses the same name, so
   the Esperanto-born name is what people type.
2. **One prompt, `summarize_this_project`,** with no arguments. Clients show MCP
   prompts as slash commands, so in Claude Code it is
   `/mcp__<project>__summarize_this_project`, for example
   `/mcp__fidi__summarize_this_project`.
3. **The same topic in the how-to tool,** for clients that only call tools:
   `<project>_howto` answers `summarize_this_project` with the same text.
4. **The answer is one page:**
   - what the project is, and what its name means;
   - its members or parts;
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
project's `README.md`, `AGENTS.md` and `wiki/index.md`. When those change, the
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

## Rollout

| Repository | Server | Status |
|---|---|---|
| `fidi` | `fidi` | done (fidi#42) |
| `kadvantejo` (PROXORA, TORCXO, QU and others) | one per product: `proxora`, `torcxo`, ... | to check |
| `borso`, `marko`, `trovu` | one per product | to do |
| `lancxu`, `fundamento` | `lancxu`, `fundamento` | to do (tiny) |

Each "to do" becomes a Linear issue in that project (P13).

## Related

- [P1 Language](P1-language.md): why the server is written in a Lisp.
- [P5 Naming](P5-naming.md): where the server's name comes from.
- [P11 Agent files](P11-agent-files.md) and [P12 Wiki first](P12-wiki-first.md): the other day-one files of a repository.
- [P13 Project management](P13-project-management.md): the rollout issues live in Linear.
