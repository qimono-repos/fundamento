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

## How Linear is set up

- **Workspace:** Qimono Workspace. **Team key:** `QIM`.
- **One project per repository or product,** with the same name. This one is [FUNDAMENTO](https://linear.app/qimono-workspace/project/fundamento-2c2455df452a).
- **Initiatives** group projects that belong together (FIDI groups ZUMI).
- **Milestones** split a project into parts. Here: Policies, Onboarding, Knowledge transfer, Culture, Tooling.
- **Priority:** Urgent, High, Medium, Low. That is the whole system.
- **Status:** Backlog, Todo, In Progress, In Review, Done, Canceled.
- **GitHub** is connected for the whole `qimono-repos` organization, so pull requests move issues on their own.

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

## A repository without a Linear project

Create the project with the repository's name, turn any backlog file into issues,
and delete the file. FUNDAMENTO did exactly this on 2026-12-21 (QIM-33 to QIM-46):
copy it.

A repository can add local rules. FIDI adds one issue per spec, titled with the
spec ID (`specs/project-management.md`).

## Related

- [P4. Always commit, always push](P4-always-commit-push.md): the git half of the same idea.
- [P11. Agent files](P11-agent-files.md): where agents learn which project to look at.
- [Single source of truth](../concepts/single-source-of-truth.md): why there is no backlog file.
