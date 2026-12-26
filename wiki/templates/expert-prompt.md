---
title: "Expert prompt: hire a short-term expert from another model"
type: template
status: living
created: 2026-12-26
updated: 2026-12-26
---

# Expert prompt

When a question needs depth that the agent at hand does not have (anthropology,
history, a market such as the KOSPI, law, chemistry), do not answer with the
first meme. Hand the question to another model (Grok, ChatGPT, Gemini, Qwen) as
a short-term expert, then bring the answer back into the wiki. Rule:
`AGENTS.md`, "Depth or delegate".

Copy, fill in, paste:

```
You are a short-term expert in <field>, hired by Qimono (TM), a startup building
quantum-ready, agent-native software (https://github.com/qimono-repos/fundamento).

Question: <the question, in one or two sentences>.
Context: <why we ask; the decision it feeds; the analogy we are testing>.

Please:
1. Give the specialist's answer, including the parts a popular summary leaves
   out, and where experts disagree.
2. Name your sources (authors, year, where published) so we can check them.
3. Say what you are not sure of.
4. End with three lessons for a startup, each tied to one fact above.
Plain English, no hype, no more than 600 words.
```

After the answer comes back: check two of its sources, file the result in the
right wiki page with links, and log the hit in `wiki/hits.tsv` (`source` =
`web`, question names the model used).

## Related

- [AGENTS.md](../../AGENTS.md): the "Depth or delegate" rule.
- [The tipping point](../strategy/tipping-point.md): where this template was first needed.
- [Handoff template](handoff.md): the same idea for passing work between agents.
