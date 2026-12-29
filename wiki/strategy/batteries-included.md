---
title: "Batteries included: one line to a working project"
type: strategy
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# Batteries included: one line to a working project

How a Qimono (TM) project reaches someone's machine with everything working,
its small local model included. Brainstorm, not a policy: Albert decides what
becomes P15 ([QIM-57](https://linear.app/qimono-workspace/issue/QIM-57)).

> **Decided by Albert, 2026-12-28:** Qimono (TM) always ships with a local model. It is a
> characteristic of the startup, not an option to test away. The reason is real life: when
> the internet fails, a developer is stuck. What is still open is which model, how it
> travels and how good it must be (QIM-57). Its first job: [the scout](../concepts/local-model-as-scout.md).

## The goal

Albert, 2026-12-28: whoever gets the project should have all of it working as
soon as possible. Git LFS felt wrong for models, `ollama pull` felt right, and
bare Git may not be the best front door at all. In 2027 we can do better.

## Two doors

| Door | For | How |
|---|---|---|
| **Use it** | people and agents who want the tool | `curl -fsSL https://qimono.online/fidi \| bash` |
| **Build it** | contributors, people and agents | `git clone`, then the same script from inside the clone |

Git is not the ugly part. Asking a *user* to use Git is. Both doors run the same
script, so there is one path to test.

## Why not Git LFS

- On GitHub Free, LFS includes 10 GiB of downloads a month, and every clone
  counts against the **owner**, forks included
  ([GitHub](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)).
  With a 3 GB model, that is about three clones a month. Going viral would
  break it, which is the opposite of what the
  [tipping point](tipping-point.md) needs.
- Hugging Face outgrew it too: it moved its Hub from LFS to Xet, which splits
  files into chunks and only moves the ones that changed
  ([Hugging Face](https://huggingface.co/blog/migrating-the-hub-to-xet)).

## What `ollama pull` really does

It is the way Docker moves images, used for models:

1. Turn the name (`gemma4:e2b`) into an address in a registry.
2. Download a **manifest**: a short JSON list of files, each with its size and SHA-256.
3. Skip every file already on disk. The hash is the file's name, so the same
   file is never downloaded twice.
4. Download the rest, check each hash, and only then say "success".

The lesson: **the repository carries the recipe, not the cake.** A few lines
with a hash live in Git; gigabytes live somewhere built for them. Pinning a
model by tag alone is not enough, because a tag can move and a hash cannot.

## The design: `<group>u pull`

Each group already has a command under the U rule
([P14](../policies/P14-mcp-out-of-the-box.md)), so it gets one more verb:

```sh
fidu pull     # fetch the model this project pins, check it, say ready
```

- **A lock file in the repository**, `models.edn`: name, address, size, SHA-256,
  licence. Changing the model is a normal pull request.
- **One shared store**, `~/.qimono/models/`, named by hash. Five initiatives
  using the same model download it once. This answers "one per initiative or one
  shared?" in QIM-57: one pin per initiative, one copy per machine.
- **No new downloader.** Use the Ollama already installed, or llama.cpp, which
  can fetch from Hugging Face by itself. We add the pin and the check.
- **Trust.** The hash protects the model, and Git protects the hash. An ML-DSA
  signature on the lock file closes the chain once
  [QIM-58](https://linear.app/qimono-workspace/issue/QIM-58) is done.
- **Offline after the first run**, which is what the arena's floor baseline needs.

## Which model

The ceiling is about 4 GB of RAM in use, not 4 GB on disk: the model's working
memory comes on top of the file. All three candidates are Apache 2.0, so we may
redistribute them. Published sizes differ with the compression used.

| Candidate | File, about | Fit under 4 GB of RAM |
|---|---|---|
| Qwen3.5-2B | 1.3 to 3.1 GB | comfortable at 4-bit |
| Qwen3.5-4B | 2.7 to 4.0 GB | likely at 4-bit with a short context |
| Gemma 4 E2B | 2.9 to 4.6 GB | tight; also hears audio |

Sizes: [HoneyHive](https://www.honeyhive.ai/learn/gemma-4),
[PromptQuorum](https://www.promptquorum.com/local-llms/small-local-llm-models),
[Neocortex](https://neocortex.link/blog/best-local-llms-for-game-npcs),
[BeingNeuron](https://beingneuron.com/best-small-language-models/). The fit
column is an estimate.

**Why the published sizes disagree:** the same model with the same label is not
the same file. "Qwen3.5-4B, Q4_K_M" is 2.78 GB from
[one converter](https://huggingface.co/munimentai/Qwen3.5-4B-GGUF) and 3.01 GB
from [another](https://huggingface.co/bartowski/Qwen_Qwen3.5-4B-GGUF). Name,
size label and compression level together still do not say which bytes you get.
Only the hash does, so the lock file pins one file from one converter, and we
measure that same file. Next step: run the three on our own chores (summaries,
wiki lint, questions over the wiki) and measure memory, speed and right answers.
No small Kimi turned up in this search.

## The trap: strangers cannot reach us

`qimono.online` accepts only post-quantum TLS ([P3](../policies/P3-fail-fast.md)).
Our own fleet is ready. A stranger's machine often is not:

| Client | Can it reach a post-quantum-only server? |
|---|---|
| curl that ships with macOS | no: it uses an old LibreSSL ([test](https://qunoq.com/blog/enable-post-quantum-tls-x25519mlkem768)) |
| Windows' own TLS (Schannel) | not by default: supported but switched off ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later)) |
| curl built on OpenSSL 3.5 or later | yes |
| Chrome, Edge, Safari on macOS 26 | yes |

So the one-liner would fail for many of the people we want to impress. The
insight that may resolve it: P3 protects **secrets** from being harvested, and a
public installer has no secret in it. What it needs is **integrity**, which
comes from hashes and signatures, not from the tunnel. Albert decides in
[QIM-72](https://linear.app/qimono-workspace/issue/QIM-72) whether the small
installer may sit on a public host while the services stay post-quantum only.

## What we already have

`dotfiles/fleet/install` in `fidi` sets up a whole machine this way. On
2026-12-28 it had three problems: the public address answered 404, the
documented `| sh` stopped on Ubuntu, and it checked no hash. The fix is the
branch `fleet-install-checks` in `fidi`
([QIM-72](https://linear.app/qimono-workspace/issue/QIM-72)). It checks its own
kit; what the kit downloads later is still unpinned.

## Rules for our one-liners

`curl | bash` is ugly but normal: Homebrew, Ollama and Claude Code all use it.
Ours should be the careful version:

1. Pipe to `bash`, never `sh`.
2. Put everything in a `main` function called on the last line, inside braces:
   `{ main "$@"; }`. A download cut in half then runs nothing. Without the
   braces, a cut right after `main` runs the script and drops its options, so
   `--dry-run` becomes a real run.
3. Pin and check a hash for every file fetched. Stop on a mismatch.
4. Offer `--dry-run` and an uninstall.
5. Safe to run twice, and short enough to read before running.
6. Pass options as `| bash -s -- --dry-run`. In `| sh -- --dry-run` the shell
   takes the option for a file name.

## Later: native packages

`.deb`, `.dmg` and `.msi` are the 2027 wishlist, tracked in
[QIM-73](https://linear.app/qimono-workspace/issue/QIM-73) (P13: no backlog in a
file). `.deb` goes first, because PROXORA already has one.

## Related

- [P15. Batteries included](../policies/P15-batteries-included.md): the proposed policy that came out of this page.
- [The tipping point](tipping-point.md): a one-line install is how "time to first wow" gets short.
- [P3. Fail fast](../policies/P3-fail-fast.md): the rule the trap above runs into.
- [P14. MCP out of the box](../policies/P14-mcp-out-of-the-box.md): the `u` command that gains `pull`.
- [P7. Domains](../policies/P7-domains.md): why the installer lives on qimono.online.
- [Harvest now, decrypt later](../concepts/harvest-now-decrypt-later.md): secrets versus integrity.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/batteries-included.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/batteries-included.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
