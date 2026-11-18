# Compact PR dependency graphs — #2337, #2296, #2467, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2337](#pr-2337) · [#2296](#pr-2296) · [#2467](#pr-2467) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-18 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 9 days"]
class N2 ageRecent;
N3["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 10 days"]
class N3 ageRecent;
N4["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label<br/>age: 23 days"]
class N4 ageOld;
N1 --> N2
N2 --> N3
N2 --> N4
N1 --> N4
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-approved · awaiting-dependencies<br/>age: 4 days"]
class N1 ageFresh;
N2["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
class N2 ageOld;
N3["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 31 days"]
class N3 ageOld;
N4["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-approved · awaiting-dependencies<br/>age: 17 days"]
class N4 ageAging;
N5["#1708 feat: roadmap for finite group invariants<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N5 ageAging;
N6["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N6 ageOld;
N7["#1171 ArithmeticStatisticsPartI: families, heights and local specifications<br/>ai-approved<br/>age: 30 days"]
class N7 ageOld;
N8["#1172 ArithmeticStatisticsPartIV: finite groups, matrix laws and moment tools<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+2 more)"]
class N10 more;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N6 --> N8
N8 --> N9
N6 --> N10
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1171](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171) · [#1172](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172)

<a id="pr-2467"></a>
## #2467 — BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2467 BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem<br/>no status label · awaiting-dependencies<br/>age: 0 days"]
class N1 ageFresh;
N2["#2448 HardSphereDynamicsAndKineticLimits: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N2 ageFresh;
N3["#2231 Add classical ergodic theory, entropy and flows roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N3 ageFresh;
N4["#1335 ArithmeticDynamics: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N4 ageOld;
N5["#1017 Heights, rational points and obstructions<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1046 Effective Diophantine methods and exact rational points<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
```

PR links: [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) · [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448) · [#2231](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2231) · [#1335](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1335) · [#1017](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1493 RefinedTraceMethods: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
class N2 ageOld;
N3["#1057 Prismatic cohomology, Part I: delta rings, prisms and relative cohomology<br/>ai-approved<br/>age: 31 days"]
class N3 ageOld;
N4["#1064 p-adic cohomology comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N4 ageOld;
N5["#1035 Completed cohomology, homology and arithmetic towers, Part II<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N5 ageOld;
N6["#1005 Roadmap: Hilbert modular varieties and quaternionic Shimura curves<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["... (+4 more)"]
class N8 more;
N9["... (+6 more)"]
class N9 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N4 --> N3
N4 --> N8
N2 --> N9
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1493](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493) · [#1057](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057) · [#1064](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064) · [#1035](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035) · [#1005](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base<br/>ai-approved · awaiting-dependencies<br/>age: 10 days"]
class N1 ageRecent;
N2["#1222 OrthogonalTamagawaAndLatticeMass: comparisons, arbitrary masses and class counts<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N2 ageOld;
N3["#999 Roadmap: endoscopic transfer and unitary trace comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#1062 p-adic Hodge theory and geometric comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N4 ageOld;
N5["#1057 Prismatic cohomology, Part I: delta rings, prisms and relative cohomology<br/>ai-approved<br/>age: 31 days"]
class N5 ageOld;
N6["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N6 ageOld;
N7["#1171 ArithmeticStatisticsPartI: families, heights and local specifications<br/>ai-approved<br/>age: 30 days"]
class N7 ageOld;
N8["#1172 ArithmeticStatisticsPartIV: finite groups, matrix laws and moment tools<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["... (+2 more)"]
class N9 more;
N10["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N10 ageAging;
N11["#1418 ArithmeticKTheory: roadmap<br/>ai-approved<br/>age: 26 days"]
class N11 ageOld;
N12["... (+3 more)"]
class N12 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N2 --> N6
N6 --> N7
N6 --> N8
N8 --> N7
N6 --> N9
N1 --> N10
N10 --> N11
N1 --> N12
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#1222](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222) · [#999](https://github.com/TauCetiProject/TauCetiRoadmap/pull/999) · [#1062](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062) · [#1057](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1171](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171) · [#1172](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172) · [#1691](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691) · [#1418](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418)
