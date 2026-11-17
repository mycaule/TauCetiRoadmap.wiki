# Compact PR dependency graphs — #1997, #2337, #1061, #1519, #2295

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1997](#pr-1997) · [#2337](#pr-2337) · [#1061](#pr-1061) · [#1519](#pr-1519) · [#2295](#pr-2295)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-17 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 9 days"]
class N2 ageRecent;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label<br/>age: 23 days"]
class N3 ageOld;
N1 --> N2
N1 --> N3
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>ai-approved · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N2["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N2 ageRecent;
N3["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 9 days"]
class N3 ageRecent;
N4["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label<br/>age: 23 days"]
class N4 ageOld;
N1 --> N2
N2 --> N3
N2 --> N4
N1 --> N4
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 3)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N1 ageOld;
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#2132 FourierDeligneTransform: roadmap<br/>ai-approved<br/>age: 6 days"]
class N3 ageFresh;
N4["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N4 ageOld;
N5["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N5 ageOld;
N6["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved<br/>age: 30 days"]
class N6 ageOld;
N7["#1266 Roadmap: hermitian K-theory of Poincaré categories<br/>ai-approved<br/>age: 28 days"]
class N7 ageOld;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N5 --> N6
N5 --> N7
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#1266](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
class N1 ageOld;
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#931 Roadmap: GL₂ automorphic representations and transfer<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#924 Roadmap: automorphic L-functions and local factors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N7 ageAging;
N8["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["... (+3 more)"]
class N9 more;
N10["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N10 ageOld;
N11["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N11 ageOld;
N12["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved<br/>age: 30 days"]
class N12 ageOld;
N13["#1266 Roadmap: hermitian K-theory of Poincaré categories<br/>ai-approved<br/>age: 28 days"]
class N13 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N1 --> N7
N7 --> N8
N8 --> N4
N8 --> N5
N8 --> N9
N7 --> N10
N10 --> N11
N11 --> N12
N11 --> N13
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) · [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#1266](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266)

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#2132 FourierDeligneTransform: roadmap<br/>ai-approved<br/>age: 6 days"]
class N4 ageFresh;
N5["#965 AdicCoefficientsAndComparisons: adic coefficients and scheme–v-sheaf comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["#927 Roadmap: six operations and duality for diamonds<br/>ai-approved<br/>age: 33 days"]
class N6 ageOld;
N7["... (+2 more)"]
class N7 more;
N1 --> N2
N2 --> N3
N3 --> N4
N2 --> N5
N5 --> N6
N2 --> N7
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132) · [#965](https://github.com/TauCetiProject/TauCetiRoadmap/pull/965) · [#927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/927)
