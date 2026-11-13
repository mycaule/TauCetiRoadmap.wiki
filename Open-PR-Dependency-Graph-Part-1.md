# Compact PR dependency graphs — #1523, #1783, #1926, #1929, #1060

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1523](#pr-1523) · [#1783](#pr-1783) · [#1926](#pr-1926) · [#1929](#pr-1929) · [#1060](#pr-1060)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-13 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1523 Pseudoline arrangements and oriented matroids<br/>ai-approved<br/>age: 19 days"]
class N1 ageAging;
```

PR links: [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)

<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1783 GrothendieckUniverses: roadmap<br/>ai-approved<br/>age: 12 days"]
class N1 ageRecent;
```

PR links: [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)

<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 5 days"]
class N1 ageFresh;
```

PR links: [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1929 FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity<br/>ai-approved<br/>age: 5 days"]
class N1 ageFresh;
```

PR links: [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)

<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N2["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N1--> N2
class N1,N2 ageOld;
```

PR links: [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
