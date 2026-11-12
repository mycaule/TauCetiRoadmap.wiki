# Compact PR dependency graphs — #1523, #1783, #1926, #1929, #1060

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1523](#pr-1523) · [#1783](#pr-1783) · [#1926](#pr-1926) · [#1929](#pr-1929) · [#1060](#pr-1060)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. PR number links are embedded in each label, so only the number is clickable while the title, status, and age remain visible and unlinked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523'&gt;#1523&lt;/a&gt; Pseudoline arrangements and oriented matroids&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
class N1 ageAging;
```
<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783'&gt;#1783&lt;/a&gt; GrothendieckUniverses: roadmap&lt;br/&gt;ai-approved&lt;br/&gt;age: 11 days"]
class N1 ageRecent;
```
<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926'&gt;#1926&lt;/a&gt; LocallyPresentableCategories: locally pres…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
class N1 ageFresh;
```
<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929'&gt;#1929&lt;/a&gt; FiniteEquivalenceRelations: quotients by f…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 4 days"]
class N1 ageFresh;
```
<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060'&gt;#1060&lt;/a&gt; GrothendieckInfinityGroupoids: Grothendiec…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N1-->N2
class N1,N2 ageOld;
```
