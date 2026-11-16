# Compact PR dependency graphs — #1929, #2297, #2346, #1521, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1929](#pr-1929) · [#2297](#pr-2297) · [#2346](#pr-2346) · [#1521](#pr-1521) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1929 FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity<br/>ai-approved<br/>age: 9 days"]
class N1 ageRecent;
```

PR links: [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)

<a id="pr-2297"></a>
## #2297 — SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2297 SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms<br/>ai-approved<br/>age: 3 days"]
class N1 ageFresh;
```

PR links: [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)

<a id="pr-2346"></a>
## #2346 — StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2346 StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems<br/>ai-approved<br/>age: 1 days"]
class N1 ageFresh;
```

PR links: [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
class N1 ageOld;
N2["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 30 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: group schemes over a base (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1522 GroupSchemesOverABase: group schemes over a base<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
class N1 ageOld;
N2["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N2 ageOld;
N3["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N3 ageOld;
N4["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["... (+1 more)"]
class N5 more;
N1 --> N2
N1 --> N3
N3 --> N2
N3 --> N4
N1 --> N5
```

PR links: [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879)
