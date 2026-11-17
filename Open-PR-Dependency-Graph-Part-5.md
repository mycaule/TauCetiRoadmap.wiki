# Compact PR dependency graphs — #2038, #2296, #2467, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2038](#pr-2038) · [#2296](#pr-2296) · [#2467](#pr-2467) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-17 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2038"></a>
## #2038 — ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#931 Roadmap: GL₂ automorphic representations and transfer<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved<br/>age: 34 days"]
class N8 ageOld;
N9["#965 AdicCoefficientsAndComparisons: adic coefficients and scheme–v-sheaf comparisons<br/>ai-approved<br/>age: 33 days"]
class N9 ageOld;
N10["... (+2 more)"]
class N10 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N2 --> N7
N7 --> N8
N7 --> N9
N7 --> N10
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#966](https://github.com/TauCetiProject/TauCetiRoadmap/pull/966) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#965](https://github.com/TauCetiProject/TauCetiRoadmap/pull/965)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 10)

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
N6["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N6 ageOld;
N7["#1171 ArithmeticStatisticsPartI: families, heights and local specifications<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["#1172 ArithmeticStatisticsPartIV: finite groups, matrix laws and moment tools<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N9 ageOld;
N10["... (more levels)"]
class N10 more;
N11["... (+2 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N7 --> N8
N6 --> N9
N9 --> N10
N6 --> N11
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1171](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171) · [#1172](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172)

<a id="pr-2467"></a>
## #2467 — BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem (depth 14)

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
N3["#2231 Add classical ergodic theory, entropy and flows roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
class N3 ageFresh;
N4["#1335 ArithmeticDynamics: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N4 ageOld;
N5["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1046 Effective Diophantine methods and exact rational points<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+2 more)"]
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

PR links: [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) · [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448) · [#2231](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2231) · [#1335](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1335) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved<br/>age: 28 days"]
class N2 ageOld;
N3["#1493 RefinedTraceMethods: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
class N3 ageOld;
N4["#1057 Prismatic cohomology, Part I: delta rings, prisms and relative cohomology<br/>ai-approved<br/>age: 31 days"]
class N4 ageOld;
N5["#1064 p-adic cohomology comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N5 ageOld;
N6["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N6 ageOld;
N7["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["#1035 Completed cohomology, homology and arithmetic towers, Part II<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N9 ageOld;
N10["#1005 Roadmap: Hilbert modular varieties and quaternionic Shimura curves<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N10 ageOld;
N11["... (more levels)"]
class N11 more;
N12["... (+6 more)"]
class N12 more;
N13["... (+7 more)"]
class N13 more;
N1 --> N2
N1 --> N3
N3 --> N4
N3 --> N5
N5 --> N6
N6 --> N7
N7 --> N8
N5 --> N9
N9 --> N7
N9 --> N10
N10 --> N11
N5 --> N12
N3 --> N13
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1493](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493) · [#1057](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057) · [#1064](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064) · [#966](https://github.com/TauCetiProject/TauCetiRoadmap/pull/966) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#1035](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035) · [#1005](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base (depth 20)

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
N4["#924 Roadmap: automorphic L-functions and local factors<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["... (+6 more)"]
class N6 more;
N7["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N7 ageOld;
N8["#1171 ArithmeticStatisticsPartI: families, heights and local specifications<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N9 ageOld;
N10["... (more levels)"]
class N10 more;
N11["... (+1 more)"]
class N11 more;
N12["#1172 ArithmeticStatisticsPartIV: finite groups, matrix laws and moment tools<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N12 ageOld;
N13["... (+2 more)"]
class N13 more;
N14["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N14 ageAging;
N15["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved<br/>age: 28 days"]
class N15 ageOld;
N16["#1418 ArithmeticKTheory: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N16 ageOld;
N17["... (+3 more)"]
class N17 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N3 --> N5
N3 --> N6
N2 --> N7
N7 --> N8
N8 --> N5
N8 --> N9
N9 --> N10
N8 --> N11
N7 --> N12
N12 --> N8
N7 --> N13
N1 --> N14
N14 --> N15
N14 --> N16
N16 --> N4
N16 --> N15
N1 --> N17
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#1222](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222) · [#999](https://github.com/TauCetiProject/TauCetiRoadmap/pull/999) · [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1171](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) · [#1172](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172) · [#1691](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1418](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418)
