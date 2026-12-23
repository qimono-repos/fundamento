---
title: "Agents first"
type: concept
status: living
created: 2026-12-21
updated: 2026-12-21
---

# Agents first

An agents-first project is organised so that an agent arriving with no memory can
understand it, follow its rules and leave it better. People benefit from exactly
the same things.

## What it means in practice

- Rules are files in git, not habits in someone's head ([P11](../policies/P11-agent-files.md)).
- Knowledge is a wiki an agent can read in minutes ([P12](../policies/P12-wiki-first.md)).
- Work ends with a [handoff](../templates/handoff.md), because the next agent may be another model.
- In products, the interface for agents ([Model Context Protocol](mcp.md)) ships before any other remote interface ([David vs Goliath](../strategy/david-vs-goliath.md)).

Agents first is not agents alone. Policies change by pull request, and Albert
Gruning decides.

## Related

- [LLM wiki](llm-wiki.md)
- [Teaching mode](teaching-mode.md): what agents owe the people they work with.
- [Model Context Protocol (MCP)](mcp.md): how products put agents first.
