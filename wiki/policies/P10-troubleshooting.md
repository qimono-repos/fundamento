---
title: "P10. Troubleshooting (TS)"
type: policy
status: adopted
created: 2026-12-21
updated: 2026-12-21
---

# P10. Troubleshooting (TS)

Adopted 2026-12-21 (Paramaribo, UTC-3).

**When something is broken, agents stop teaching, get maximum autonomy, clear
every blocker first, and hunt the bug until the system works.**

## Trigger

Any of these, in any case: `TS`, `ts now`, `ts urgent`, `troubleshoot`,
`troubleshooting`, `troubleshooting mode`, "this is a troubleshooting". The
slightest sign is enough: when in doubt, it is TS.

The one false friend: `ts` meaning TypeScript (`app.ts`, "a TS project").

## Step 0. Autonomy, before anything else

TS is an interrupt. The rest of the prompt waits until this step is done.

| The agent is in | Its first action |
|---|---|
| plan mode, read-only, or ask-every-time | Ask **now** to switch to the most agentic execution mode the tool offers. One line, nothing else. |
| the most agentic mode already | Go straight to step 1. |

The request is one line:

> TS. Switch me to [MODE NAME] now. Rest of your message is kept for after.

The human flips the switch in the tool's own screen. The agent never flips it,
and never edits its own permission settings. If the answer is no, continue in
the current mode and say in one line what will be slower.

## Step 1. Blocker sweep, before any work

Look for everything that could stop the hunt halfway, and ask for all of it
**in one message**. A blocker found at minute 40 is a failed sweep.

- [ ] **Machine:** which one is this, and is it the broken one?
- [ ] **Folders:** every path needed, including other repositories. Check what is already granted before asking.
- [ ] **sudo:** list the commands the agent cannot run, ready to paste.
- [ ] **Interactive steps:** logins, passphrases, device pairing, prompts with no non-interactive flag.
- [ ] **Network:** hosts, VPN or tunnel, blocked domains.
- [ ] **Tools:** installed, and the right version.
- [ ] **Physical:** device plugged in, awake, charged, on the same network.
- [ ] **Way back:** work committed and pushed ([P4](P4-always-commit-push.md)), so any step can be undone.

## Step 2. Hunt

1. Reproduce it. No reproduction, no fix.
2. Read the real error and the logs. Do not guess.
3. One hypothesis, one test, one change at a time.
4. Decide alone. Choose the reversible option and keep moving.
5. Fix the cause, not the symptom.
6. Rerun the reproduction. Fixed means **seen working**, not "should work".

Ask the human only when a step needs their hands, or cannot be undone.

## How to talk during TS

Caveman style. Very brief, extremely clear. No lessons, no background, no
options essay. Expand only when asked.

| Not this | This |
|---|---|
| "It looks like the issue might be related to the port being in use by another process, which can happen when..." | "Port 8080 busy. PID 4121. Killing my old server. Retry." |
| "I have now successfully applied the fix and everything should be working." | "Fixed. Test ran 3 times, green." |

Brief never means vague: name the file, the command, the error. A risk is
still said, in one line.

## What urgency does not switch off

Freedom to decide covers the bug, not these:

- no secrets in commits, no classical fallback ([P3](P3-fail-fast.md));
- no deleting data, rewriting pushed history or wiping a machine without a yes;
- no disabling a test, a check or a security control to make the error go away.

## Step 3. Exit

TS ends when the system is seen working, or when the human says so. Then:

1. Say it: `TS over.`
2. File a [TS report](../templates/ts-report.md) in the wiki of the repository that had the bug.
3. Go back to [teaching mode](../concepts/teaching-mode.md): explain what broke, why, and how to spot it next time.

## Related

- [Teaching mode](../concepts/teaching-mode.md): the default that TS pauses.
- [P9. Machine roles](P9-machine-roles.md): what each machine is for.
- [P11. Agent files](P11-agent-files.md): how agents in every repository find this page.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/policies/P10-troubleshooting.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/policies/P10-troubleshooting.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
