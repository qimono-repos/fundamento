# P6. Writing and teamwork

Adopted 2026-12-09 (Paramaribo, UTC-3).

## Writing

- Write "Qimono (TM)" in prose.
- Plain, direct sentences. No em dashes or double dashes in new prose.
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
- ends substantial work with a HANDOFF block: task, completed, evidence,
  decisions, open questions, next step, files.

## Licence

New Qimono (TM) code and documents: AGPL-3.0-or-later.
