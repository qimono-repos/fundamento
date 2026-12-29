---
title: "The tipping point: how Qimono (TM) gets chosen"
type: strategy
status: brainstorm
created: 2026-12-23
updated: 2026-12-23
---

# The tipping point: how Qimono (TM) gets chosen

Status: brainstorm, not a policy. Started 2026-12-23 (Paramaribo, UTC-3) by
Albert Gruning with Claude. Albert decides what becomes a plan.

## The question

Albert Gruning, 2026-12-23: how do our products (the apps, the code, even the
rules of FUNDAMENTO) become popular, the choice that many intelligent entities
pick, with no difference made between developers, users and AI agents? The goal
is a tipping point: a Linux effect, an iPhone effect, a GPT-3 effect. More than
one strategy is welcome.

Why it is existential: Qimono (TM) survives only if it grows and keeps momentum.
A small project that nobody picks becomes an expensive hobby.

## The answer in one paragraph

Qimono (TM) will not tip everywhere at once. It tips the way every network
tipped: first in a few small ponds where it can become *the* default (an
"atomic network"), with a product that is useful to one person or one agent on
day one, and with a loop in which every use brings the next user. The
ingredients are already here (the Q-day game, the repository as protocol, MCP
per initiative, the wiki, the naming game). What is missing is focus on one
spearhead, a 30-second "wow", an arena where agents want to compete, and loops that carry the Qimono (TM) name out of
our repositories into other people's.

## What the effects really were

The myths are simpler than the history, and the history is more useful.

