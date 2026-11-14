# Compact PR dependency graphs — #2296, #2297, #2298, #1521, #2036

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2296](#pr-2296) · [#2297](#pr-2297) · [#2298](#pr-2298) · [#1521](#pr-1521) · [#2036](#pr-2036)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-14 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>no status label · awaiting-dependencies<br/>age: 0 days"]
class N1 ageFresh;
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296)

<a id="pr-2297"></a>
## #2297 — SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2297 SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen&#x27;s character forms and Mathai–Quillen forms<br/>no status label · awaiting-dependencies<br/>age: 0 days"]
class N1 ageFresh;
```

PR links: [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)

<a id="pr-2298"></a>
## #2298 — RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2298 RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types<br/>no status label · awaiting-dependencies<br/>age: 0 days"]
class N1 ageFresh;
```

PR links: [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298)

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 19 days"]
N2["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 27 days"]
N1--> N2
class N1 ageAging;
class N2 ageOld;
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2036 HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R)<br/>ai-approved · awaiting-dependencies<br/>age: 4 days"]
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
N3["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N6["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N7["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
N8["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
N1--> N2
N1--> N3
N3--> N4
N4--> N5
N5--> N6
N6--> M1
N5--> N7
N7--> M2
N3--> N8
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N8 ageOld;
```

PR links: [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
