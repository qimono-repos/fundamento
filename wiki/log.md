# Log

Append-only. One entry per operation: `## [YYYY-MM-DD] op | title`.

## [2026-12-21] refactor | FUNDAMENTO becomes an LLM wiki

Asked for by Albert Gruning, done by Claude. Modelled on
`qimono-repos/mit-x-pro-wiki`.

- **Moved** with history kept: policies, security, naming, onboarding, mission, vision and strategy are now under `wiki/`.
- **Added:** P10, P11 and P12 (proposed), ten concept notes, lore, knowledge transfer pages, templates, index, log, backlog, Obsidian settings, `raw/`.
- **Fixed:** the X-system example (`vizagxo`, not `vizajxo`); "seven policies" in onboarding; the status of P9 (merged on 2026-12-17); one-line summaries of P1 and P4.
- **Different from the model:** relative markdown links instead of wikilinks, so links also work on GitHub; Obsidian templates are on.
- **Left open:** conflicts and gaps are in `backlog.md` (moved to Linear later the same day).

## [2026-12-21] policy | P8 becomes Anti-web

Asked for by Albert Gruning: no web apps; landing pages only when dead easy, on WordPress, mobile-first; "beyond the web" is never a grouping.

## [2026-12-21] refactor | The backlog moves to Linear

- **Moved:** the 12 items of `wiki/backlog.md` became QIM-33 to QIM-45 in the new Linear project FUNDAMENTO (Mission and Vision are now two issues). The file is deleted.
- **Added:** P13, project management (proposed).
- **Adopted:** P10, P11 and P12, merged in pull request #4.

## [2026-12-21] refactor | Groups, initiatives and monorepos

- Five groups, each one Linear initiative and one monorepo: FIDI, Kad-VANTEJO, BORSO, MARKO, TROVU.
- P13 now explains groups, projects with an end, and one Claude chat per project.
- Repository map and rollout updated; lore gains Kad-VANTEJO.

## [2026-12-23] ingest | GTD at Qimono (TM)

- New concept page with the concentric circles picture: FUNDAMENTO, LANCXU, next actions, projects, waiting for, maybe later, incubator.
- P13: LANCXU is the launch pad; GitHub issue sync moves to `qimono-repos/lancxu`.
- Wording: Qimono (TM) is a startup, not a company.
- Weekly review: once per ISO week, non-negotiable; the day is negotiable. LANCXU is public.

## [2026-12-23] policy | P14 MCP out of the box (proposed)

