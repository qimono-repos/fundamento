---
title: "Fauna and flora: break it on purpose"
type: strategy
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# Fauna and flora: break it on purpose

Albert's picture: the **fauna** is what Qimono (TM) shows, the mascots, apps and
products. The **flora** is where they live: Windows, macOS and Linux machines, all
in one office. This page is about the flora, and why it may be the opportunity.

## The insight

We put our care into the reproducible lab: Guix, Nix, channels, containers. The
world outside runs `pip install qiskit` on a bare Windows laptop and gets an error.
A machine that cannot break teaches nothing about machines that do. So we keep
**two labs**:

| Lab | Question it answers | Tools |
|---|---|---|
| Reproducible | does it work again, the same way? | Guix, Nix, FIDI |
| Break lab | how does it fail for everybody else? | plain pip, uv, brew, Podman, Docker |

The first is also the control for the second: when a line fails with pip and works
in Guix, the difference is the diagnosis.

## First run, 2026-12-28

The [break lab](https://github.com/qimono-repos/fidi/pull/44) ran 19 lines of old and new Qiskit code
against 14 versions, on one Linux container.

- **1.0 is the big wall.** Ten of the 14 old lines stop there. The other four stop at 2.0.
- **pip says yes and the import says no.** After `pip install -U qiskit` from
  0.45.3, pip reports success and Qiskit refuses to start.
- **Our own record was already out of date.** The static TLS error of 2.6.0 is gone in
  2.6.1. A record needs a retest, not only a date.
- **Import order hides bugs.** On 2.6.0 one order fails and two others work.
- **Names from both sides mean a mixed answer.** A file with `execute` and
  `StatevectorSampler` runs on no version tested. An agent can learn to spot that.

These errors are easy to reproduce, and Qiskit documents its own migrations. That is
no reason to stay out (Albert, 2026-12-28): the pain is real, and a frontend agent
may not even know where to look. **We document the way from this error on this
machine to a working stack, and link to the official page.** The unusual machines
make it harder to copy.

## The matrix

| | pip | uv | Other |
|---|---|---|---|
| Linux x86_64 | done, two versions | **done, 14 versions** | Podman, Docker |
| Windows x86_64 | next | | |
| Windows ARM64 | next, the rarest | | WSL2 |
| macOS | next | | brew |
| Guix, Nix | | next | the control |

One command per machine, and the result is a page. No hand-written tables.

## Where else is the ground fresh?

Read on 2026-12-28. Only the ClojureDart row comes from our own machines.

| Subject | What breaks | For us |
|---|---|---|
| Flutter 3.50 (November 2026) | [refuses older Android build tools](https://docs.flutter.dev/release/breaking-changes/android-build-tool-minimum-versions): AGP below 9.1.1, Gradle below 9.3.1 | **First.** New, common, and ZUMI builds on it |
| ClojureDart on new Dart and Flutter | the newest release hangs with Dart 3.14, [seen by us on 2026-12-17](https://github.com/qimono-repos/fidi/pull/45); we found no other page about it | **Second.** Few users, but nobody else is writing, and we ship on a watch |
| Dart 3.13 | `final` on parameters is an error, which hit generated code | ClojureDart looks safe: its compiler writes no `final` there (read in the source, not run) |
| JDK 26 and 27 | `Thread.stop` removed, warnings when [final fields are changed](https://openjdk.org/jeps/500) | Third. Large, but well documented by others |

**The rule for choosing:** new error, odd machine, no page yet, and we use it
ourselves. JDK fails the third test. Flutter passes the most.

## The old journals

Several hundred notes sleep in our repositories. The word in English is to
**resurface** them. We do not copy them into a wiki: an old note is a **lead**. It
becomes a [fix record](../templates/fix-record.md) only after the error came back
on a real machine and the fix removed it.

## The test

Run the lab on Windows ARM64, on macOS and on one more machine. **Stop if** the three tables
are equal to the Linux one: then the machines add nothing, and only the
installers matter.

## Related

- [Day 2: Snapdragon day](../off-topic-podcast/day-2-snapdragon.md): the same idea on video, one
  machine of the office at a time.
- [Skills that guide people](../concepts/skills-that-guide-people.md): when the machine needs a hand.
- [Experience is scarce](experience-is-scarce.md): why a kept repair has value.
- [The checking paradox](checking-paradox.md): a real run is a check.
- [Fix record template](../templates/fix-record.md): the form of the result.
- [Writing for agents](../concepts/writing-for-agents.md): who reads it.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/fauna-and-flora.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/fauna-and-flora.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
