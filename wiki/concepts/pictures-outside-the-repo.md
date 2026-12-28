---
title: "Pictures outside the repository"
type: concept
status: brainstorm
created: 2026-12-28
updated: 2026-12-28
---

# Pictures outside the repository

Where does a photo or a sketch live, if it must stay public for people and agents but
should not make the repository heavy? First test: the Iron Pair sketch,
[FIDI pull request 47](https://github.com/qimono-repos/fidi/pull/47), 2026-12-28.

**Keep three jobs apart: where the picture is stored, where it is explained, and where
people discover it.** No host does all three well.

| Place | Good for | What we know |
|---|---|---|
| GitHub, in the pull request | showing it next to the change | Works. The address says nothing about the content |
| WordPress, qimono76 | storing **and** explaining: file name, alternative text, a page around it | Works, tested. Little space: use small files. The theme recolours pictures unless told not to |
| Pinterest | discovery on phones, with a link back to the post | Not tested. A shop window, not a store: always pin the WordPress page |
| Canva | making the picture | Its [download addresses expire after 24 hours](https://www.canva.dev/docs/connect/api-reference/exports/get-design-export-job/) |
| qimono.online/files | our own copy | Accepts post-quantum TLS only, so many browsers, GitHub and most agents cannot read it. Plain FTP has no encryption at all: use SFTP to upload and HTTPS to read |
| Zenodo (CERN) | the final version of a result, with a DOI to cite | Not tested. Up to 50 GB for each record. Free |

## Rules for each picture

1. **The words travel with it.** Alternative text says what the picture shows, numbers
   included. An agent may never open the file.
2. **Say what it is:** "Design sketch", "Photo", "Screenshot". One label is enough.
3. **A name that means something:** `iron-pair-qiskit-watch-blueprint.png`.
4. **Two hosts and a SHA-256** in the pull request. If one address dies, the hash proves that
   the other file is the same.
5. **Small:** the blueprint is 84 KB. Remove location and camera data from photos.
6. **Look at the published page.** The blog theme painted our first one green.

## Related

- [The new SEO](../strategy/seo-for-llms.md): why a picture needs a page.
- [Batteries included](../strategy/batteries-included.md): the same question for models, the recipe and not the cake.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/concepts/pictures-outside-the-repo.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/pictures-outside-the-repo.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
