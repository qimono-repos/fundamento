# David vs Goliath: where Qimono (TM) is stronger than the giants

Status: brainstorm notes, not a policy. Started 2026-12-14 (Paramaribo,
UTC-3) by Albert Gruning with Claude. Policies live in `policies/`; this file
collects the strategic thinking that may become the Mission, the Vision or a
policy later.

## The idea in one paragraph

Qimono (TM) does not try to out-build Microsoft, Meta or Amazon. It wins where
their scale turns into a cost: one product for millions, per-seat billing,
one shared cloud, and classical fallbacks kept for compatibility with billions
of old devices. A small, local, security-first company can be strict, cheap
and close to the client in ways a giant cannot.

## Wording: security framework, not security layer

At Qimono (TM) we say **security framework**, never "security layer" or
"security add-on".

- A **layer** suggests one wall you bolt on top, at the end, often later.
- A **framework** is a chain of controls in every layer of the stack:
  firmware and devices, network, operating system, identity, applications,
  data, backups and people. Every link is designed in, from the first day.

Why it matters, in one story: in November 2026 refrigeration systems of a
Swedish supermarket chain were attacked in seven stores that were scheduled
for security upgrades two days later
([CNBC](https://www.cnbc.com/2026/11/21/cyber-attacks-fridges-cybersecurity.html)).
Security planned as a later add-on is security that is not there.

## The landscape going into 2027 (news)

| Date (2026) | What happened | Source |
|---|---|---|
| Dec 14 | Network-level Microsoft 365 outage: SharePoint Online, OneDrive for Business, Teams and the admin center | [Cybersecurity News](https://cybersecuritynews.com/microsoft-365-outage-2/) |
| Dec 14 | Second Azure outage in two days (Azure DNS, West Europe) | [AI Stock Wire](https://aistockwire.com/blog/microsoft-msft-azure-dns-outage-west-europe-second-in-two-days-december-2026) |
| Dec 13-14 | Azure Storage multi-region outage, about 17:20 to 04:30 UTC; airline cancellations followed | [Yahoo Finance](https://finance.yahoo.com/news/microsoft-restores-azure-storage-multi-113418553.html) |
| Dec 13-14 | WhatsApp, Instagram, Facebook, Messenger, Muse AI and the WhatsApp Business API down in close to 100 countries | [Cybersecurity News](https://cybersecuritynews.com/meta-outage/), [College Simplified](https://www.collegesimplified.in/blogs/meta-server-crash-december-2026-why-whatsapp-instagram-facebook-and-the-whatsapp-api-went-down-a) |
| Dec 12 | Microsoft 365 desktop apps: sign-in errors and "Unlicensed Product" warnings | [TLDR Daily News](https://tldrdailynews.com/news/technology/technology/microsoft-resolves-december-12-microsoft-365-desktop-sign-in-glitch-d9jhmcndx) |
| Dec 10 | Ransomware victims up 60% in 2026; share of victims paying below 21% | [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/ransomware-attacks-up-sharp-drop/) |
| Dec 1-11 | 747 vetted incidents, 78% ransomware, wholesale and retail the most targeted sector | [Hackmageddon](https://www.hackmageddon.com/2026/12/02/december-2026-cyber-attacks-timeline/) |
| Nov 9-11 | France attributes the supermarket refrigeration attacks to an Iranian state unit | [Industrial Cyber](https://industrialcyber.co/industrial-cyber-attacks/france-us-suspect-iran-behind-cyberattacks-on-refrigeration-controllers-at-700-supermarkets-across-europe/) |
| Nov 2-6 | New attacks on supermarket refrigeration in France, Belgium and Sweden | [CNBC](https://www.cnbc.com/2026/11/21/cyber-attacks-fridges-cybersecurity.html) |
| Oct 11-12 | Fridges at around 700 French food retailers pushed as high as 50 °C: spoiled food and fires | [Al Jazeera](https://www.aljazeera.com/news/2026/10/13/unprecedented-cyberattack-hits-french-supermarkets-causing-food-losses), [CNN](https://www.cnn.com/2026/10/14/europe/france-cyberattack-supermarket-fridges-intl) |

Two lessons: depending on one giant is a single point of failure, and the
"boring" connected device nobody secured is part of the attack surface.

## Our strengths

| Qimono (TM) strength | Why a giant can't easily match it | What we already have |
|---|---|---|
| **Local-first: the client keeps working when the cloud is down** | Their business model is the cloud subscription | HQ server plan, local LLM fleet (`dotfiles/llm/RAMageddon.md`) |
| **Security framework, fail fast** | They keep classical fallbacks for billions of old devices | qimono.online accepts post-quantum key exchange only (HTTPS and SSH); FIDI's ML-DSA attestations and CI |
| **No per-seat subscription** | Microsoft 365 Business Standard went to USD 14 per user per month on 2026-07-01 ([Gravoc](https://www.gravoc.com/?p=311752)) | LibreOffice, Nextcloud, Guix manifests; we sell setup, backups and support |
| **A client's IT rebuilt from a recipe** | Small-business IT is usually hand-made and undocumented | One Guix manifest per client in a repo: after ransomware or a dead disk, rebuilt the same in about an hour |
| **Spanish, local law, local hours, a person across the street** | Global products are generic and English-first | Native Spanish, same time zone, on-site visits |
| **Data stays in the client's office** | Cloud AI and cloud storage send data to someone else's servers | Local Gemma 4, local Nextcloud |
| **Quantum-ready pedigree** | Almost no micro-startup has any | MIT xPRO certificates, FIDI, ARANGXU, the weekly post-quantum whitelist |

David's honest weaknesses, to plan around: one person (bus factor), no 24/7
support, no liability insurance yet, and hardware failures at a client site
land on us. Answers: written runbooks in `dotfiles`, tested backups for every
client, clear support hours in every contract.

## Open call: IoT work

The fridge attacks show that the cheap connected box is now a target:
refrigeration controllers, IP cameras, the ISP's router with its default
password, card terminals, smart plugs. Small shops have all of them and
nobody checks them.

The good news for us: IoT is cheap, and it comes with a full prototyping
industry and a workforce of die-hard maker enthusiasts (Raspberry Pi,
Arduino, ESP32, open firmware). Qimono (TM) wants to work with them.

Ideas on the table:

- **A connected-device check for small shops:** list every device, change
  default passwords, put devices on their own network segment, close any
  management page exposed to the internet. Cheap, concrete, timely, and the
  natural door-opener for every other service.
- **Open-firmware alternatives** where a vendor's cloud is the weak link.
- **Post-quantum where it fits:** the same fail-fast rules (P3) applied to
  device management channels, starting with the devices we build ourselves.

Makers, students and tinkerers who want to work on this: open an issue in
this repository.

## Nextcloud: local files with full governance

A local Nextcloud server, with encrypted backups to our VPS, gives a client
(and Qimono (TM) itself) files, sharing, calendars and contacts without
handing the data to a giant. To dig deeper:

- **Governance:** who can see what, sharing rules, retention, and an audit
  log of access. The data lives on hardware the client owns, in the client's
  country.
- **Backups:** encrypted on the client's server before they leave, so the VPS
  only ever holds ciphertext. Restore tested monthly.
- **Transport:** published through the same post-quantum-only nginx as
  qimono.online (P3).
- **For a law firm** this is the strongest argument: client files never leave
  the office, and the firm can show exactly who opened what. Argentina's
  personal data law (Ley 25.326) makes that story easier to tell.
- **For Qimono (TM) itself:** the same stack at HQ is our own dogfood and our
  demo.

## Three candidate local clients

1. **The hardware store across the street (3 PCs).** LibreOffice (the
   maintained successor of OpenOffice), a shared folder or Nextcloud, nightly
   encrypted backups, and the connected-device check. Versus Microsoft 365
   Business Standard, about USD 504 a year for 3 users. Test their suppliers'
   real .xlsx and .docx files first.
2. **A lawyer (a busy small firm).** A local legal assistant: Gemma 4 on
   hardware in the office, searching the national Civil and Commercial Code,
   the provincial procedural code and the firm's own templates, answering in
   Spanish and always citing the article. Plus Nextcloud for governed files.
   Main risk: invented law; mitigate with mandatory citations, "assistant,
   not advisor" in the contract, and 20 real questions checked before go-live.
3. **A pizzeria with three motorbike riders.** Own ordering page (also a
   fallback when WhatsApp is down) and own dispatch with route planning. The
   business win is escaping delivery-app commissions of 25% to 35% per order
   ([Economis](https://economis.com.ar/tag/elivery-en-argentina/)).

## Quantum-benchmarked, not quantum-optimized

For the pizzeria, every live dispatch is solved by a classical solver: a
peak-hour batch of 6 to 15 addresses for 3 riders is solved exactly in
milliseconds, for free. The same problem, in the same QUBO formulation, goes
to a real quantum computer once a week as a benchmark (ARANGXU already runs
exact, heuristic and QAOA side by side).

Why: quantum on every dispatch costs far too much today (IBM Pay-As-You-Go
starts at USD 96 per minute, [IBM pricing](https://www.ibm.com/quantum/pricing);
on Amazon Braket a 1,000-shot task on Rigetti Cepheus costs about USD 0.73,
[Braket pricing](https://aws.amazon.com/braket/pricing/), and one QAOA solve
needs tens of tasks), and it gives no better answer at this size.

So our public wording is **"quantum-benchmarked"**: the client gets cheaper
deliveries now, and Qimono (TM) gets real-world hybrid quantum data. Never
claim "quantum-optimized" or a quantum advantage we have not measured.