- Every project ships an MCP server named after the project; every server answers `summarize_this_project` (`/mcp__<project>__summarize_this_project`). Reference: FIDI (fidi#42). From LANCXU issue #4 / QIM-54.
- P14: one MCP server and CLI per group monorepo, named after it; member servers (e.g. PROXORA) stay.

## [2026-12-23] ingest | MCP concept, wiki rank, guardian rule

- New: concepts/mcp.md (what MCP is, one server per initiative, why Lisp, mission and vision).
- New: concepts/wiki-rank.md, tools/wiki-rank.bb (Babashka), hits.tsv and the generated rank.md.
- AGENTS.md: guardian of FUNDAMENTO (insight, links, wiki before web, rank at the end); Query logs hits.
- Every wiki page ends with "Was this useful?" (useful, outdated, incomplete, other); `wiki-rank.bb --harvest` turns ticks into hits and flags.

## [2026-12-23] ingest | The tipping point

- New strategy page: how Qimono (TM) gets chosen by people and agents. Linux, iPhone and ChatGPT lessons; Gladwell, Chen, Dixon, Centola; Albert's five ideas tested; viral loops; one spearhead (FIDI recipe + Q-ready badge). Experiments filed in the LANCXU incubator.
- Tipping point: Omarchy case study (opinionated, one of us, own ethics); agents as the audience (x402, the arena, Python vs Lisp, what LLMs notice); B moves up as the agent-side spearhead.

## [2026-12-26] add | Onboarding brief for any LLM

- New page `onboarding/onboarding-Qimono-llm.md`: one file to paste into any model. Linked from the index.

## [2026-12-26] add | Find the right branch

- A new AI teammate guessed `main` and `master` and never tried `trunk`. New page `knowledge-transfer/find-the-branch.md`; the README and the LLM brief now state the branch first.
- Same day, breaking change: `trunk` is the default branch of every repository, no exceptions. The list of repositories still on `main` is gone from the page on purpose.

## [2026-12-26] add | Create a repository

- New page `knowledge-transfer/create-a-repository.md`: every new repository is born on `trunk`, with the `new-repo` script from dotfiles. Linked from the index and from find-the-branch.

## [2026-12-26] add | Kimi playbook

- Kimi joined on the free plan. New page `onboarding/kimi-playbook.md`: who to call (Qwen or Kimi), the daily loop, four run cards, and the instructions to paste.
- The trunk emergency is closed. Enough work done, back to the fun part.
## [2026-12-24] ingest | Tipping point, batch 2

- LLM prestige, workarounds, iPhone and GPT-3 rethought (critical mass), cooperation over smallness, the campus domino, fear as overstory, batteries included; seven Linear issues (QIM-55 to QIM-61).
- 2026-12-26: tipping point, anthropology lesson redone in depth (niches, introgression, population size, tolerance, Dunbar); AGENTS.md rule "Depth or delegate"; new template wiki/templates/expert-prompt.md.
- 2026-12-26: tipping point, who could co-own the FeMoco arena (roles, candidates with sources, order of play).
- 2026-12-26: onboarding page for Kimi as chemistry expert (instruction box, first message, round 0 review task).
- 2026-12-26: Qwen becomes the second chemistry expert (independent answers, never shown to each other); new page knowledge-transfer/model-hours.md with a daily rhythm, after Kimi refused us at 23:23.
- 2026-12-27: Kimi and Qwen become the first arena contestants (chemistry, Qiskit code and paper); Claude judges and does not compete. A judge that competes is not a judge.
- 2026-12-27: Mistral joins as arena judge; new roster page; Sarvam (India) invited as a contestant. Lesson: something a rival cannot see today is luck, a private repository is a wall.
- 2026-12-27: Mistral changes from judge to contestant, Gemini takes the judge's seat; round 1 becomes open book for every team.
- 2026-12-27: new concept page Lean (proofs a machine checks, and what they do not tell you), after Albert asked for it in our canon; the arena now asks every team for `proof.lean`. Lesson: a proof covers the step from assumptions to conclusion, never the assumptions.
- 2026-12-27: JUGXEJO created, the arena's private court, inside the Kad-VANTEJO initiative (Linear P-QIM-16). Lesson: a member belongs in its monorepo unless its privacy differs; privacy is per repository, never per folder.
- 2026-12-27: the arena roster now records which research mode each contestant used. Kimi's closest one is called Academic Data.
- 2026-12-27: the arena roster records model version and effort too. Qwen: Qwen4-Max, Deep Research, Advanced.

## [2026-12-28] add | Batteries included

- New page `strategy/batteries-included.md`: two doors (use it, build it), why not Git LFS, how `ollama pull` works, the `<group>u pull` design, and the 2027 package wishlist (QIM-72, QIM-73). Lesson: a post-quantum-only server also locks out strangers with a stock Mac or Windows; a public installer needs integrity, not secrecy.
- Same day: the page now explains why published model sizes disagree (same label, different converter, different bytes) and adds two one-liner rules learned from fixing `fleet/install`. Lesson: a name is a promise, a hash is a fact.

## [2026-12-28] add | The checking paradox

- New page `strategy/checking-paradox.md`, and Albert's answers in the tipping point. Lesson: the arena, FIDI, Lean and quantum-benchmarked are one product seen from four sides: checking.

## [2026-12-28] add | Experience is scarce

- New pages `strategy/experience-is-scarce.md`, `concepts/writing-for-agents.md`, `templates/fix-record.md`. Lesson: we fixed the Qiskit 2.6 import error on release day and buried it in a table cell; a repair nobody can find is a repair everybody repeats.

## [2026-12-28] add | Fauna and flora

- New page `strategy/fauna-and-flora.md`: a break lab next to the reproducible one. Lesson: our first fix record was out of date on the day we wrote it, because upstream had fixed the bug; retest before you publish.

## [2026-12-28] add | Skills that guide people

- New page `concepts/skills-that-guide-people.md`, and a correction in `fauna-and-flora.md`: good official documentation is no reason to stay out. Lesson: put the diagnosis in a program and the conversation in the model.

## [2026-12-28] decide | A local model, always

- Albert: every Qimono (TM) project ships with a local model. Noted in `strategy/batteries-included.md` and `concepts/skills-that-guide-people.md`. Lesson: offline, a small model needs the wiki on disk next to it.

## [2026-12-28] add | The local model as a scout

- New page `concepts/local-model-as-scout.md`. Lesson: AGENTS.md is a poor map and a good rule book; a 2B model that reads for a big one cut its cost to a third in one study, but only with a short instruction file.

## [2026-12-28] add | The new SEO

- New page `strategy/seo-for-llms.md`. Lesson: our best ranked page is the description of a pull request; nobody holds Qiskit on a watch.

## [2026-12-28] add | Pictures outside the repository

- New page `concepts/pictures-outside-the-repo.md`. Lesson: storing, explaining and discovering are three jobs; and look at the published page, because the theme repainted our sketch.

## [2026-12-28] fix | Say what it is

- Albert: "Design sketch, not a photo" denies something nobody claimed. Lesson: a label says what the thing is, and a good picture needs no disclaimer.

## [2026-12-28] note | Explanations go in the wiki

- Albert: use the wiki and linked notes for the Iron Pair, with no README in its code folder. Added as an example to [Zettelkasten](concepts/zettelkasten.md).

## [2026-12-28] policy | P18 draw the circuit, P19 Python with uv

- Asked for by Albert Gruning. Pull requests [19](https://github.com/qimono-repos/fundamento/pull/19) and [20](https://github.com/qimono-repos/fundamento/pull/20). First uses in FIDI: pull requests 47 and 48.
- Finding: in our test of pip 26.3.1 against uv 0.13.12, the first import took the same time with both.

## [2026-12-28] note | Rust documentation that runs

- New page [Rust documentation that runs](concepts/rust-docs-that-run.md), from FIDI pull request 49 and dotfiles pull request 4. P18 and P19 are merged and in the index.
- Finding: write one block, read it back, does not catch a counterfeit SD card that wraps around.

## [2026-12-28] decision | Merged branches are deleted, in the whole startup

- "Automatically delete head branches" is on in the 18 repositories with activity in the last six months. Archived ones are read-only.
- Albert: FUNDAMENTO policies are startup policies. Lesson: a decision made here covers every repository, so do not ask which ones.

## [2026-12-28] add | How we use git

- Asked for by Albert Gruning: [the protocol](knowledge-transfer/how-we-use-git.md) and [the idea](concepts/trunk-based-development.md), compared with Git flow and GitHub flow. Linked from both onboarding pages.
