---
title: "P13. Project management"
type: policy
status: proposed
created: 2026-12-21
updated: 2026-12-21
---

# P13. Project management

Proposed 2026-12-21 (Paramaribo, UTC-3).

**Work is tracked in [Linear](https://linear.app/qimono-workspace), never in a
file. No `backlog.md`, no `TODO.md`, no checklist that only one repository can
see.**

## Two kinds of truth

| Question | Lives in | Changes by |
|---|---|---|
| **What and why:** policies, knowledge, specs, decisions | git | commit or pull request |
| **When, who and in what order:** tasks, priorities, status | Linear | anyone, any day |

An issue links to the page it is about and does not copy it. A page never says how
urgent it is.

## How the pieces fit

Each layer answers one question and lives as long as that answer does.

| Layer | Answers | Lives |
|---|---|---|
| **Group** = Linear initiative = one monorepo, same name (P5) | why, and where the code is | years |
| **Linear project** inside the initiative | what are we finishing now | weeks; it has an end |
| **Issue** | the next step | days |
| **Wiki**, in the monorepo | what we know | forever |
| **Claude chat** | who is working on it right now | one project |

### The groups

| Group | Initiative | Monorepo | Members |
|---|---|---|---|
| FIDI | [FIDI](https://linear.app/qimono-workspace/initiative/fidi-06de30204be3) | `fidi` | FIDI core, ARANGXU, ZUMI, dotfiles |
| Kad-VANTEJO | [Kad-VANTEJO](https://linear.app/qimono-workspace/initiative/kad-vantejo-e63b2e82d7ad) | `kadvantejo` | QU, PROXORA, TORCXO, ELSTARU, course and study repositories |
| BORSO | [BORSO](https://linear.app/qimono-workspace/initiative/borso-0b934aa49e34) | `borso` | THE-PORKETO, QimonoPortfolio, porketo76qimono76 |
| MARKO | [MARKO](https://linear.app/qimono-workspace/initiative/marko-f2ea25e567bf) | `marko` | STILo, RAKONTU |
| TROVU | [TROVU](https://linear.app/qimono-workspace/initiative/trovu-fe6c37906ce7) | `trovu` | GUWABY |

FUNDAMENTO stands above the groups: its own repository (SHA-256 objects,
knowledge rather than code) and its own Linear project. LANCXU, the launch pad,
runs GTD for the whole startup: capture, clarify, weekly review and first next
steps ([GTD at Qimono (TM)](../concepts/gtd-at-qimono.md)).

### Rules for groups

1. **One group, one monorepo.** No submodules, no subtrees. A new member arrives
   with its history merged into a folder.
2. **Group by meaning,** never by screen: every Qimono (TM) product is anti-web
   (P8), so "beyond the web" is no group.
3. **A Linear project has an end.** Name it after the outcome ("PROXORA: packaged
   release"), not after the repository. When it is done, close it and open the next.
4. **One Claude chat per Linear project,** inside the Qimono (TM) Claude project.
   When the Linear project ends, the chat leaves a handoff in the wiki and closes.

### Linear settings

- **Workspace:** Qimono Workspace. **Team key:** `QIM` (the Free plan allows two teams and 250 active issues).
- **Priority:** Urgent, High, Medium, Low. That is the whole system.
- **Status:** Backlog, Todo, In Progress, In Review, Done, Canceled.
- **GitHub pull requests** are linked for the whole `qimono-repos` organization: a key in a branch or a `Fixes` line moves the issue.
- **GitHub issue sync** is two-way with one repository only (a Linear team syncs with a single repository): `qimono-repos/lancxu`, the startup's launch pad. It is public: a board anyone can read, so no secrets or personal data in issues.

Estimates, points and ceremonies are optional. Use them only if they help.

## The procedure

1. **Something is missing, broken or undecided?** Create an issue. Check first that it does not exist. Say what, why, and **Done when**.
2. **Decisions** start with "Decide:" in the title and are assigned to the person who decides.
3. **Starting work?** Name the branch with the key: `qim-46-short-title`.
4. **Pull request:** put a line in the description.
   - `Fixes QIM-46` when merging finishes the issue. Linear moves it to Done.
   - `Part of QIM-46` when there is more to do. Linear links it and leaves it open.
   - A key in the branch name or the title also links the pull request, and merging it then closes the issue. For partial work, leave the key out of both.
5. **Merged?** Check that the issue says Done.

## What agents do

- **At the start of a session,** read the open issues of the project. If the conversation touches one, say so and offer to close it.
- **Never leave a "to do" in chat or in a page.** Create the issue and give its key.
- **Do not decide for a person.** An issue that starts with "Decide:" gets options and a recommendation, not an answer.
- **No access to Linear?** Say so, and give the issue text ready to paste.

Short phrases any agent should understand:

| You say | The agent does |
|---|---|
| "what's next?" | shows the highest-priority Todo issues of the project |
| "priority 2 on QIM-40" | sets it: 1 Urgent, 2 High, 3 Medium, 4 Low |
| "park QIM-40" | moves it to Backlog, with a comment saying why |
| "close QIM-40" | moves it to Done, with the commit or the proof |

## A repository outside the groups

Decide its group (or archive it), merge it into that monorepo, turn any backlog
file into issues, and delete the file. FUNDAMENTO did exactly this on 2026-12-21
(QIM-33 to QIM-50): copy it.

A repository can add local rules. FIDI adds one issue per spec, titled with the
spec ID (`specs/project-management.md`).

## Related

- [P4. Always commit, always push](P4-always-commit-push.md): the git half of the same idea.
- [P11. Agent files](P11-agent-files.md): where agents learn which project to look at.
- [Single source of truth](../concepts/single-source-of-truth.md): why there is no backlog file.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P13-project-management.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P13-project-management.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
