# Compact PR dependency graphs — #2296, #2337, #2467, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2296](#pr-2296) · [#2337](#pr-2337) · [#2467](#pr-2467) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. The full tree depth is calculated before display truncation; cycles stop before revisiting a PR. Every PR node shows title, current label-based status, and age in whole elapsed days as of 2026-11-19 UTC. Color indicates age: green 0–7 days, yellow 8–14, orange 15–21, red 22 or older. Each node shows at most two direct unmerged dependencies, prioritizing reviewer-needed dependencies. `... (+N more)` marks other direct unmerged dependencies and `... (more levels)` marks further dependencies beyond level four. Dashed arrows indicate checked/complete dependencies; solid arrows indicate outstanding dependencies.

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 5 days"]
class N1 ageFresh;
N3["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 25 days"]
class N3 ageOld;
N4["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-found-no-errors<br/>age: 32 days"]
class N4 ageOld;
N1 --> N3
N3 --> N4
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>awaiting-dependencies<br/>age: 4 days"]
class N1 ageFresh;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>awaiting-review<br/>age: 25 days"]
class N3 ageOld;
N4["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>awaiting-dependencies<br/>age: 10 days"]
class N4 ageRecent;
N5["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 11 days"]
class N5 ageRecent;
N1 --> N3
N1 --> N4
N4 --> N3
N4 --> N5
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-2467"></a>
## #2467 — BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2467 BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem<br/>awaiting-review · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N3["#2448 HardSphereDynamicsAndKineticLimits: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 3 days"]
class N3 ageFresh;
N4["#2231 Add classical ergodic theory, entropy and flows roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 7 days"]
class N4 ageFresh;
N5["#1335 ArithmeticDynamics: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 29 days"]
class N5 ageOld;
N6["#1017 Heights, rational points and obstructions<br/>ai-found-no-errors<br/>age: 33 days"]
class N6 ageOld;
N7["#1046 Effective Diophantine methods and exact rational points<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
L1046_64["... (more levels)"]
class L1046_64 more;
M1335_66["... (+1 more"]
class M1335_66 more;
N1 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N5 --> N7
N7 --> L1046_64
N5 --> M1335_66
```

PR links: [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) · [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448) · [#2231](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2231) · [#1335](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1335) · [#1017](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 10 days"]
class N1 ageRecent;
N3["#1493 RefinedTraceMethods: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 25 days"]
class N3 ageOld;
N4["#1064 p-adic cohomology comparisons<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 32 days"]
class N4 ageOld;
N5["#1425 HabiroRings: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 27 days"]
class N5 ageOld;
N6["#1428 HabiroCohomologyFoundations: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 27 days"]
class N6 ageOld;
N7["#1458 SolidAnalyticRings: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["#2288 VStackSheavesAndLisseCategoriesPartII: roadmap<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 5 days"]
class N8 ageFresh;
M1425_99["... (+1 more"]
class M1425_99 more;
M1493_101["... (+2 more"]
class M1493_101 more;
N1 --> N3
N3 --> N4
N3 --> N5
N5 --> N6
N6 --> N4
N5 --> N7
N7 --> N8
N5 --> M1425_99
N3 --> M1493_101
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1493](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493) · [#1064](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064) · [#1425](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1425) · [#1428](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1428) · [#1458](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1458) · [#2288](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2288)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 11 days"]
class N1 ageRecent;
N3["#1222 OrthogonalTamagawaAndLatticeMass: comparisons, arbitrary masses and class counts<br/>ai-found-no-errors · awaiting-human-approval<br/>age: 30 days"]
class N3 ageOld;
N4["#1707 feat: roadmap for hyperelliptic curves<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 21 days"]
class N4 ageAging;
N5["#1017 Heights, rational points and obstructions<br/>ai-found-no-errors<br/>age: 33 days"]
class N5 ageOld;
N6["#1046 Effective Diophantine methods and exact rational points<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
M1707_132["... (+2 more"]
class M1707_132 more;
M1930_134["... (+1 more"]
class M1930_134 more;
N1 --> N3
N1 --> N4
N4 --> N5
N4 --> N6
N6 --> N5
N4 --> M1707_132
N1 --> M1930_134
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#1222](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222) · [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) · [#1017](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046)
