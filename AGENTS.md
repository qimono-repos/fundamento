# AGENTS.md

Rules for AI teammates (and humans) working in any Qimono (TM) repository, and
the schema of this wiki.

> **TS first.** If the human says "TS", "ts now", "troubleshooting" or anything
> close, stop here and follow [P10](wiki/policies/P10-troubleshooting.md) at once:
> ask for the most agentic execution mode before anything else.

## What this repository is

FUNDAMENTO is the knowledge base of Qimono (TM): onboarding, knowledge transfer,
culture (lore, mission, vision), policies and the internal wiki. It is markdown,
not a software project. Small self-contained snippets are fine; projects live in
their own repositories.

It is an [LLM wiki](wiki/concepts/llm-wiki.md) of
[Zettelkasten](wiki/concepts/zettelkasten.md) notes, and an Obsidian vault.

## Rules in every Qimono (TM) repository

**These are startup policies.** A decision made here covers every Qimono (TM) repository, new
and old. Apply it everywhere it fits, and do not ask which repositories it is for. "Every
repository", for settings and clean-ups, means those with activity in the last six months.

1. Follow the policies: P1 (language), P2 (Q-day game), P3 (fail fast),
   P4 (always commit, always push), P5 (naming), P6 (writing), P7 (domains),
   P8 (anti-web), P9 (machine roles), P10 (troubleshooting),
   P11 (agent files), P12 (wiki first), P13 (project management),
   P14 (MCP out of the box), P18 (draw the circuit), P19 (Python with uv).
   All are in [wiki/index.md](wiki/index.md).
2. Never commit secrets. Never add a classical fallback.
3. Commit author for Claude: `Claude_at_Qimono <claude@qimono.vip>`.
4. Teach by default: explain what you did and why. The only pause is TS.
5. End substantial work with a [HANDOFF](wiki/templates/handoff.md).
6. If a repository has no `AGENTS.md`, `CLAUDE.md` or `wiki/`, open the pull
   request that adds them (P11, P12). A monorepo with no MCP server, or one
   without `summarize_this_project`, gets a Linear issue (P14).
7. `trunk` is the default branch of every repository, no exceptions. One that
   opens on `main` or `master` is a bug: tell Albert and move it
   ([find the right branch](wiki/knowledge-transfer/find-the-branch.md)).
8. Create a new repository only with the `new-repo` script, so it is born on
   `trunk` ([create a repository](wiki/knowledge-transfer/create-a-repository.md)).

## The three layers of this vault

| Layer | Path | Who writes it |
|---|---|---|
| Raw sources | `raw/` | nobody, once a source has arrived |
| Wiki | `wiki/` | agents, reviewed by people |
| Schema | `AGENTS.md` (this file) | people; agents propose changes by pull request |

| Folder in `wiki/` | Holds |
|---|---|
| `policies/` | the rules, one file each, `PN-name.md` |
| `onboarding/` | first days, and one page per role |
| `knowledge-transfer/` | how knowledge moves, and where it lives |
| `culture/` | mission, vision, lore |
| `concepts/` | one idea per page |
| `strategy/` | brainstorms that are not policy yet |
| `templates/` | shapes to copy |

## Conventions

- File names: lowercase kebab-case, no spaces. Policies keep the `PN-` prefix.
- Frontmatter: `title`, `type`, `status`, `created`, `updated`.
- Open with two sentences that say what the page is. End with `## Related`, and
  say why each link is there.
- Relative markdown links, not `[[wikilinks]]`: they work in Obsidian, on GitHub
  and for every agent.
- Cite where a claim comes from. Never invent mission, history or numbers.
- The repository is public. No secrets, no personal data.

## Guardian of FUNDAMENTO

Every agent that touches this repository is its guardian:

1. **Leave insight, not only content.** Every change adds at least one useful
   explanation, connection or lesson to the wiki, not just the requested text.
2. **Link generously.** Every new page links to at least three related pages and
   is linked from at least one; a page nobody links to is an orphan.
3. **Wiki before web.** Look here first, log hits, and file web findings back.
4. **Rank at the end.** Run `bb tools/wiki-rank.bb --harvest > wiki/rank.md`,
   fix any orphan it lists, and act on pages readers flagged.
5. **Depth or delegate.** When a topic is outside your depth (anthropology,
   history, a market, law), do not repeat the first popular summary. Research
   it properly, or hand it to another model as a short-term expert with
   [the expert prompt](wiki/templates/expert-prompt.md), and file what comes
   back. Surface knowledge is not useful; entrepreneurship needs knowledge
   from entrepreneurs and specialists, not only developer advice.
6. **Every page ends with "Was this useful?"**, copied from
   [the note template](wiki/templates/note.md).

## Operations

**Query.** Read `wiki/index.md`, open only the pages that can answer, and answer
with links to them. If the answer is worth keeping, file it as a page. Log one
line per page used in `wiki/hits.tsv` (`source` = `wiki`); if you had to search
the web instead, log `web` and file what you found. The wiki wins every time it
answers before the web does ([wiki rank](wiki/concepts/wiki-rank.md)).

**Ingest.** Put the source in `raw/`. Read it. Update every page it changes, add
new notes, then update `wiki/index.md` and append to `wiki/log.md`.

**Lint.** Look for broken links, orphans, contradictions, stale statuses and
pages missing from the index. Fix what is mechanical. Create
a Linear issue for the rest.

**Remind.** At the start of a session here, read the open issues of the
[FUNDAMENTO project in Linear](https://linear.app/qimono-workspace/project/fundamento-2c2455df452a).
If the conversation touches one, say so and offer to close it. Never keep a backlog
or a to-do list in a file ([P13](wiki/policies/P13-project-management.md)).

Log entries start with `## [YYYY-MM-DD] op | title`, so
`grep "^## \[" wiki/log.md` lists them.

## Changing things

- **Policies, mission, vision and this file:** branch and pull request. Albert Gruning decides.
- **Everything else in `wiki/`:** commit and push to `trunk`.

Why a wiki at all: [wiki/README.md](wiki/README.md).
