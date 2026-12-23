---
title: "GTD at Qimono (TM)"
type: concept
status: living
created: 2026-12-23
updated: 2026-12-23
---

# GTD at Qimono (TM)

Getting Things Done (GTD, David Allen) is how the Qimono (TM) startup keeps
work out of people's heads and in a system they trust. We read it as
concentric circles: the core is why we work, and each circle out is further
from now.

![How Qimono (TM) applies GTD](../../assets/gtd-concentric-circles.svg)

## The circles

| Circle | Band | What lives there | Where |
|---|---|---|---|
| FUNDAMENTO | core | why, rules, reference | this repository |
| LANCXU | core | capture, clarify, weekly review, first next steps | [qimono-repos/lancxu](https://github.com/qimono-repos/lancxu), Linear Triage |
| Next actions | in motion | the issues to do today and this week | Linear, team `QIM` |
| Projects doing now | in motion | active, time-boxed outcomes | Linear projects, group monorepos |
| Urgent projects | in motion | deadline-driven, queued | Linear projects |
| Waiting for | in motion | delegated or blocked | Linear, Blocked |
| Maybe later | later | someday/maybe | `lancxu/incubator/` |
| Incubator | later | raw ideas, not yet clarified | `lancxu/incubator/` |

The colours are bands: red is the core (who we are, how we launch), orange is
committed work, yellow is not committed yet.

## The five steps

1. **Capture** everything into one inbox: Linear Triage.
2. **Clarify** each item: under two minutes, do it; otherwise a next action, an
   incubator idea, a reference page here, or the bin.
3. **Organize** it into its circle.
4. **Reflect** every week in LANCXU: inboxes to zero, every active project has a
   next action, the incubator re-read. Ideas ripen inward.
5. **Engage** from the next actions, not from whatever is loudest.

## GTD as a team habit

GTD was designed for one person. Qimono (TM) runs it as a team habit: agile
simplified, GTD on steroids. The rule that makes it work is about the week, not
the weekday:

- **Once per week, non-negotiable.** Every ISO week has exactly one weekly
  review, written to `lancxu/reviews/YYYY-Www.md`.
- **The day is negotiable.** Members pick the day that week by availability.
  A holiday, a trip or an outage moves the day; it never skips the week.
- **Late is better than skipped.** A review on Sunday still counts for its week.
- **The rhythm is a default, not a cage.** Month ends, quarter closes and
  launches can reshape it; ideas such as a month-shaped or lunar rhythm wait in
  `lancxu/incubator/review-rhythm.md`. The master of ceremonies role is in
  `lancxu/skills/mc__as__scrum-master.md`.

People and agents both take part: an agent can gather Triage, the inbox and the
incubator before the review, and people decide.

## Why ideas live in git, not in Linear

The Linear Free plan allows 250 active issues. Someday/maybe is the list that
grows without limit, so it lives as markdown in `lancxu/incubator/`. An idea
becomes a Linear issue only when it has a real next action.

## Related

- [P13 Project management](../policies/P13-project-management.md): the Linear rules these circles use.
- [Single source of truth](single-source-of-truth.md): why each item lives in exactly one circle.
- [Zettelkasten](zettelkasten.md): the incubator notes follow the same one-idea-per-page habit.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/gtd-at-qimono.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/gtd-at-qimono.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
