---
title: "P8. Anti-web"
type: policy
status: adopted
created: 2026-12-13
updated: 2026-12-21
---

# P8. Anti-web

Adopted 2026-12-13 as "Non-web first" (Paramaribo, UTC-3). Strengthened to
"Anti-web" 2026-12-21.

**Qimono (TM) is an anti-web startup.** We build for non-conventional screens,
mobile first. We do not build web apps.

## The rule

1. **Every product ships on a non-conventional screen.** It is mobile-first and
   mobile-friendly by design, never a web page squeezed onto a phone.
2. **No web apps.** A dashboard, portal or SaaS front end is not a Qimono (TM)
   target, not even as a second release.
3. **The one exception: landing pages,** and only when they are dead easy. Use
   WordPress on purpose: it is boring, cheap and someone else's problem.
4. **Even the exception is mobile-first:** thumb-friendly, readable on a phone,
   tested on a phone first. Example: the `qimono-qc-wiki.grok.me` research page
   steers its 3D chemistry simulation with a thumb-sized remote control.
5. **"Beyond the web" is never a category.** Every Qimono (TM) product is beyond
   the web, so it cannot be used to group projects, initiatives or repositories.
   Group by meaning instead (P5).

## What counts as a screen

Any of:

- mobile phone, tablet or foldable (Android, iOS, iPadOS);
- wearable (watch, ring, band);
- headset or glasses (XR);
- TV platforms: Amazon Fire TV on Vega OS, Apple TV, Android TV;
- the terminal and agents: a command-line tool or an MCP server is a fine
  interface, and often the first one.

## Why

- **Where Qimono (TM) is strong.** Mobile is the team's background (Kotlin,
  Swift, React Native, .NET MAUI, ClojureDart).
- **Early platforms reward early builders.** New screens (Vega OS, spatial
  computing, wearables) have few apps. Being first there is visible; being one
  more web dashboard is not.
- **It forces good architecture.** A native screen cannot lean on a web server
  for everything. The engine has to be a real library (for example a Rust core
  behind a C ABI), which then serves every other target too.

## How to apply it

1. Name the first screen in the project README, for example
   "first screen: Android tablet, then Fire TV on Vega OS".
2. Keep the engine portable: no UI logic in it, a stable API (C ABI, MCP or a
   bridge) that any frontend can call.
3. Web code may exist for tooling, tests or a dead-easy landing page. If you
   catch yourself building a web app, stop and ask which screen it should be.

## On record

| Project | First screen | Next |
|---|---|---|
| FIDI app (proposal `fidi/wiki/proposals/rust-sim-core.md`) | Android tablet (React Native) | Fire TV on Vega OS, then iPad |
| ELSTARU | foldable phone | |

## Related

- [P1. Language](P1-language.md): ClojureDart reaches phones and watches.
- [David vs Goliath](../strategy/david-vs-goliath.md): early platforms as an advantage.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P8-non-web-first.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P8-non-web-first.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
