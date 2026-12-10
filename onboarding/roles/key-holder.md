# Role: key holder

The key holder physically owns the two SD cards that hold the Qimono (TM)
release key (ML-DSA-65+Ed25519) and runs every key ceremony in the offline
Guix lobby. Today: Albert Gruning.

Full description, duties and hardware checklist: `qimono-repos/dotfiles`,
`SD-KEY-HOLDER-README.md`. Ceremony commands: `qimono-repos/fidi`,
`docs/key-policy.md`.

The key holder never copies the secret key to another device, never types the
card passphrase on a networked machine, and never sends anything about the key
over chat or email.
