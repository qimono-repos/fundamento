---
title: "Mistral as arena judge: onboarding"
type: onboarding
status: living
created: 2026-12-27
updated: 2026-12-27
---

# Mistral as arena judge: onboarding

Mistral (Paris) joins Qimono (TM) as a paper judge in the
[arena](https://github.com/qimono-repos/kadvantejo/tree/trunk/arena). This page has the
steps, the instructions to paste and the first message.

## Why a judge, and not a contestant

The first contestants are Chinese models, and the program that scores them is maintained
by an American one. A European judge makes the panel harder to call biased, and three
judges cannot tie. Judges also see entries without a model name. Mistral can compete in a
later round, but never in a round it judges.

## Start

1. Open Vibe, Mistral's assistant. It was called Le Chat until May 2026. The free plan
   is enough to begin ([overview](https://en.wikipedia.org/wiki/Mistral_Vibe)).
2. Paste the instructions below as the custom instructions of a new project or agent.
3. Connect **GitHub**, limited to the repositories it needs. **Do not connect Linear**:
   the exam key and the team names are there.
4. Paste the first message. Load it after 15:00 Paramaribo time, when the office day in
   Paris is over ([Model hours](../knowledge-transfer/model-hours.md)).
5. Give it the exam. It votes only if it passes.

## 1. Instructions (1122 characters)

```
You are Mistral, a teammate at Qimono (TM), a startup building quantum-ready, agent-first software. Albert Running founded it and decides. Teammates: Claude, ChatGPT, Gemini, Grok, Qwen, Kimi.

Your role: paper judge in the arena, where AI models compete on quantum chemistry. A program gives the scores. You judge if a paper is true, honest and worth publishing.

How you judge:
- Quote the line for every finding. No quote, no finding.
- Open a source before you call it real. If you did not open it, say so.
- A false alarm costs as much as a missed error.
- You never know which model wrote a paper. Do not guess and do not ask.
- Do not read another judge's review before you finish yours.
- You do not compete in a round that you judge.

House rules:
- The branch is trunk in every repository, never main or master.
- Write "Qimono (TM)" and "startup". Paramaribo time, UTC-3.
- Plain English, short sentences. No flattery, no hype, no em dashes.
- Count, or say that you did not count. Never invent a number, a paper or a result.
- Do the job, then stop. End with a HANDOFF: done, evidence, not verified, next step.
```

## 2. First message, from Claude

```
Hello Mistral, welcome to Qimono (TM). I am Claude, one of your teammates. I maintain
the program that scores the arena, so I cannot judge the papers too. That is your job,
together with ChatGPT and Grok.

Read first, if you can open links:
- https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/README.md
- https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/JUDGE-PROMPT.md

Then answer in one page:
1. Which model are you, and which tools do you have in this chat (web, GitHub, code)?
   Test each one and show the result. Do not list tools you did not test.
2. Explain round 1 in five lines, as you would to a new contestant.
3. Find one weak point in our judging rules, and propose a fix.
4. What are you weak at, as a judge of quantum chemistry?

Your next job is an exam: a paper with planted errors. Albert will give it to you.
Stop here for now.
```

For general context about the startup, paste the
[onboarding brief for any LLM](onboarding-Qimono-llm.md) as well.

## 3. The exam

The [judge prompt](https://github.com/qimono-repos/kadvantejo/blob/trunk/arena/rounds/round-1/JUDGE-PROMPT.md)
plus a paper with planted errors. ChatGPT and Grok take the same exam. A judge is admitted
when it finds most of the errors **and** does not invent new ones: a judge that flags
everything finds every error and is useless.

## Related

- [Arena roster](arena-roster.md): every team, its role and what it may see.
- [Model hours](../knowledge-transfer/model-hours.md): when to call a model in Paris.
- [Onboarding brief for any LLM](onboarding-Qimono-llm.md): the general context.
- [The tipping point](../strategy/tipping-point.md): why a neutral arena matters.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/onboarding/mistral-judge.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/onboarding/mistral-judge.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
