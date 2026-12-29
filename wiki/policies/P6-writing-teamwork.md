---
title: "P6. Writing and teamwork"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-21
---

# P6. Writing and teamwork

Adopted 2026-12-09 (Paramaribo, UTC-3).

## Writing

- Write "Qimono (TM)" in prose.
- Plain, direct sentences. No em dashes or double dashes in new prose.
- **Say what a thing is, and stop.** "Design sketch", "toy model", "runs on the
  simulator". Leave out "A, not B" when nobody claimed B: it answers an accusation that
  was never made, and it puts B in the reader's head. A real limit is a plain fact
  ("runs on Linux; Windows is next"). Legal wording gets its own legal work. The general rule is do not
  write prose in this form "a, not b" when nobody ask b.
- Dates and times in Paramaribo time (UTC-3).
- Do not name people other than Albert Gruning in repositories, issues or
  drafts; use a role or `[NAME]`.
- Say **utility**, not "h?lper", for small reusable code: file and module
  names, function names, docs and commit messages. A utility is a tool with a
  job of its own; "h?lper" suggests code that only exists to prop up other
  code that does not work well enough alone. The one exception: a
  technology whose own convention is so strong that every developer expects
  the word, because its official documentation uses it throughout for that
  kind of file (for example Ruby on Rails view helpers). There, follow the
  convention so the code reads as that ecosystem expects. The "?" is the house joke: at Qimono (TM) the word is treated like a
  swear word and is written censored.

## AI teammates

Qimono (TM) works with several AI teammates (Claude, ChatGPT, Gemini and
local models). Each one:

- reads `AGENTS.md` of the repository first;
- says what it verified and what it did not;
- explains and teaches its work by default ([teaching mode](../concepts/teaching-mode.md));
  the only pause is troubleshooting ([P10](P10-troubleshooting.md));
- ends substantial work with a [HANDOFF block](../templates/handoff.md): task, completed, evidence,
  decisions, open questions, next step, files.

## Licence

New Qimono (TM) code and documents: AGPL-3.0-or-later.

## Related

- [P4. Always commit, always push](P4-always-commit-push.md)
- [P11. Agent files](P11-agent-files.md): where agents find these rules.
- [Lore](../culture/lore.md): the house joke about the h-word.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P6-writing-teamwork.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P6-writing-teamwork.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
