---
title: "Model Context Protocol (MCP)"
type: concept
status: living
created: 2026-12-23
updated: 2026-12-27
---

# Model Context Protocol (MCP)

The Model Context Protocol is an open standard that lets an AI application talk
to outside programs in one common way. At Qimono (TM) it is the primary
interface of every initiative: each group monorepo ships one MCP server whose
identity follows the U rule, appending `u` to the project-name root (unless it
already ends in `u`) ([P14](../policies/P14-mcp-out-of-the-box.md)). The same
identity names the project's CLI.

## Intuition first

Without MCP, every assistant needs its own plug-in for every tool. With MCP, a
tool writes one server, and any MCP client can use it: Claude, Claude Code, and
other vendors' clients.

Anthropic describes MCP as "a USB-C port for AI applications". That is an
analogy, not the definition: there is no hardware, and what travels is
structured messages, below.

## The technical model

- **Three roles.** The *host* is the application a person uses (Claude Code, the
  Claude app). It runs one *client* per connection, and each client talks to one
  *server*: the program that offers capabilities.
- **The wire format is JSON-RPC 2.0.** Requests carry an `id` and get a reply;
  messages without an `id` are notifications and get none.
- **Two usual transports.** *stdio*: the host starts the server as a local
  process and they talk over standard input and output (FIDI does this, and
  keeps logs on standard error). *Streamable HTTP*: for remote servers.
- **What a server offers:**
  - **tools**: functions the model can call (`tools/list`, `tools/call`), for
    example `fidi_howto`;
  - **resources**: data the client can read, such as files or records;
  - **prompts**: ready-made messages a person picks, which clients show as slash
    commands: in Claude Code, `/mcp__<server>__<prompt>`, so
    `/mcp__fidu__summarize_this_project` under the U rule.
- **Lifecycle.** `initialize` agrees on a protocol revision (dated, for example
  `2025-11-25`), then `notifications/initialized`, then normal calls. FIDI
  supports 2025-11-25, 2025-06-18 and 2025-03-26 (`guile/fidi/mcp.scm`).

## Why one MCP server per initiative

An initiative is a group: one Linear initiative and one monorepo
([P13](../policies/P13-project-management.md)). That is the unit people ask
about ("what is Kad-VANTEJO doing?"), so it gets the server.

- **One door per initiative.** An agent learns one interface name,
  `kadvantejou`, and asks `summarize_this_project` to see the whole group,
  including members that have their own servers, such as `proxora`.
- **The name earns its keep.** The naming game ([P5](../policies/P5-naming.md))
  gives each group an Esperanto-born repository name. The CLI and MCP share its
  U-suffixed interface identity, so the name is something people type, not
  decoration. For example, the `fidi` repository exposes `fidu` as its
  interface identity.
- **Fewer servers to keep honest.** Seven servers (five groups, LANCXU,
  FUNDAMENTO) instead of one per old repository.
- **The summary comes from the wiki.** It is kept in step with README, AGENTS.md
  and `wiki/index.md` ([single source of truth](single-source-of-truth.md)), so
  the [LLM wiki](llm-wiki.md) and the MCP server answer the same thing.

## Why a Lisp

[P1](../policies/P1-language.md) says Lisp by default, and an MCP server is an
easy case for it:

- **Messages are data, and Lisp code is data.** A JSON-RPC message maps straight
  onto Lisp data (association lists in Guile, maps in Clojure). Dispatching on
  `method` is a `match` or `case`, with no framework in between.
- **Small and readable.** FIDI's server is one Guile file plus a topics file.
  The mission asks for a stack "small enough that one intelligence can
  understand and change it" ([Mission](../culture/mission.md)).
- **Few dependencies.** Guile and Babashka need no package tree to speak JSON
  over stdio. Fewer dependencies is a smaller supply chain, which matters in the
  [Q-day game](../policies/P2-q-day-game.md) and for
  [security as a framework, not a layer](security-framework-not-layer.md).
- **Reproducible.** Guile builds from source in Guix, the way FIDI ships.
- **Fast start for stdio.** A host starts the server process on demand;
  Babashka starts in milliseconds, unlike a JVM.

Which Lisp: Clojure by default (Babashka for a small stdio server), Guile where
the project already lives in Guix, as FIDI does.

## Alignment with the mission and vision

- The [mission](../culture/mission.md) names it directly: "treat LLMs as
  first-class citizens by protocol: AGENTS.md, MCP as primary interface". MCP is
  that protocol for running software, as AGENTS.md is for repositories.
- The [vision](../culture/vision.md) wants Qimono (TM) to be "the most appealing
  place for capable agents and people to build together". An agent that can
  call `/mcp__<initiative-root>u__summarize_this_project` understands an initiative in
  one step.
- [Anti-web](../policies/P8-non-web-first.md): MCP plus a command-line tool is an
  interface with no web app at all.
- [Agents first](agents-first.md): the agent interface ships before any other
  remote interface.

## Related

- [P14 MCP out of the box](../policies/P14-mcp-out-of-the-box.md): the rule this page explains.
- [P1 Language](../policies/P1-language.md): why the servers are Lisp.
- [Agents first](agents-first.md): MCP is how products put agents first.
- [LLM wiki](llm-wiki.md): the summary an MCP server returns comes from the wiki.
- [The tipping point](../strategy/tipping-point.md): tool descriptions are landing pages for agents.
- Reference code: `guile/fidi/mcp.scm` and `guile/fidi/howto.scm` in [qimono-repos/fidi](https://github.com/qimono-repos/fidi).

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/mcp.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/mcp.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