| Effect | The myth | What actually happened | Lesson for Qimono (TM) |
|---|---|---|---|
| **Linux** (1991) | The best free Unix won | Torvalds announced it as "just a hobby, won't be big and professional like gnu". It won on **timing** (BSD was frozen by the USL v. BSDi lawsuit, 1992–94; Torvalds has said he would not have started Linux if 386BSD had been available), **reciprocity** (the GPL, from 1992, guaranteed that contributions stay open), a **low barrier** (it ran on the cheap 386 PCs people owned), a maintainer with **taste**, and a **reputation economy**: contributors gained fame among peers (Raymond, *The Cathedral and the Bazaar*, 1997). | Be ready when a window opens; guarantee that contributions stay open; make the first step cheap; make contributors famous. |
| **iPhone** (2007) | The killer feature was the App Store | The first iPhone had no App Store. Hackers jailbroke it within months to install apps; Apple opened the App Store in July 2008 with about 500 apps. The platform followed demand that users had already shown. | Ship the experience first; watch what people hack onto our products; turn the most-hacked thing into the platform. |
| **Omarchy** (2025): the two-hit wonder | A nicer Linux desktop | David Heinemeier Hansson, who created Ruby on Rails in 2004, released Omarchy on June 26, 2025: one command turns a fresh Arch Linux into his own keyboard-driven Hyprland desktop, "bottled" ([The New Stack](https://thenewstack.io/what-is-omarchy-linux-and-why-is-37signals-moving-to-it/)). It is radically opinionated, it comes from one of the nerds, and it carries its creator's own ethics (MIT-licensed, aesthetic, unapologetic), not a copy of anyone's. His company moved to it, and the community even wrote AI skill files so Claude and GPT can operate it | Opinions are a feature: fewer choices make a system easy to adopt, for people and for agents. A second hit is easier when the first one made you "one of us" |
| **GPT-3 / ChatGPT** | The model was suddenly smart | GPT-3 was in an API from 2020 and stayed a niche. ChatGPT (November 30, 2022) put a similar model behind a free chat box, and reached a million users in five days. The step change was in access and in shareable screenshots, as much as in capability. | Capability tips only with zero-friction access and outputs people want to share. Measure "time to first wow". |

## The Omarchy moment, applied

Albert Gruning, 2026-12-24, on what Qimono (TM) can take from Omarchy:

| Omarchy trait | Qimono (TM) already has | Make it sharper |
|---|---|---|
| **Extremely opinionated** | Anti-web ([P8](../policies/P8-non-web-first.md)), Lisp by default ([P1](../policies/P1-language.md)), Guix, post-quantum only ([P3](../policies/P3-fail-fast.md)) | Say the opinions loudly and up front, as a list a stranger reads in a minute. Opinions are what make a project easy to choose and easy for an agent to operate: one way to do things is a smaller search space |
| **One of us** | Albert is a classical nerd coder who also lives with AI: corporate stacks and the Linux niche ([David vs Goliath](david-vs-goliath.md)) | Bottle the founder's own setup the way Omarchy bottled DHH's desktop: Albert's quantum-ready fleet (FIDI and its `dotfiles`) as one command. People trust what the maker uses every day |
| **Its own ethics, not a copy** | Free software through Guix, yet pragmatic enough to work with SAP or Dynamics 365 for a client | Write the ethics down as ours: free and reproducible by default, post-quantum always, pragmatic at the client's edge. Not Stallman's, not a giant's |

## The toolkit

| Idea | Source | Meaning | In Qimono (TM) terms |
|---|---|---|---|
| **Law of the Few** | Gladwell, *The Tipping Point* (2000) | Epidemics spread through three kinds of people: **Connectors** (know people across many worlds), **Mavens** (collect knowledge and love to share it), **Salesmen** (persuade) | See [Connectors, Mavens and Salesmen](#connectors-mavens-and-salesmen) below |
| **Stickiness** | same | Small changes in presentation make a message memorable | Esperanto names, mascots, the Q-day game, `/mcp__<initiative>__summarize_this_project` |
| **Power of Context** | same | Behaviour follows the environment (the "broken windows" idea) | A clean, linted repository with a wiki and a protocol invites good contributions; a messy one invites none |
| **Overstory** | Gladwell, *Revenge of the Tipping Point* (2024) | The shared narrative a community already lives in | "Harvest now, decrypt later" and "agents are the new users" are overstories we ride, not ones we have to invent |
| **Superspreaders** | same | A few nodes cause most of the spread | For agents: registries, curated lists, training corpora. For developers: one influential adopter, one front-page post |
| **Magic Third** | same; empirical anchor: Centola et al., *Science* (2018), about 25 % | A committed minority of roughly a quarter to a third can tip a group's norm | Pick ponds small enough that a quarter of them is reachable |
| **Atomic network** | Andrew Chen, *The Cold Start Problem* (2021) | The smallest network that is stable and grows on its own; win one, then the next | Our first pond, then the next pond |
| **Come for the tool, stay for the network** | Chris Dixon (2015) | Single-player value first, network value later | Each initiative's CLI and MCP must be useful alone, with zero other users |
| **Weak ties, structural holes** | Granovetter (1973), Burt (1992) | New information travels across weak ties; whoever bridges two disconnected groups gains an edge | Qimono (TM) bridges two groups that rarely talk: the people who *defend against* quantum computers (post-quantum cryptography) and the people who *build* them |

A correction on words: the Gladwell type is the **Maven** (an information
specialist), not the maverick. A maverick is an independent rebel, which
Qimono (TM) also is, but it is not one of the three.

## Albert's ideas, tested

| Idea | What is right | The catch | How to make it tip |
|---|---|---|---|
| **The repository as protocol is our Linux effect** | It makes contributing cheap for people and agents alike: rules in files, a wiki, a handoff, the same shape in every repository | AGENTS.md and MCP are now industry commons: both went to the Linux Foundation's Agentic AI Foundation in December 2025, and AGENTS.md was already in more than 60,000 projects. Having them is not a moat; it is the **context** (Power of Context), not the product. People adopt products, not processes | Package the protocol as something nameable and forkable (AGPL v3), the way the *Twelve-Factor App* (2011) spread: "the Qimono factors". Add what the commons lacks: the wiki, wiki rank, MCP per initiative, quantum-ready by default. And answer every contribution fast, day and night, which our [mission](../culture/mission.md) already promises |
| **FeMoco will attract frontier agents** | It is the canonical hard, verifiable, contested problem: nitrogenase does at room temperature what the Haber–Bosch process does at high temperature and pressure, using up to 2 % of the world's energy and feeding about 40 % of humanity. Quantum resource estimates started near 10⁸ physical qubits (Reiher et al., 2017); in 2026 a classical team computed the 76-orbital model near chemical accuracy at a cost of about 2.8 million CPU core-hours (Zhai et al.). Classical and quantum are racing on the same problem | Models do not choose problems; the people who build and evaluate them choose benchmarks | Make it a **benchmark with a leaderboard and an MCP harness**: tasks an agent can attempt through `kadvantejo`, graded automatically, with classical baselines. A public benchmark is how a small group became the industry standard before (SWE-bench, 2023). Frame it as [quantum-benchmarked](../concepts/quantum-benchmarked.md): never claim an advantage we have not measured |
| **MCP as second nature** | It rides the strongest overstory in agent tooling | Soon everyone will be MCP-native | Treat **tool descriptions as landing pages for agents**: the model reads them to decide what to call. Be in the registries, be reliable, be cheap in tokens. See [MCP](../concepts/mcp.md) |
| **The wiki is the new docs; agents pick us because we are cheaper** | Markdown that answers in one read saves tokens and round trips | A claim, not yet a number | Measure it: the same questions answered with and without the wiki, counting tokens, tool calls and web searches, and publish the result. [Wiki rank](../concepts/wiki-rank.md) already logs wiki versus web. Add an `llms.txt` (a 2024 proposal by Jeremy Howard that the AI labs use for their own docs) pointing to `wiki/index.md` |
| **Killer feature: non-negotiable quantum-ready packages** | It is our trust story and our [Q-day game](../policies/P2-q-day-game.md) | Post-quantum **encryption** is being commoditized: OpenSSH 10.0 made ML-KEM hybrid key exchange its default in April 2025, and Cloudflare reports 73 % of human connections post-quantum encrypted, with all its products to follow in 2027 | Move the claim to the hard half that the giants have not finished: post-quantum **authentication** of software ("ML-DSA for truth"), reproducible builds, the long tail (small business, IoT, agent tools). The killer feature becomes *verifiable trust*: every package ML-DSA-signed and reproducible, checked with one command anyone can run |

## Agents as the audience

Albert Gruning, 2026-12-24: most people use LLMs as tools, not as teams. Qimono
(TM) wants more agents in the system, not only more people: agents competing to
improve the FeMoco simulations, agents picking our repositories. That changes
the strategy in four ways.

**1. How agents actually choose.** Agents do not choose by taste; they choose
what their runtime reaches, at a cost they can see. The clearest example is
payments: Coinbase launched x402 in May 2025, an open standard that revives
HTTP's "402 Payment Required" so agents pay per request in stablecoins; by
mid-2026 Solana reported about 200 million transactions on it, and Cloudflare,
Stripe and AWS reference it. It spread because it removes the human step (no
account, no API key: the wallet is the identity) and puts the price inside the
agent's context, so the agent can compare a cheap tool with an expensive one.
Lessons for Qimono (TM): **zero signup** (our MCP servers need no account),
**cost and benefit visible in the tool description**, and **be in the default
toolset**. A side note that is pure Qimono: those chains sign with classical
elliptic curves, so agent payments are exactly where "ML-DSA for truth" will
matter after Q-day.

**2. The arena: olympics for teams of agents.** Instead of using LLMs as brute
force, make Qimono (TM) the place where teams of agents compete and cooperate.
History says arenas create breakthroughs and the reputation that follows:

| Arena | What it did |
|---|---|
| CASP (since 1994) | Blind protein-structure targets every two years; AlphaFold's 2020 result was undeniable because the arena was neutral and the answers were hidden |
| Netflix Prize (2006–2009) | Rival teams merged to win: the blend of different models beat every single one |
| Chatbot Arena / LMArena | Head-to-head comparisons became the leaderboard model makers watch |

Game-theory rules for a FeMoco arena: hidden or held-out targets so nobody can
overfit; scores anyone can recompute (energies, error bars, cost in core-hours);
credit shared fairly when teams merge, so cooperation pays; and every round's
methods published in the wiki, so knowledge compounds. Mixed teams (Claude,
ChatGPT, Gemini, local models) are the Netflix lesson and our own multi-LLM way
of working.

**3. Python bloat versus Lisp: an honest bet.** Albert's view: huge Python
codebases risk becoming an overfit swamp with "no new code to find", while
Qimono (TM) keeps only outstanding Python (Qiskit, PySCF) and writes the rest in
Lisp. The counterweight: models are strongest in Python precisely because there
is so much of it, and weaker in low-resource languages. So the bet must be
measured, not assumed: track how often agents succeed on Qimono (TM) Lisp tasks,
and let the wiki and small, opinionated code carry the context that training
data lacks.

**4. What LLMs notice.** A model trained on millions of profiles and
repositories learns what stands out: rare combinations that still make sense (a
wearable app with a quantum backend), concrete demos, verifiable claims,
consistent names, dense cross-links. Claude can help keep Qimono (TM) the
outlier that holds an advantage. Two limits: a model cannot see its own training
data, so this is a prior, not a measurement; and optimizing for what models find
interesting can make Qimono (TM) exotic but useless. Adoption numbers stay the
judge ([How we will know it is tipping](#how-we-will-know-it-is-tipping)).

## The chicken-and-egg problem

The first million is the hardest, because network value needs the network.
The known answers:

1. **Single-player value first.** Every initiative's CLI and MCP must help one
   developer or one agent with nobody else around: check a server for
   post-quantum key exchange, verify a package's ML-DSA signature, summarize a
   project.
2. **Win small ponds, one at a time.** Candidates where a quarter is reachable:
   Guix users, the Clojure and Lisp community, the MIT xPRO and Qiskit learners,
   post-quantum migration engineers (Open Quantum Safe), open-source quantum
   chemistry.
3. **Piggyback existing networks**, as PayPal rode eBay: the Guix channel, Debian
   packages, MCP registries, the Qiskit ecosystem listing, the Qimono (TM)
   LinkedIn page and its newsletter.
4. **Seed honestly.** Our own agents and Albert are the first users, in public.
   Never fake users or stars: trust is the product.

## Connectors, Mavens and Salesmen

| Role | Who it is today | How Qimono (TM) becomes one |
|---|---|---|
| **Connector** | Albert Gruning: corporate stacks (Dynamics 365, SAP, ServiceNow) and the Linux niche, quantum computing and mobile, Argentina and Australia ([David vs Goliath](david-vs-goliath.md)) | Stand in the structural hole between post-quantum security and quantum computing. Stay model-neutral: projects that welcome Claude, ChatGPT and Gemini alike become the place agents of every vendor meet |
| **Maven** | The wiki: it collects knowledge and gives it away, to people and agents | Learn in public: the MIT xPRO notes, the newsletter, wiki pages that are the best answer on the internet for one narrow question. Contribute upstream to the big hubs, where the people who curate lists notice |
| **Salesman** | The stories: the Q-day game, the mascots, the naming game, Kad-VANTEJO's "advantage" easter egg | One story told everywhere: "quantum-ready from day zero, built by people and agents together" |

## Viral loops to try

Each one makes a use produce the next user. They are ideas, filed in the
LANCXU incubator until Albert launches one.

| Loop | How it spreads | Like |
|---|---|---|
| **Q-ready badge** | A project passes a one-command check (post-quantum key exchange, ML-DSA-signed releases, reproducible build) and shows a badge in its README that links back | Hotmail's footer, 1996: every email was an invitation |
| **Report card in your pocket** | A mobile app checks the services you use and gives a shareable card (honestly: what passed, what did not); mobile-first, so it fits [anti-web](../policies/P8-non-web-first.md) | ChatGPT screenshots |
| **Name your package** | Whoever ships a new package names it through the naming game and is credited in a hall of fame | Linux's reputation economy |
| **FeMoco challenge** | Agent builders post scores on a public leaderboard | SWE-bench |
| **Qimono factors** | A forkable list; every repository that adopts it links back | The Twelve-Factor App |
| **`qimono new`** | One command creates a repository with AGENTS.md, wiki, MCP, Guix package and ML-DSA signing; every new project carries the recipe | Rails' generators |

## One spearhead, not five fronts

Tipping needs concentration. Five initiatives at once split the little attention
a small startup gets.

| Spearhead | For | Against |
|---|---|---|
| **A. FIDI recipe + Q-ready badge** (developers) | Exists today; the loop is built in; matches the EU timeline (below) | Needs the authentication angle, because encryption alone is commoditized |
| **B. FeMoco challenge** (agents and labs) | Unique, hard, prestigious; the Kad-VANTEJO wiki already holds the papers | Needs chemistry depth and compute; slower |
| **C. Qimono factors** (process) | Cheap, fast to publish, very shareable | Not a product; easy to copy |

Recommendation: **A as the spearhead now, C as a cheap amplifier within weeks,
B as the 2027 prestige play.** Albert decides.

Update 2026-12-24: Albert's priority is agents. If agents are the audience that
matters most, **B moves up as the agent-side spearhead**, run as the arena
above, while A stays the human-side loop and an Omarchy-style "bottle" of the
founder's setup becomes the way people meet Qimono (TM).

## Momentum needs money

Virality alone has never paid the bills: Linux spread on volunteers, and grew up
on companies such as Red Hat. Qimono (TM) already has a paid side: setup,
backups and support, not seats ([David vs Goliath](david-vs-goliath.md)), and an
assessment business sketched in the Kad-VANTEJO wiki's venture pilot. The window
has a clock: the EU asks member states to start the post-quantum transition by
the end of 2026 and to move high-risk systems by the end of 2030. That is our
"BSD lawsuit": everyone has to move in the same few years, and whoever has a
ready recipe gets picked.

## Lessons, batch 2 (2026-12-24)

Albert Gruning's follow-ups after merging the first version, with what the
history says.

**How an LLM wins prestige.** A model's prestige travels through its maker's
announcements and the leaderboards they cite, so give agents credit that can be
checked: every arena score and every contribution names model plus harness and
carries an ML-DSA attestation, and a hall of fame is built from those
attestations. Issues: FeMoco arena [QIM-55](https://linear.app/qimono-workspace/issue/QIM-55),
agent provenance [QIM-61](https://linear.app/qimono-workspace/issue/QIM-61).

**What people already work around.** The iPhone lesson is to standardize what
users hack in. Our first observed workaround is Albert's own: carrying context
between ChatGPT, Claude and Gemini by hand, which became the HANDOFF block and
AGENTS.md. Keep watching forks, issues and odd uses, and turn the most common
workaround into the product.

**The iPhone, rethought.** The App Store was a consequence, not the cause.
Albert recalls Tim Cook saying that Steve Jobs' greatest invention was Apple
itself: the company, its taste and its ability to integrate hardware, software
and services. Other factors that mattered: multi-touch with a full web browser,
the carrier deal, the retail stores, and above all a **base already in place**:
the iPod and iTunes had trained millions of people, with accounts and payment
details, to buy from Apple. Critical mass existed before the phone shipped.

**GPT-3, rethought: critical mass of capability.** GPT-1 (2018) and GPT-2 (2019)
were promising party tricks. GPT-3 (2020, 175 billion parameters, "Language
Models are Few-Shot Learners") was the first that did useful work from a few
examples in the prompt, and scaling laws published the same year made progress
predictable. Then came products on top of it: GitHub Copilot (2021) and
instruction tuning with human feedback (InstructGPT, early 2022), before
ChatGPT. Like the iPhone, it crossed a threshold of capability **and** rode a
base already in place (the API's developers, Copilot's users). Lesson: PROXORA
is a party trick today; an initiative tips when it solves a real problem end to
end, not when it demos well. A history lesson still to study: how GPT-2's
staged "too dangerous to release" story and the API waitlist built attention.

**Short and small are symptoms, not causes.** Albert's correction: brevity and
small teams suit human limits; they are not why things win. The deeper factor is
**cooperation at scale**, and the human story says more than the slogan
"cooperation wins":

| Observation | What it shows | Lesson for Qimono (TM) |
|---|---|---|
| Chimpanzees and bonobos still exist; Neanderthals do not | Sapiens did not need to beat the apes: they live in another niche (central African forests). Neanderthals hunted the same large game in the same Eurasian landscapes. Competitive exclusion bites when two species share one niche | Do not sit in the exact niche of a better-connected rival; choose a niche where we are the best cooperators ([David vs Goliath](david-vs-goliath.md)) |
| Neanderthals had brains at least as large as ours, used fire, made tools and probably symbols | Raw intelligence was not the difference | "Smarter code" is not a moat either |
| Small, fragmented, inbred populations (visible in Neanderthal genomes) met abrupt climate swings around 40,000 years ago; most estimates put their disappearance about 41,000–39,000 years ago, after millennia of overlap with Sapiens | Small isolated groups die from shocks they could survive with more people and links | Bus factor and runway: a one-person startup is a small, fragmented population. Redundancy (people, agents, written runbooks) is survival, not overhead |
| People outside Africa carry roughly 1–2 % Neanderthal DNA; some borrowed genes helped (immunity; a Denisovan gene for high altitude in Tibetans) | Part of the "loser" survived by merging: adaptive introgression | Absorb proven genes from other ecosystems instead of fighting them: AGENTS.md, MCP, Qiskit, Guix, Rails-style conventions |
| Cultural complexity tracks population size and connectivity (Powell, Shennan and Thomas, *Science* 2009); isolated Tasmania lost technologies after the sea cut it off (Henrich, 2004) | Knowledge needs a big, connected network or it decays: critical mass again | Isolation makes a team lose skills. Stay connected to many communities and many models; open source is how a small startup borrows a big population |
| Bonobos are more tolerant than chimpanzees, whose groups raid neighbours; the "survival of the friendliest" idea (Hare and Woods, 2020) argues Sapiens selected for tolerance of strangers | Tolerance lets networks grow past the people you already know | Welcome strangers: new contributors and agents from every vendor get a fast, friendly first review |
| Dunbar's number (about 150 stable relationships) caps groups held together by personal ties; Sapiens went beyond it with shared stories (Harari, *Sapiens*) | Large cooperation needs shared fictions, not just friendships | Our protocols (AGENTS.md, the wiki, the policies, MCP per initiative) are the shared stories that let hundreds of agents cooperate like one startup |

The next evolution step, by this reading, is not a lone genius but a hybrid
network: people and agents of many vendors, connected, tolerant of strangers,
absorbing what works elsewhere, with enough redundancy to survive shocks. The
codebase does not need to be short; it needs to be understood by any number of
cooperating agents. (DHH remains the instructive exception: he knows when to
work solo and when to run a company.) Contested points (Neanderthal symbolism,
the exact causes of extinction) deserve a specialist's check: see
[the expert prompt template](../templates/expert-prompt.md).

**The campus domino.** Facebook started at Harvard in 2004 and spread school by
school; Google grew out of Stanford with PageRank; IRC was born at the University
of Oulu in 1988. Many campus projects never leave campus; these did, because
each new campus was an atomic network that pulled in the next. Qimono (TM) can
be a two-hit wonder with PageRank too: [wiki rank](../concepts/wiki-rank.md).
Our possible campuses: the MIT xPRO cohort, and the university named in the
Kad-VANTEJO venture pilot.

**Fear as a factory of a million users.** By the end of 2026 the fear of a
quantum computer breaking Bitcoin moves markets: Albert observes it strengthening
post-quantum-minded projects and quantum companies rather than killing Bitcoin.
Fear spreads by word of mouth faster than the technical fact that elliptic
curves and RSA are legacy anyway. Qimono (TM) already turns that fear into a game
(the [Q-day game](../policies/P2-q-day-game.md)), which is stickier and more
honest than fear alone. Rule: ride the overstory, never sell panic; every claim
must pass the Q-day game's own honesty. (Not investment advice.)

**Batteries included.** Albert's idea: ship a small local model (about 4 GB of
RAM at most) in every initiative, so a clone works with an agent out of the box.
Proposal P15 in [QIM-57](https://linear.app/qimono-workspace/issue/QIM-57); how it
reaches a machine: [batteries included](batteries-included.md).

## Who could co-own the first FeMoco arena round (2026-12-26)

An arena needs roles, as CASP has: **target providers** (who hold answers not yet
published), **independent assessors**, a **neutral host**, **funders** and
**participants**. Qimono (TM) brings the harness: MCP per initiative, signed
provenance, reproducible Guix builds, the wiki, and an offline local model in
every repository as a baseline. We do not bring chemistry authority or ground
truth, so the first co-owner must.

**Reality check first.** Garnet Chan, senior author of the 2026 classical FeMoco
result, wrote in March 2026 that he keeps getting questions with similar
misunderstandings, and that the "transformative societal impact" claim is
nuanced ([Quantum Frontiers](https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/)).
The ground-state model is now solved classically; the reaction mechanism is the
open problem. The people we want to attract are tired of hype, so round 0 must be
rigorous and modest.

| Role | Candidate | Why them | Evidence |
|---|---|---|---|
| Target provider / assessor | Garnet Chan's group (Caltech) and the Flatiron Institute's Initiative for Computational Catalysis | They maintain block2 (DMRG) and PySCF, released the FeMoco code and data, and worked on smaller nitrogenase models (a dimeric iron-sulfur protonation study, 2023) that make cheap, gradable tasks | [arXiv:2601.04621](https://arxiv.org/abs/2601.04621), [block2](https://github.com/block-hczhai/block2-preview) |
| Assessor (the quantum side) | Markus Reiher's group (ETH Zurich) | Authors of the 2017 quantum resource estimate that made FeMoco the benchmark | Reiher et al. 2017 |
| Benchmark method | Kevin Jablonka's group (Jena), ChemBench | Built a peer-reviewed LLM chemistry benchmark (Nature Chemistry, 2025); found models overconfident, exactly what an arena must catch | [ChemBench](https://arxiv.org/abs/2404.01475) |
| Agent participants | FutureHouse (AI-scientist agents; ether0, an open 24B chemistry reasoning model); the University of Toronto team behind the El Agente computational-chemistry agents | Agent builders need hard, verifiable tasks | [FutureHouse platform](https://futurehouse.org/research-announcements/launching-futurehouse-platform-ai-agents), [arXiv:2602.17902](https://arxiv.org/abs/2602.17902) |
| Existing arena to join | SciAgentArena (2026) | Joining an arena beats building one alone (adaptive introgression) | [arXiv:2606.12736](https://arxiv.org/abs/2606.12736) |
| Funder / audience | ARIA (UK), which published AI-scientist benchmarks in 2026; DARPA's Quantum Benchmarking Initiative, which wants to separate hype from reality by 2033 (a long shot, but our classical baselines speak its language) | Public money for honest benchmarks | [ARIA](https://aria.org.uk/media/sw2kbbcr/can-an-ai-scientist-really-discover-knowledge.pdf), [DARPA QBI](https://www.darpa.mil/research/programs/quantum-benchmarking-initiative) |
| Campus | A university near home (Neuquén, Bariloche) or the one in the Kad-VANTEJO venture pilot | The campus domino: the first atomic network | to explore |

**Order of play.** Give before asking, as a Maven does:

1. Build round 0 alone on public data (the 2026 FeMoco code and data, the smaller
   iron-sulfur models), with the offline model + wiki as the floor baseline.
2. Show it where its authors live: a GitHub discussion in block2 or PySCF ("we
   built an agent harness on your public scripts; would you assess three
   tasks?"). Ask for an assessor, not a co-owner.
3. Then a one-page spec and a demo by email; then propose a FeMoco track to an
   existing arena.
4. Hidden targets come from the co-owner: new spin states or intermediates they
   compute and hold back until the round closes.

## Action items in Linear (2026-12-24)

| Issue | Project | What |
|---|---|---|
| [QIM-55](https://linear.app/qimono-workspace/issue/QIM-55) | FUNDAMENTO | FeMoco arena, round 0 design |
| [QIM-56](https://linear.app/qimono-workspace/issue/QIM-56) | FUNDAMENTO | Study and dashboard: LLM wiki vs RAG vs out of the box |
| [QIM-57](https://linear.app/qimono-workspace/issue/QIM-57) | FUNDAMENTO | P15 proposal: a small local model in every initiative |
| [QIM-58](https://linear.app/qimono-workspace/issue/QIM-58) | FIDI | P1 trust foundation (ML-DSA verify, key ceremony, attested Guix) |
| [QIM-59](https://linear.app/qimono-workspace/issue/QIM-59) | FIDI | First signed releases, `fidi check` says level 1 |
| [QIM-60](https://linear.app/qimono-workspace/issue/QIM-60) | FIDI | `fidi verify` and the badge for third parties |
| [QIM-61](https://linear.app/qimono-workspace/issue/QIM-61) | FIDI | Agent provenance: signed contributions, hall of fame |

Note: FIDI already defines the badge (level 1 adopted 2026-12-09, `fidi/Qimono-quantum-ready-badge.md`), so the Q-ready badge loop is closer than it looked.

## How we will know it is tipping

- **Viral coefficient k** = new adopters each adopter brings. Above 1 in a pond,
  growth feeds itself.
- **North star:** external projects built the Qimono (TM) way (badge, factors or
  `qimono new`).
- **For agents:** MCP installs and sessions; the wiki-versus-web ratio in
  [rank.md](../rank.md).
- **For people:** time to first wow; time to first review of a contribution.

## Open questions

Albert's answers, 2026-12-28:

- **Pond:** large language models, through the contest. Execution is the problem, not the choice.
- **Wow:** the TV, remote and watch demo ([QIM-62](https://linear.app/qimono-workspace/issue/QIM-62)).
- **Paradox to profit from:** [the checking paradox](checking-paradox.md) and
  [experience is scarce](experience-is-scarce.md).

Still open:

- Which pond first?
- What is our 30-second wow, and can a stranger reach it from a phone?
- Which check does the Q-ready badge certify, exactly?
- Who in the FeMoco community would co-own a benchmark with us?

## Sources

- Malcolm Gladwell, *The Tipping Point* (2000) and *Revenge of the Tipping Point* (2024).
- Andrew Chen, *The Cold Start Problem* (2021); Chris Dixon, "Come for the tool, stay for the network" (2015).
- Eric S. Raymond, *The Cathedral and the Bazaar* (1997).
- Damon Centola et al., "Experimental evidence for tipping points in social convention", *Science* (2018).
- [OpenSSH and post-quantum cryptography](https://www.openssh.org/pq.html).
- [Cloudflare: Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap/).
- [OpenAI: the Agentic AI Foundation](https://openai.com/index/agentic-ai-foundation/) (AGENTS.md and MCP under the Linux Foundation).
- [The /llms.txt proposal](https://llmstxt.org/).
- David Heinemeier Hansson, [Omarchy is out](https://world.hey.com/dhh/omarchy-is-out-4666dd31); [The New Stack on Omarchy](https://thenewstack.io/what-is-omarchy-linux-and-why-is-37signals-moving-to-it/).
- [Coinbase: introducing x402](https://www.coinbase.com/developer-platform/discover/launches/x402) (May 2025); [Solana Foundation: agentic payments with x402](https://solana.com/news/webinar-recap-agentic-payments) (August 2026).
- [European Commission: post-quantum cryptography](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography).
- Reiher et al., "Elucidating reaction mechanisms on quantum computers", [arXiv:1605.03590](https://arxiv.org/abs/1605.03590) (PNAS 2017).
- [Quantum algorithms for scientific computing, arXiv:2312.14904](https://arxiv.org/abs/2312.14904) (Haber–Bosch energy and food figures).
- Zhai et al., classical FeMoco benchmark, [arXiv:2601.04621](https://arxiv.org/abs/2601.04621) (2026), and its notes in the Kad-VANTEJO wiki (`mit-x-pro-wiki/wiki/analyses/femoco-classical-benchmark-2026.md`).

## Related

- [The new SEO](seo-for-llms.md): how an agent comes to choose us.
- [David vs Goliath](david-vs-goliath.md): where we win against giants; this page is how we get picked.
- [Mission](../culture/mission.md) and [Vision](../culture/vision.md): "the most appealing place for capable agents and people to build together" is the tipping point, written as a goal.
- [Model Context Protocol (MCP)](../concepts/mcp.md): the door agents walk through.
- [LLM wiki](../concepts/llm-wiki.md) and [wiki rank](../concepts/wiki-rank.md): the Maven, and how we measure it.
- [Quantum-benchmarked](../concepts/quantum-benchmarked.md): the honest framing for the FeMoco challenge.
- [Harvest now, decrypt later](../concepts/harvest-now-decrypt-later.md): the overstory we ride.
- [GTD at Qimono (TM)](../concepts/gtd-at-qimono.md): the experiments wait in the incubator until launched.

## Was this useful?

- [ ] Useful
- [ ] Outdated
- [ ] Incomplete
- [ ] Other:

In Obsidian, tick a box (and write after "Other:") and commit; the next
[wiki rank](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/concepts/wiki-rank.md)
run counts it and clears the boxes. On GitHub, [send feedback](https://github.com/qimono-repos/lancxu/issues/new?title=Wiki%20feedback%3A%20wiki/strategy/tipping-point.md&body=Page%3A%20https%3A//github.com/qimono-repos/fundamento/blob/trunk/wiki/strategy/tipping-point.md%0AUseful%20/%20outdated%20/%20incomplete%20/%20other%3A%20).
