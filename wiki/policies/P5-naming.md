---
title: "P5. Naming"
type: policy
status: adopted
created: 2026-12-09
updated: 2026-12-21
---

# P5. Naming

The canonical reference is the naming game dossier (`the-naming-game-002.pdf`,
kept in the Qimono (TM) project files).

**Sticky-note rule: meaning first, Esperanto second, mutation third, coolness last.**

## Rules

1. **Meaning:** define the human, mathematical or product metaphor; ignore frameworks and vendors.
2. **Semantic field:** list nearby verbs, nouns, actions and metaphors.
3. **Esperanto:** search real roots before inventing syllables (check on vortaro.net).
4. **ASCII / X-system:** names must be clean ASCII. When an Esperanto letter needs the X-system, either choose a different root that is already clean ASCII, or explicitly use the X-system form and document it (cx, gx, hx, jx, sx, ux for ĉ, ĝ, ĥ, ĵ, ŝ, ŭ). Example: we considered `vizaĝo` but would have written `vizagxo`; `stilo` needed no conversion.
5. **Mutate:** bend or combine the root without losing its ancestor.
6. **Test:** say it aloud, write it in uppercase, put it after "I'm working on...".
7. **Ecosystem:** it should feel like a sibling of TORCXO, THE-SPHERO, FORGXU, FUNDAMENTO, STILo, THE-PORKETO.

Product form: `PRODUCT by Qimono (TM)`, not `Qimono-Product-Name`.

## Operational skill

The day-to-day rules used by AI teammates live in the skill:

- [qimono-naming-game](../../skills/qimono-naming-game/SKILL.md)

Use that skill when proposing or validating a new name.

## Family examples

| Name | Root | Meaning |
|---|---|---|
| TORCXO | torĉo | torch |
| FIDI | fidi | to trust |
| ARANGXU | aranĝi | to arrange |
| FUNDAMENTO | fundamento | foundation; also the 1905 *Fundamento de Esperanto* |
| STILo | stilo | style (CSS wink; clean ASCII) |

## When naming a new project

1. State the intended meaning in plain language.
2. Propose 3–5 Esperanto-rooted candidates.
3. Check each for ASCII cleanliness (apply the X-system rule above).
4. Note any wink or secondary meaning.
5. Recommend one and explain why it fits the family.
6. The team win the game when consensus is reached.
7. Consensus is vertical (propose names until you convince your leader; your leader should convince her/his leader)
8. The product of the game is a new GIT repository, only then the game finish.

## Related

- [The X-system](../concepts/x-system.md): writing Esperanto letters in ASCII.
- [Lore](../culture/lore.md): what the names and pictures mean.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P5-naming.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P5-naming.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
