# Compact PR dependency graphs — #2337, #2296, #2037, #2467, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2337](#pr-2337) · [#2296](#pr-2296) · [#2037](#pr-2037) · [#2467](#pr-2467) · [#1930](#pr-1930)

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
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1520 GrothendieckTopoi: Grothendieck topoi<br/>awaiting-review<br/>age: 24 days"]
class N2 ageOld;
N3["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 9 days"]
class N3 ageRecent;
N4["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-found-no-errors<br/>age: 10 days"]
class N4 ageRecent;
N1 --> N2
N1 --> N3
N3 --> N2
N3 --> N4
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 3)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 4 days"]
class N1 ageFresh;
N2["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 18 days"]
class N2 ageAging;
N3["#1708 feat: roadmap for finite group invariants<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 20 days"]
class N3 ageAging;
N4["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-found-no-errors<br/>age: 30 days"]
class N4 ageOld;
N5["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 24 days"]
class N5 ageOld;
N6["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-found-no-errors<br/>age: 31 days"]
class N6 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N1 --> N5
N5 --> N6
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 9 days"]
class N1 ageRecent;
N2["#1493 RefinedTraceMethods: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 24 days"]
class N2 ageOld;
N3["#1064 p-adic cohomology comparisons<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 31 days"]
class N3 ageOld;
N4["#1035 Completed cohomology, homology and arithmetic towers, Part II<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 31 days"]
class N4 ageOld;
N5["#1080 Prismatic cohomology, Part IV: logarithmic prismatic cohomology<br/>ai-found-no-errors<br/>age: 31 days"]
class N5 ageOld;
N6["#1425 HabiroRings: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 26 days"]
class N6 ageOld;
N7["#1230 Artin v-stacks, solid and lisse coefficient categories<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 29 days"]
class N7 ageOld;
N8["#1209 RelativeFarguesFontaine: relative Fargues–Fontaine curves and period geometry<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["#1428 HabiroCohomologyFoundations: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 26 days"]
class N9 ageOld;
N10["... (+3 more)"]
class N10 more;
N11["... (+2 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N3 --> N4
N3 --> N5
N2 --> N6
N6 --> N7
N7 --> N8
N6 --> N9
N9 --> N3
N6 --> N10
N2 --> N11
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1493](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493) · [#1064](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064) · [#1035](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035) · [#1080](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080) · [#1425](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1425) · [#1230](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230) · [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) · [#1428](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1428)

<a id="pr-2467"></a>
## #2467 — BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2467 BoltzmannGradLimitAndLanford: the Boltzmann–Grad limit and Lanford's theorem<br/>awaiting-review · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#2448 HardSphereDynamicsAndKineticLimits: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 2 days"]
class N2 ageFresh;
N3["#2231 Add classical ergodic theory, entropy and flows roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 6 days"]
class N3 ageFresh;
N4["#1335 ArithmeticDynamics: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 28 days"]
class N4 ageOld;
N5["#1046 Effective Diophantine methods and exact rational points<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 31 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1494 TropicalAndBerkovichArithmetic: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 24 days"]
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

PR links: [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) · [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448) · [#2231](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2231) · [#1335](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1335) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046) · [#1494](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1494)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 10 days"]
class N1 ageRecent;
N2["#1222 OrthogonalTamagawaAndLatticeMass: comparisons, arbitrary masses and class counts<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 29 days"]
class N2 ageOld;
N3["#1175 ArithmeticStatisticsPartV: fields and class-group statistics<br/>ai-found-no-errors<br/>age: 30 days"]
class N3 ageOld;
N4["#1707 feat: roadmap for hyperelliptic curves<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 20 days"]
class N4 ageAging;
N5["#1046 Effective Diophantine methods and exact rational points<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 31 days"]
class N5 ageOld;
N6["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
N7["#1017 Heights, rational points and obstructions<br/>ai-found-no-errors<br/>age: 32 days"]
class N7 ageOld;
N8["#1474 FunctionFieldArithmetic: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 25 days"]
class N8 ageOld;
N9["#1063 Metaplectic groups, Weil representations and automorphic theta kernels<br/>ai-found-no-errors<br/>age: 31 days"]
class N9 ageOld;
N10["#2284 LubinTateFormalModulesAndQuasiCanonicalLifts: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 4 days"]
class N10 ageFresh;
N11["#1209 RelativeFarguesFontaine: relative Fargues–Fontaine curves and period geometry<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 30 days"]
class N11 ageOld;
N12["#1487 GrossZagierAndArithmeticHeights: roadmap<br/>ai-found-no-errors · awaiting-dependencies<br/>age: 24 days"]
class N12 ageOld;
N13["... (more levels)"]
class N13 more;
N14["... (+2 more)"]
class N14 more;
N15["... (+1 more)"]
class N15 more;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N5 --> N7
N4 --> N8
N8 --> N9
N8 --> N10
N10 --> N11
N10 --> N12
N12 --> N13
N4 --> N14
N1 --> N15
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#1222](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222) · [#1175](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175) · [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) · [#1046](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046) · [#1021](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021) · [#1017](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017) · [#1474](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474) · [#1063](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063) · [#2284](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2284) · [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) · [#1487](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1487)
