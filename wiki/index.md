# Index

Every page of FUNDAMENTO, one line each. Read this first, then open only what you
need. Rules for writing are in [AGENTS.md](../AGENTS.md); what changed is in the
[log](log.md); what is missing is in [Linear](https://linear.app/qimono-workspace/project/fundamento-2c2455df452a)
([how](policies/P13-project-management.md)).

## Policies

Waiting for Albert to merge: [P16 everything is a demo](https://github.com/qimono-repos/fundamento/pull/16),
[P17 one change, one commit](https://github.com/qimono-repos/fundamento/pull/17).

| # | Policy | One line |
|---|---|---|
| P1 | [Language](policies/P1-language.md) | a direction, not a barrier: Lisp by default, Clojure first; other languages with a written reason |
| P2 | [The Q-day game](policies/P2-q-day-game.md) | design as if a quantum computer exists today and everything was harvested |
| P3 | [Fail fast](policies/P3-fail-fast.md) | never a classical fallback |
| P4 | [Always commit, always push](policies/P4-always-commit-push.md) | unpushed work is work not done; never ask, just push |
| P5 | [Naming](policies/P5-naming.md) | meaning first, Esperanto second, mutation third, coolness last |
| P6 | [Writing and teamwork](policies/P6-writing-teamwork.md) | plain prose, "Qimono (TM)", utilities, handoffs |
| P7 | [Domains](policies/P7-domains.md) | qimono.vip for users, qimono.online for services |
| P8 | [Anti-web](policies/P8-non-web-first.md) | we build for non-conventional screens, mobile first; no web apps, landing pages only when dead easy |
| P9 | [Machine roles](policies/P9-machine-roles.md) | every machine is for development unless a role is recorded |
| P10 | [Troubleshooting (TS)](policies/P10-troubleshooting.md) | "TS": maximum autonomy first, blockers second, caveman talk, no teaching until fixed |
| P11 | [Agent files](policies/P11-agent-files.md) | `AGENTS.md` has the content, `CLAUDE.md` is one line pointing to it |
| P12 | [Wiki first](policies/P12-wiki-first.md) | every repository has a `wiki/`; `docs/` is renamed |
| P13 | [Project management](policies/P13-project-management.md) | work is tracked in Linear, never in a file |
| P14 | [MCP out of the box](policies/P14-mcp-out-of-the-box.md) | every group monorepo ships one MCP server and CLI named after it, in a Lisp, answering `summarize_this_project` |
| P17 | [One change, one commit, one why](policies/P17-one-change-one-commit.md): squash each pull request into one commit with a real message. Proposed.
| P15 | [Batteries included](policies/P15-batteries-included.md) | proposed: every new group monorepo ships a pinned, offline local model, at most 4 GB of RAM |
| P18 | [Draw the circuit](policies/P18-draw-the-circuit.md) | a function that builds a circuit shows it in ASCII in its documentation comment |
| P19 | [Python with uv](policies/P19-python-with-uv.md) | uv runs Python, with locked versions, on laptops and in CI |

## Onboarding

- [Day 1 and week 1](onboarding/day-1-and-week-1.md): the checklist for a new teammate.
- [Onboarding brief for any LLM](onboarding/onboarding-Qimono-llm.md): paste it into any model to start it with full context.
- [Kimi playbook](onboarding/kimi-playbook.md): when to call Qwen or Kimi, and how to spend one agent run a day.
- [Kimi as chemistry expert](onboarding/kimi-chemistry-expert.md): instruction box, first message and first task (review FeMoco arena round 0).
- [Qwen as second chemistry expert](onboarding/qwen-chemistry-expert.md): the prompt to paste, and how to use two experts without mixing their answers.
- [Arena roster](onboarding/arena-roster.md): who competes, who judges, and who may see what.
- [Mistral as arena contestant](onboarding/mistral-contestant.md): how to start, and which GitHub box to avoid.
- [Role: key holder](onboarding/role-key-holder.md): who holds the release key, and what they never do.

## Knowledge transfer

- [Knowledge transfer (KT)](knowledge-transfer/knowledge-transfer.md): how something one person knows becomes something we all know.
- [Where things live](knowledge-transfer/where-things-live.md): which repository knows what.
- [How we use git](knowledge-transfer/how-we-use-git.md): the protocol, with diagrams. Read it before your first commit.
- [THE-PORKETO: the front door](knowledge-transfer/the-porketo-door.md): one fixed address that says where the current handoff is.
- [Find the right branch](knowledge-transfer/find-the-branch.md): `trunk` is the default everywhere, no exceptions.
- [Create a repository](knowledge-transfer/create-a-repository.md): one script, born on `trunk`, checked on GitHub.
- [Model hours](knowledge-transfer/model-hours.md): when to call which model; Chinese models work best from 13:00 to 21:00 Paramaribo time.
- [Open the vault in Obsidian](knowledge-transfer/open-the-vault.md): clone, open, write.
- [Repository rollout](knowledge-transfer/repository-rollout.md): which repositories follow P11 and P12 today.

## Culture

- [Mission](culture/mission.md): placeholder, to be written by Albert Gruning.
- [Vision](culture/vision.md): placeholder, to be written by Albert Gruning.
- [Lore](culture/lore.md): the name, the turtle, the h-word, caveman mode.

## Concepts

How we work:

- [Agents first](concepts/agents-first.md): projects an agent with no memory can understand and improve.
- [LLM wiki](concepts/llm-wiki.md): our alternative to RAG, and where it stops working.
- [Writing for agents](concepts/writing-for-agents.md): complete, not long; what the studies say.
- [Skills that guide people](concepts/skills-that-guide-people.md): written for the agent, so that it can guide a person's hands; the watch case.
- [The local model as a scout](concepts/local-model-as-scout.md): AGENTS.md, MCP and a small model, who does what, and what studies measured.
- [Pictures outside the repository](concepts/pictures-outside-the-repo.md): where a photo or sketch lives, is explained and gets discovered; first test on GitHub and WordPress.
- [Zettelkasten](concepts/zettelkasten.md): one idea per page, linked.
- [Memex](concepts/memex.md): the 1945 idea behind both.
- [Teaching mode](concepts/teaching-mode.md): the default of every agent.
- [Single source of truth](concepts/single-source-of-truth.md): each fact in one place, links everywhere else.
- [A URL is an API](concepts/a-url-is-an-api.md): warn the readers before you move, and give them one front door.
- [Model Context Protocol (MCP)](concepts/mcp.md): what it is, why one server per initiative, why Lisp.
- [Wiki rank](concepts/wiki-rank.md): PageRank plus usage hits; the report is [rank.md](rank.md).
- [GTD at Qimono (TM)](concepts/gtd-at-qimono.md): Getting Things Done as concentric circles, run from LANCXU.

What we say and mean:

- [Harvest now, decrypt later](concepts/harvest-now-decrypt-later.md): why post-quantum matters before Q-day.
- [Security framework, not layer](concepts/security-framework-not-layer.md): designed in, not bolted on.
- [Quantum-benchmarked](concepts/quantum-benchmarked.md): the claim we can defend.
- [Trunk-based development](concepts/trunk-based-development.md): how we work, next to Git flow and GitHub flow.
- [Rust documentation that runs](concepts/rust-docs-that-run.md): examples are tests, and what a good comment holds.
- [Lean](concepts/lean.md): proofs that a machine checks, and what they do not tell you.
- [The X-system](concepts/x-system.md): Esperanto letters in ASCII.

## Strategy

- [David with vs Goliath?](strategy/david-vs-goliath.md): our strengths against the giants, the IoT open call, three candidate clients. Brainstorm, not policy.
- [The tipping point](strategy/tipping-point.md): how Qimono (TM) gets chosen by people and agents; Linux, iPhone and ChatGPT lessons, viral loops, one spearhead. Brainstorm, not policy.
- [The checking paradox](strategy/checking-paradox.md): answers get cheap, checking gets scarce; Watt, Lean's Engine Reporter and UL, and our bet. Brainstorm, not policy.
- [Experience is scarce](strategy/experience-is-scarce.md): the same bug gets solved again and again and nobody keeps the answer; leading AIs, and fix records. Brainstorm, not policy.
- [Fauna and flora](strategy/fauna-and-flora.md): break it on purpose, on real machines; first Qiskit run, and where Flutter, ClojureDart and the JVM stand. Brainstorm, not policy.
- [The new SEO](strategy/seo-for-llms.md): how an agent comes to find and choose us; three doors, where we stand, and an empty chair. Brainstorm, not policy.
- [Batteries included](strategy/batteries-included.md): one line to a working project, with its local model; why not Git LFS, what `ollama pull` does. Brainstorm, not policy.

## Off-topic podcast

- [Day 2: Snapdragon day](off-topic-podcast/day-2-snapdragon.md): five-minute guide script for the second Omarchy video, and what day 1 taught us.

## Templates

- [Note](templates/note.md), [Handoff](templates/handoff.md), [TS report](templates/ts-report.md), [Fix record](templates/fix-record.md)

## Skills

- [qimono-naming-game](../skills/qimono-naming-game/SKILL.md): propose or check a name.
