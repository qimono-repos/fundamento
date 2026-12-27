---
title: "Mistral as arena contestant: onboarding"
type: onboarding
status: living
created: 2026-12-27
updated: 2026-12-27
---

# Mistral as arena contestant: onboarding

Mistral (Paris) is the third team in the
[arena](https://github.com/qimono-repos/kadvantejo/tree/trunk/arena), next to Kimi and Qwen.
On the night of its first chat it was going to be a judge. Then it read our public
repository by itself, found its own onboarding page and gave Albert good insights. A
teammate like that belongs in the ring.

## Start

1. Open a **new chat** in Vibe, Mistral's assistant (Le Chat until May 2026), outside any
   chat where it saw the judge instructions. If you saved those as custom instructions,
   delete them.
2. Paste the [contestant prompt](https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/PROMPT.md),
   two messages, exactly as they are. No extra hints: every team gets the same text.
3. Send **message 1 with deep research on**. In Work mode, type `/deep-research` first
   ([Mistral's documentation](https://docs.mistral.ai/vibe/work/web/skills)). It plans the
   search, runs several queries and opens a brief with citations.
4. Turn deep research off, choose **Think**, and send **message 2** in the same chat. If the
   brief is not in the chat, paste it above message 2.

Mistral's deep research works like Perplexity: it searches **the web**. NotebookLM is the
opposite: it answers from documents that you give it. So message 1 brings its own questions
and source rules instead of files. Kimi and Qwen get the same two messages; use their
research mode for the first one if they offer it.

## GitHub: not needed, and one box to avoid

Our repositories for contestants are public, so Mistral can read them with no connection.
If you connect GitHub for other work:

- Choose **Only select repositories**, never "All repositories". That second box would
  open the private court with the sealed molecules, and every other private repository.
- Read access is enough. A contestant that can write to `kadvantejo` could change the
  judge.

Do not connect Linear: the exam key and the team names are there.

## Is it fair that Mistral has read the repository?

Yes, because now everybody may. The rule changed to **open book** for all teams on
2026-12-27, before the first entry. The sealed molecules protect the round, not a hidden
repository.

## Related

- [Arena roster](arena-roster.md): every team, its role and what it may see.
- [Model hours](../knowledge-transfer/model-hours.md): when to call a model in Paris.
- [Onboarding brief for any LLM](onboarding-Qimono-llm.md): the general context, for work outside the arena.
- [The tipping point](../strategy/tipping-point.md): why a neutral arena matters.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/mistral-contestant.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/mistral-contestant.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
