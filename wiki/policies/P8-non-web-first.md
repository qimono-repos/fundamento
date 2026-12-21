---
title: "P8. Non-web first"
type: policy
status: adopted
created: 2026-12-13
updated: 2026-12-21
---

# P8. Non-web first

Adopted 2026-12-13 (Paramaribo, UTC-3).

The first release of every Qimono (TM) full-stack app ships on a
non-conventional screen, never on the web.

## What counts

First-release screens, any of:

- mobile phone or tablet (Android, iOS, iPadOS);
- wearable (watch, ring, band);
- headset or glasses (XR);
- TV platforms: Amazon Fire TV on Vega OS, Apple TV, Android TV.

A web frontend can come later, as a second target. It is never the first one.

## Why

- **Where Qimono (TM) is strong.** Mobile is a Qimono (TM) priority and the
  team's background (Kotlin, Swift, React Native, .NET MAUI, mobile-only
  development).
- **Early platforms reward early builders.** New screens (Vega OS, spatial
  computing, wearables) have few apps. Being first there is visible; being one
  more web dashboard is not.
- **It forces good architecture.** A native screen cannot lean on a web
  server for everything. The engine has to be a real library (for example a
  Rust core behind a C ABI), which then serves every other target too.

## How to apply it

1. Name the first-release screen in the project README, for example
   "first screen: Android tablet, then Fire TV on Vega OS".
2. Keep the engine portable: no UI logic in it, a stable API (C ABI, MCP or a
   bridge) that any frontend can call.
3. Web code may exist for tooling or tests, but the first published release
   is the non-web app.

## On record

| Project | First screen | Next |
|---|---|---|
| FIDI app (proposal `fidi/wiki/proposals/rust-sim-core.md`) | Android tablet (React Native) | Fire TV on Vega OS, then iPad |
| ELSTARU | foldable phone | |

## Related

- [P1. Language](P1-language.md): ClojureDart reaches phones and watches.
- [David vs Goliath](../strategy/david-vs-goliath.md): early platforms as an advantage.
