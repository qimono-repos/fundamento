---
title: "Skills that guide people"
type: concept
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# Skills that guide people

Most tutorials are written by a person for a person. Most agent skills are written
for an agent that works alone. Albert's idea, 2026-12-28, is the third kind:
**written for the agent, so that it can guide a person** through the part that the
agent cannot touch.

## Why it is needed

An agent cannot press a button on a watch, plug in a cable or join a Wi-Fi. So it
asks, and it asks badly: it repeats a blog written by somebody whose watch was
already paired. That author may be a good developer and a poor teacher. Menus also
change: Samsung's guide says tap the software version 5 times, under other names
than our watch showed.

Feynman's test applies: if you cannot explain it simply, you do not know it yet.
For a skill the test is concrete. **Can a person who has never done it finish,
hearing one sentence at a time?**

## The parts

| Part | Who | Rule |
|---|---|---|
| Diagnosis | a small program | looks, changes nothing, gives one state |
| Work | the agent | runs what it can by itself |
| Hands and eyes | the person | one action, then says what they see |

- Ask for what they **see**, not for a conclusion.
- Test everything that needs no person first. A person's patience is the scarcest
  resource in the loop.
- Say when it is not their fault.
- Never insist on a menu name. Ask for the words on the screen.

The first one is [watch-connect](https://github.com/qimono-repos/fidi/pull/45) in FIDI, from
a real session: three pairing codes were spent on a network that could never work.

## Small models and zero tokens

The diagnosis is a program, so it costs no tokens, and it already prints the sentence
for the person. It even works before the model starts. **We still ship
the model, always** (Albert, 2026-12-28: it is a Qimono (TM) characteristic). It adds
the conversation: the person's language, and matching their words to a menu.

A warning from [about 6,000 test runs](https://skills-hub.ai/blog/agent-skills-small-local-models-arena-findings-2026)
(by a skills registry, which sells in this market): skills with facts the model did
not know helped a lot, and a code review skill took Gemma 4 12B from 62.5% to 4.2%
correct, because the model copied the skill's report layout. So for small models:
**facts and a program, no report templates**, and always measure with and without.

### When the internet is gone

A developer without internet is stuck: no chat, no search, no documentation. That is
when the local model earns its place, and also when a small model is weakest, because
it cannot look anything up. So the offline kit has three parts, all on disk from the
first install: **the program finds the cause, the wiki holds the facts, the model
talks.** Pairing a watch is a good first case: it needs a local network, not the
internet.

## Why this and not more documentation

IBM documents Qiskit well, and Google documents Wear OS well. Official pages describe
the normal path. Our pages start where that path fails, on a named machine, and
link back to it. We do not copy official documentation.

## Where else

Anything with a screen or a button that an agent cannot reach: a TV remote, a
router, a BIOS, a phone's developer options, Smart App Control on Windows, a
quantum provider's account page.

## Related

- [Fauna and flora](../strategy/fauna-and-flora.md): where the errors come from.
- [Writing for agents](writing-for-agents.md): the form of the text.
- [Batteries included](../strategy/batteries-included.md): the local model that would run it.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/skills-that-guide-people.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/skills-that-guide-people.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
