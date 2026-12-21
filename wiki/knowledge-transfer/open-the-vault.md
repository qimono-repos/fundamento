---
title: "Open the vault in Obsidian"
type: kt
status: living
created: 2026-12-21
updated: 2026-12-21
---

# Open the vault in Obsidian

This repository is an Obsidian vault. The vault is the repository root, so agents
and people see the same files.

1. Clone it with Git 2.29 or newer:
   `git clone git@github.com:qimono-repos/fundamento.git`
2. In Obsidian: **Open folder as vault**, and choose the `fundamento` folder (not `wiki/`).
3. Open [the index](../index.md). The graph view is coloured by folder.

No community plugin is needed.

## Writing a page

- New notes land in `wiki/concepts/`. Insert a template from `wiki/templates/`.
- Links are normal relative markdown links, not `[[wikilinks]]`, so they also work on GitHub and for any agent. The vault is set up to write them that way.
- Commit and push when you finish ([P4](../policies/P4-always-commit-push.md)).

## Related

- [Zettelkasten](../concepts/zettelkasten.md)
- [Knowledge transfer](knowledge-transfer.md)
