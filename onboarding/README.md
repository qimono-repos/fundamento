# Onboarding

## Day 1

- [ ] Read the [README](../README.md) and the seven policies.
- [ ] Read the Q-day game ([security/q-day-game.md](../security/q-day-game.md)); it explains most decisions you will meet.
- [ ] Get an SSH client that is OpenSSH 10 or newer and check
      `ssh -G example.invalid | grep kexalgorithms` starts with `mlkem768x25519-sha256`
      (`qimono-repos/dotfiles`, `fleet/SSH-POST-QUANTUM.md`).
- [ ] Clone with Git 2.29 or newer (this repository uses SHA-256 object IDs).

## Week 1

- [ ] Read FIDI's README and `docs/plan.md` (`qimono-repos/fidi`).
- [ ] Run FIDI's tests and `bin/fidi check`; understand why it says "Not yet".
- [ ] Pick one open item from FIDI's `docs/plan.md` with Albert Gruning.

## Roles

- [Key holder](roles/key-holder.md)
