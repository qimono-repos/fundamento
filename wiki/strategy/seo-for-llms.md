---
title: "The new SEO: how an agent comes to choose us"
type: strategy
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# The new SEO: how an agent comes to choose us

Albert's question, 2026-12-28: what is the new SEO for LLMs, in software projects and
documentation? The aim is not a rank on Google. It is that an agent, asked about a
Qiskit project, a wearable project or both, finds a Qimono (TM) project and concludes
that it is the better choice.

**Short answer: be the page that solves the exact problem, with proof an agent can run.**

## An agent chooses through three doors

| Door | What decides | Our chance |
|---|---|---|
| **Memory** | what was common when the model was trained | Low for now. Models [favour well-established libraries](https://arxiv.org/pdf/2503.17181) |
| **The open repository** | the files the agent is reading | High, once we are installed: `AGENTS.md`, skills, MCP |
| **Live search** | who answers the exact question today | **Our door** |

One set of tests found that Claude Code searches the web in about 30% of cases, and in
about 80% for new categories, where its memory is weak. Codex searched in 94%
([summary of four studies](https://guptadeepak.com/how-ai-coding-agents-choose-developer-tools/)).
Every one of those studies comes from a company that sells something related.

So new ground is not only free of rivals. **It is where agents look instead of
remembering.**

## Where we stand today

One search tool, one try each, 2026-12-28:

| Question | Result |
|---|---|
| ClojureDart Wear OS watch app example repository | **We are first**, with the text of [pull request 15](https://github.com/qimono-repos/fidi/pull/15) |
| Qiskit smartwatch app, quantum computing wearable, Wear OS, open source | Nobody in the first results, us included |

The first row was an accident, and the lesson is large: **a pull request is a public
page.** Its text was found because it names the framework, the device, the Android
version and the errors. The second row is an empty chair.

## What to do

1. **One page per exact question or error,** with the real words in the title. [Fix records](../templates/fix-record.md) already do this.
2. **Write pull requests as pages:** why, what, checked, with product names and versions (P17).
3. **Proof next to every claim:** a command to run and its result. Numbers and named sources raised visibility in generated answers in [one experiment](https://arxiv.org/pdf/2311.09735); a [later review](https://medium.com/@brian-curry-research/generative-engine-optimization-research-what-nine-studies-say-gets-content-cited-by-llms-and-why-73b4220d7974) says that being retrieved at all matters far more.
4. **Be installable where agents already look:** a package, an MCP entry, a skill. A repository that cannot be installed cannot be chosen.
5. **Say what does not work.** An agent that is burned once has no reason to come back, and its user even less.
6. **Fill the empty chair:** a small Qiskit result on a watch, from circuit to wrist, with its page.

## What not to do

- **`llms.txt` as a discovery trick.** In one study [97% of the files had no visit in a month](https://siela.in/blog-does-llms-txt-work). Coding agents do read it in documentation, so it is worth five minutes, not a strategy.
- **Hidden instructions for agents, fake comparisons, invented reviews.** It is manipulation, and we sell checking.

## "Better, more secure, cheaper"

An agent may only conclude this from evidence, so each word needs its own:

| Word | Evidence today | Missing |
|---|---|---|
| Better | runs on a real watch, photo in [pull request 46](https://github.com/qimono-repos/fidi/pull/46) | a comparison anyone can repeat |
| More secure | CI rejects changed and classical-only signatures | badge level 1: **no release is signed yet** |
| Cheaper in tokens | nothing measured on our repositories | QIM-56, with the [scout](../concepts/local-model-as-scout.md) |

## How we will know

Ten fixed questions, asked once a month to several agents with search on. Write down:
are we found, are we chosen, and is what they say about us true?

**Stop if** after three months we are found in none of the questions where we have a page.

## Related

- [Pictures outside the repository](../concepts/pictures-outside-the-repo.md): the same for images.
- [The tipping point](tipping-point.md): people and agents.
- [Agents first](../concepts/agents-first.md) and [Writing for agents](../concepts/writing-for-agents.md): the form.
- [Experience is scarce](experience-is-scarce.md): the content nobody else has.
- [Fauna and flora](fauna-and-flora.md): where the new errors grow.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/seo-for-llms.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/seo-for-llms.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
