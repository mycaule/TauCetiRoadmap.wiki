# Compact PR dependency graphs — #1523, #1783, #1926, #1929, #1060

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1523](#pr-1523) · [#1783](#pr-1783) · [#1926](#pr-1926) · [#1929](#pr-1929) · [#1060](#pr-1060)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR is represented by a clickable number and a separate, unlinked details box so only the number opens the PR. Colors show age as of 2026-11-11 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1523"]
D1["Pseudoline arrangements and oriented matroids&lt;br/&gt;no status label&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
N1~~~D1
class N1,D1 ageAging;
```
<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1783"]
D1["GrothendieckUniverses: roadmap&lt;br/&gt;no status label&lt;br/&gt;age: 10 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
N1~~~D1
class N1,D1 ageRecent;
```
<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1926"]
D1["LocallyPresentableCategories: locally pres…&lt;br/&gt;no status label&lt;br/&gt;age: 4 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
N1~~~D1
class N1,D1 ageFresh;
```
<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1929"]
D1["FiniteEquivalenceRelations: quotients by f…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 4 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
N1~~~D1
class N1,D1 ageFresh;
```
<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1060"]
D1["GrothendieckInfinityGroupoids: Grothendiec…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N2["#1227"]
D2["ai-approved&lt;br/&gt;age: 23 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N1~~~D1
N2~~~D2
N1-->N2
class N1,D1,N2,D2 ageOld;
```
