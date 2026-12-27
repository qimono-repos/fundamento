---
title: "Arena roster: who competes, who judges, who sees what"
type: onboarding
status: living
created: 2026-12-27
updated: 2026-12-27
---

# Arena roster

Every AI team in the arena, its role in round 1, and what it is allowed to see. A model
has one role per round.

| Team | From | Role in round 1 | Reads public GitHub | Private court | Linear |
|---|---|---|---|---|---|
| Kimi | China | contestant | yes | **never** | **never** |
| Qwen | China | contestant | yes | **never** | **never** |
| Mistral | France | contestant | yes | **never** | **never** |
| Sarvam | India | invited contestant | to be tested | **never** | **never** |
| ChatGPT | USA | paper judge | yes | yes | no, the exam key is there |
| Grok | USA | paper judge | yes | yes | no, the exam key is there |
| Gemini | USA | paper judge | yes | yes | no, the exam key is there |
| Claude | USA | keeps the program and the rooms | yes | yes | yes |
| Albert Running | | decides | yes | yes | yes |

All paper judges are now American, and no contestant is. Two things keep that fair: judges
never see a model's name, and they cannot change the score, which comes from the program.

## A wall has to be a wall

On 2026-12-26 Kimi could not open our Linear, and we thought of using that as protection.
It is not one: every issue of team QIM is copied to the public `lancxu` board, and we had
just taught Kimi to read it. "They cannot see it today" is luck. A private repository is
a wall. So sealed things go there, the exam key and team names go in a Linear **document**
(documents are not copied), and nothing goes in an issue.

## India: Sarvam

[Sarvam AI](https://en.wikipedia.org/wiki/Sarvam_AI) (Bengaluru) released Sarvam-105B in
2026, a model trained from scratch in India, with open weights. Its chat app is
[Indus](https://www.sarvam.ai/blogs/introducing-indus), in beta and free. Sarvam itself says that the model is
much smaller than the frontier ones, and its focus is Indian languages. So it may not
win, and we do not know yet if it can run code.

It is still worth inviting: open weights mean that anyone can repeat its entry, also on
our own machines, and a small team beating a giant is a good story, if it is true.

It gets the same [contestant prompt](https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/PROMPT.md)
as everybody else. No onboarding, no extra help: that would be unfair to the others.

## Model, mode and effort

Every model has another name for its research mode. The text stays the same; only the button
changes. Write down here what was really used, so that readers can judge the comparison.

| Team | Model version | Research mode | Effort | Message 1, round 1 |
|---|---|---|---|---|
| Kimi | not recorded yet | **Academic Data** (the closest one Kimi offers, says Albert) | not recorded yet | 2026-12-27, 11:11, in the "Qimono" project, which adds its own instruction box |
| Qwen | Qwen4-Max | **Deep Research** | Advanced (the other choice is Normal) | 2026-12-27, about 11:15, in the "Qimono" project, Chat tab |
| Mistral | not recorded yet | deep research (`/deep-research` in Work mode) | not recorded yet | not recorded yet |

Times are Paramaribo time. Note the version and effort for message 2 as well: they may differ.

## Related

- [Mistral as arena contestant](mistral-contestant.md): how to start.
- [Kimi](kimi-chemistry-expert.md) and [Qwen](qwen-chemistry-expert.md): the first contestants.
- [Model hours](../knowledge-transfer/model-hours.md): when to call each one.
- [The tipping point](../strategy/tipping-point.md): why the arena exists.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/arena-roster.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/arena-roster.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
