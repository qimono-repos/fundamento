![FUNDAMENTO — the manifesto, policies and onboarding of Qimono](assets/fundamento-logo.jpg)

# FUNDAMENTO

**The manifesto, policies and onboarding of Qimono (TM).**

Start here if you are joining Qimono (TM), human or AI teammate. Everything
we build (FIDI, ARANGXU, TORCXO, ELSTARU and the rest) stands on the rules in
this repository.

## About the name

**Fundamento** is the Esperanto word for *foundation*: the root **fundament-**
(foundation, base) plus the noun ending **-o**. No X-system letters are
needed; the word is already clean ASCII.

The name is also a deliberate reference. *Fundamento de Esperanto* is the
1905 book by L. L. Zamenhof that fixed the basic grammar and vocabulary of
Esperanto: a foreword, a grammar, a set of exercises and a universal
dictionary. In August 1905 the first World Esperanto Congress, in
Boulogne-sur-Mer, adopted the Declaration of Boulogne, whose fourth point made
the Fundamento the only basis of the language, binding for every Esperantist
and closed to changes. The language could keep growing around it, but never
by rewriting its base. That is how Esperanto avoided the fate of Volapük, an
earlier language that fell apart under constant revision.

Our FUNDAMENTO borrows that idea: a small, stable base that every Qimono (TM)
project agrees to. Projects grow on top of it; nobody quietly rewrites it.
Changes happen in the open (see "Changing FUNDAMENTO" below).

## About the picture

The art above is decorative, and it fits: an old world-image puts the Earth on
elephants and the elephants on a turtle, the thing that holds everything else
up. In our security work the same question is the most important one: what
does the whole chain of trust finally rest on? (Our answer is in the Q-day
game: an ML-DSA key on an offline SD card and a fingerprint on paper.)

## Mission and vision

The official Qimono (TM) [Mission](Mission.md) and [Vision](Vision.md) live in
this repository (placeholders for now).

## The policies

| # | Policy | One line |
|---|---|---|
| P1 | [Language](policies/P1-language.md) | Lisp where Lisp can go, Python only where nothing else can |
| P2 | [The Q-day game](security/q-day-game.md) | design as if a quantum computer exists today and everything was harvested |
| P3 | [Fail fast](policies/P3-fail-fast.md) | never a classical fallback |
| P4 | [Always commit, always push](policies/P4-always-commit-push.md) | uncommitted work is work not done |
| P5 | [Naming](naming/README.md) | meaning first, Esperanto second, mutation third, coolness last |
| P6 | [Writing and teamwork](policies/P6-writing-teamwork.md) | plain prose, "Qimono (TM)", handoffs |
| P7 | [Domains](policies/P7-domains.md) | qimono.vip for users, qimono.online for services |
| P8 | [Non-web first](policies/P8-non-web-first.md) | the first release of a full-stack app ships on a non-web screen |
| P9 | [Machine roles](policies/P9-machine-roles.md) | every machine is a development machine unless a role is recorded; the neo is the first dedicated server |

## Strategy notes

Brainstorm notes that are not policies (yet):

- [David vs Goliath](strategy/david-vs-goliath.md): our strengths against the giants, security framework (not layer), the IoT open call, Nextcloud governance, three candidate local clients

## Onboarding

- [Day 1 and week 1](onboarding/README.md)
- [Roles](onboarding/roles/) (the first one: [key holder](onboarding/roles/key-holder.md))
- AI teammates: read [AGENTS.md](AGENTS.md) first.

## Where things live

| Repository | What it is |
|---|---|
| `qimono-repos/fundamento` | this: rules and onboarding |
| `qimono-repos/fidi` | FIDI, the quantum-ready Guix package suite, with ARANGXU inside |
| `qimono-repos/dotfiles` | the fleet: machines, the Guix lobby, SSH and TLS settings |

This repository uses **SHA-256 Git object IDs** (chosen at creation, it cannot
change). Git's default SHA-1 has known classical collision attacks; a policy
repository about trust should not identify its own history with it. You need
Git 2.29 or newer to clone it.

## Changing FUNDAMENTO

Like its namesake, FUNDAMENTO is meant to be stable. To change a policy, open
a pull request that says what changes and why; Albert Gruning decides. Every
change is dated in the policy file (Paramaribo time, UTC-3).

## Licence

AGPL-3.0-or-later, like the rest of Qimono (TM) (see [LICENSE](LICENSE)).
