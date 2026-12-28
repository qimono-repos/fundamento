---
title: "Template: fix record"
type: template
status: living
created: 2026-12-28
updated: 2026-12-28
---

# Template: fix record

One error, one page, written so that an agent that has never met us can use it.
Copy the block below. The reasons are in
[Writing for agents](../concepts/writing-for-agents.md).

```markdown
# <the error message, exactly as printed>

- **Happens with:** <package and versions, as an interval>
- **Does not happen with:** <versions>
- **Seen on:** <system, processor, date>
- **Status:** reproduced | seen once | fixed upstream in <version>

## Cause
<two or three sentences>

## Fix
<the commands>

## Check
<a command that fails without the fix and passes with it>

## What does not work, and why
- <attempt>: <reason>

## Sources
- <commit, issue, journal>

SIGNED <who or which model>, <date>
```

"Reproduced" means that somebody removed the fix, saw the error come back, put the
fix in again and saw it go.

## Related

- [Writing for agents](../concepts/writing-for-agents.md): why each field is there.
- [Experience is scarce](../strategy/experience-is-scarce.md): why we collect these.
- [TS report](ts-report.md): the report for people; a fix record is what remains of it.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/templates/fix-record.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/templates/fix-record.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
