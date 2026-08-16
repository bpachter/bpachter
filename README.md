# Ben Pachter

**Software Engineer · AI & Data Platforms** — Research Triangle, NC

I build data systems whose numbers can be trusted: knowledge graphs over primary public
records, deterministic verification gates in front of AI extraction, and the terminals
that put them on screen. The rule that runs through all of it — **a wrong number is worse
than no number** — is enforced in code, not in review comments.

**[Portfolio](https://bpachter.github.io) · [Case studies](https://bpachter.github.io/case-studies.html) · [Graph ontology guide](https://bpachter.github.io/graph-ontology/)**

---

### [Thessa](https://github.com/bpachter/thessa) — who depends on whom, from primary records

A knowledge graph of dependency across space, defense, AI infrastructure, energy and
critical minerals — 15,000+ organizations, 78,226 federal awards (~$1.98T), every edge
carrying the filing or award record it came from, ranked by how it can be trusted.
Free and open source, live at **[thessa.space](https://thessa.space)**.

[![Thessa terminal tour](https://raw.githubusercontent.com/bpachter/thessa/main/docs/media/thessa-tour.gif)](https://thessa.space)

### [Astraea](https://github.com/bpachter/astraea) — AI proposes. Code verifies. A person signs.

The governance pattern extracted from Thessa, public and runnable: a C#/.NET
reconciliation gate that refuses what does not tie out (with named failure modes), a
Django adjudication portal where approval is structurally impossible without a passing
verdict, and a React recon viewer with a 3D atlas of human metabolism built from
Human-GEM. On its first run against a production graph, the gate refused type demotions
on nodes holding **$10.9B in federal contracts** that a name-shape heuristic had misread.

[![The layered-omics atlas](https://raw.githubusercontent.com/bpachter/astraea/main/docs/media/atlas.png)](https://github.com/bpachter/astraea)

### [Open-Weight Agent Safety](https://github.com/bpachter/open-weight-agent-safety) — measuring prompt injection where it actually runs

Measurement research on indirect prompt-injection attacks against locally-hosted
open-weight models: thousands of controlled trials on one consumer GPU, delivery
separated from obedience so a model too weak to call tools can't score "safe", and
statistics sized honestly to the data.

---

Smaller pieces live on the [portfolio shelf](https://bpachter.github.io/#work): a
power-grid capacity simulator, a US natural-gas supply/demand model, a data-center
waste-heat atlas, a GPU-native physics rendering museum, and a browser Python runtime.
