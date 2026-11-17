# Compact PR dependency graphs — #2339, #2346, #1521, #1782, #1927

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2339](#pr-2339) · [#2346](#pr-2346) · [#1521](#pr-1521) · [#1782](#pr-1782) · [#1927](#pr-1927)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-17 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2339"></a>
## #2339 — RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2339 RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem<br/>ai-approved<br/>age: 2 days"]
class N1 ageFresh;
```

PR links: [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339)

<a id="pr-2346"></a>
## #2346 — StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2346 StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems<br/>ai-approved<br/>age: 2 days"]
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
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
class N1 ageOld;
N2["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 30 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1782 LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
class N1 ageAging;
N2["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1927 TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets<br/>ai-approved · awaiting-dependencies<br/>age: 9 days"]
class N1 ageRecent;
N2["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label<br/>age: 23 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)
