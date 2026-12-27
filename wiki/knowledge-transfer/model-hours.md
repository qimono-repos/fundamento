---
title: "Model hours: when to call which model"
type: knowledge-transfer
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Model hours: when to call which model

Free plans are the first to wait when a service is busy, so the hour matters as
much as the model. This page turns the time difference into a daily rhythm: give
work to the Chinese models (Kimi, Qwen, DeepSeek) while China sleeps.

## The clock

Beijing is 11 hours ahead of Paramaribo (UTC-3), all year.

| Paramaribo | Beijing | Chinese models |
|---|---|---|
| 07:00 to 13:00 | 18:00 to midnight | evening there: usable |
| **13:00 to 21:00** | **midnight to 08:00** | **best window** |
| 21:00 to 22:00 | 08:00 to 09:00 | last call |
| 22:00 to 01:00 | 09:00 to noon | busy |
| 01:00 to 03:00 | noon to 14:00 | lunch dip |
| 03:00 to 07:00 | 14:00 to 18:00 | busy |

**Where this comes from.** DeepSeek charges double on its API from 09:00 to noon
and from 14:00 to 18:00 Beijing time, on weekdays
([TechNode](https://technode.com/2026/08/14/deepseek-to-introduce-peak-and-off-peak-pricing-for-its-api/),
[The Standard](https://www.thestandard.com.hk/innovation/article/340702/)). Kimi and
Qwen publish no busy hours that we know of, so for them this is an estimate. One
data point of our own: Kimi refused us at 23:23 Paramaribo time, 10:23 in Beijing,
on a Sunday there. Weekends are not safe either.

**Other clocks.** Computed from the time difference only; we have no load data for these.

| Model | Local time at 13:30 Paramaribo | Office hours there, in Paramaribo time |
|---|---|---|
| Sarvam (India, UTC+5:30) | 22:00 | 00:30 to 09:30 |
| Mistral (France, UTC+1, summer UTC+2) | 17:30 | 05:00 to 14:00 |

So contestants from India load at 13:30 with the others, and Mistral judges after the
17:00 harvest, when it is 21:00 in Paris.

## The daily rhythm (a default, not a cage)

| Paramaribo | What | Who |
|---|---|---|
| 09:00 to 12:30 | Deep work: quantum and code. Write the run cards for the afternoon | Albert and Claude |
| 13:30 | **Load:** Kimi's one agent run, and Qwen's prompt | Kimi, Qwen |
| 14:00 to 17:00 | Study or build. The experts work alone | Albert |
| 17:00 | **Harvest:** read the answers, open two sources, file the result | Albert and Claude |
| 21:00 | **Last call** for the Chinese models | |
| after 21:00 | Reading, merging, planning tomorrow's cards. Nothing that needs Kimi or Qwen | Albert |

Loading at 13:30 leaves more than seven quiet hours for a retry or a second round.

## Rules

1. **Prepare in the morning, load in the afternoon.** A card that is not ready at
   13:30 wastes the best window.
2. **Refused once? Wait 15 minutes. Refused twice? Change the model.** Do not
   upgrade a plan at 23:00 because of a queue.
3. **Never depend on one model for the same day.** Every card must also work in
   another model.
4. **Note each refusal** below. Ten notes beat any theory about time zones.

## Refusals

| Paramaribo time | Beijing time | Model | Message |
|---|---|---|---|
| 2026-12-26 23:23 | 2026-12-27 10:23 (Sunday) | Kimi, free plan | too many people are chatting |

## Related

- [Arena roster](../onboarding/arena-roster.md): the teams behind these clocks.
- [Kimi playbook](../onboarding/kimi-playbook.md): one agent run a day, and the run card.
- [Qwen as second chemistry expert](../onboarding/qwen-chemistry-expert.md): the second expert.
- [Knowledge transfer (KT)](knowledge-transfer.md): why we write down what one evening taught us.
- [GTD at Qimono (TM)](../concepts/gtd-at-qimono.md): the weekly rhythm this day fits into.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/knowledge-transfer/model-hours.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/knowledge-transfer/model-hours.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
