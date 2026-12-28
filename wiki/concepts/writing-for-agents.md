---
title: "Writing for agents"
type: concept
status: living
created: 2026-12-28
updated: 2026-12-28
---

# Writing for agents

Language models read differently from people, so we write some pages for them on
purpose. The rule is **complete, not long**.

## Albert's hunch, tested

Albert, 2026-12-28: people skip long text ("TL;DR") and models do not have that
limit, so we should write prose for them.

- **Right:** they do read differently, and a few exact words matter more to them
  than style.
- **Not right:** they do have a limit. The more text in front of them, the worse
  they find the part that matters, and text on the same topic that does not
  answer the question [makes it worse](https://context7.com/guides/context-engineering-for-coding-agents).

## What the studies say

| Finding | Source |
|---|---|
| With the same facts, 38 words worked as well as 664. Missing facts were what hurt | [Compact Documentation, 2026](https://arxiv.org/html/2609.31587) |
| Documents help when they say what the code **does not show**: intent, contracts, exceptions. Repeating the code does not help | same |
| Files such as AGENTS.md gave no general gain in success and cost over 20% more. Instructions were followed; overviews did not help | [ETH Zurich, 2026](https://arxiv.org/abs/2602.11988) |

The third one is about us: every Qimono (TM) repository opens with an overview in
`AGENTS.md`. Keep the rules, shorten the tour, and measure it.

## How to write a page for agents

1. **Quote the error exactly.** That string is what an agent searches for.
2. **Give versions as an interval,** and the machine it happened on.
3. **Say what does not work, and why.** Nobody can see that in the code.
4. **Give a check:** a command that fails without the fix and passes with it.
5. **One problem per page.** A page about five errors is noise for four of them.
6. **Say what it is.** Write "Design sketch", and stop. See [P6](../policies/P6-writing-teamwork.md).
7. **Say it once.**

## Good writing does not make them choose us

Tailwind failed four checks for agent-friendly documents and was still picked in
[68% of its category](https://www.airanklab.com/blog/ai-coding-assistant-recommendations).
Pages for agents make them succeed with us. Being found is another job:
[Experience is scarce](../strategy/experience-is-scarce.md).

## Related

- [Agents first](agents-first.md): the wider principle.
- [LLM wiki](llm-wiki.md): where these pages live.
- [Fix record](../templates/fix-record.md): the template that follows these rules.
- [Agent files](../policies/P11-agent-files.md): the policy the ETH study questions.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/writing-for-agents.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/writing-for-agents.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
