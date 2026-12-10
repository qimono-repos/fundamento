---
name: qimono-naming-game
description: "Qimono naming rules for projects and roles. Use when choosing or validating names for new Qimono repositories, mascots, or internal tools. Enforces Esperanto roots, meaning-first, and ASCII compatibility."
type: knowledge
lifecycle: active
---

# Qimono Naming Game

Rules for naming Qimono projects, roles, and repositories.

## Core Rules

1. **Meaning first** — the name must clearly communicate the purpose.
2. **Esperanto second** — prefer Esperanto roots when they fit cleanly.
3. **ASCII compatibility** — names must be clean ASCII. No X-system letters that require special characters.
4. **Mutation third** — small deliberate twists are allowed if they improve memorability or create a wink (e.g. a CSS reference).
5. **Coolness last** — never sacrifice clarity for cleverness.

## ASCII / X-system Rule

Esperanto uses the X-system (or h-system) for letters that do not exist in basic ASCII:
- ĉ → cx or ch
- ĝ → gx
- ĥ → hx
- ĵ → jx
- ŝ → sx
- ŭ → ux

**Rule**: if a preferred Esperanto word requires an X-system letter, either:
- Choose a different Esperanto root that is already clean ASCII, or
- Explicitly use the X-system form and document it (e.g. `vizajxo` instead of `vizaĝo`).

Example: we rejected `vizaĝo` in favor of checking `vizajxo` for ASCII safety. `stilo` needed no conversion.

## Current Family Examples

| Name | Source | Notes |
|------|--------|-------|
| FUNDAMENTO | Esperanto “foundation” | Clean ASCII, deliberate reference to Zamenhof’s Fundamento |
| STILo | Esperanto “style” | Clean ASCII + CSS wink |
| FIDI | — | Existing package suite |
| TORCXO | — | Existing engine |
| PROXORA | — | Existing predictor |

## When Naming

1. State the intended meaning in plain language.
2. Propose 3–5 Esperanto-rooted candidates.
3. Check each for ASCII cleanliness.
4. Note any wink or secondary meaning.
5. Recommend one and explain why.
