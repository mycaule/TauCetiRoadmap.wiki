# Compact PR dependency graphs — #2297, #2038, #1997, #1521, #1927

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2297](#pr-2297) · [#2038](#pr-2038) · [#1997](#pr-1997) · [#1521](#pr-1521) · [#1927](#pr-1927)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. The full tree depth is calculated before display truncation; cycles stop before revisiting a PR. Every PR node shows title, current label-based status, and age in whole elapsed days as of 2026-11-19 UTC. Color indicates age: green 0–7 days, yellow 8–14, orange 15–21, red 22 or older. Each node shows at most two direct unmerged dependencies, prioritizing reviewer-needed dependencies. `... (+N more)` marks other direct unmerged dependencies and `... (more levels)` marks further dependencies beyond level four. Dashed arrows indicate checked/complete dependencies; solid arrows indicate outstanding dependencies.

<a id="pr-2297"></a>
## #2297 — SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2297 SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 5 days"]
class N1 ageFresh;
```

PR links: [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)

<a id="pr-2038"></a>
## #2038 — ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 10 days"]
class N1 ageRecent;
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038)

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>awaiting-dependencies<br/>age: 10 days"]
class N1 ageRecent;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>awaiting-review<br/>age: 25 days"]
class N3 ageOld;
N4["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 11 days"]
class N4 ageRecent;
N1 --> N3
N1 --> N4
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 25 days"]
class N1 ageOld;
N3["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-found-no-errors<br/>age: 32 days"]
class N3 ageOld;
N1 --> N3
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1927 TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 11 days"]
class N1 ageRecent;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>awaiting-review<br/>age: 25 days"]
class N3 ageOld;
N1 --> N3
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)
