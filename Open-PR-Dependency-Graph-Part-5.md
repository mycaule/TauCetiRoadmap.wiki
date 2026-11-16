# Compact PR dependency graphs — #2038, #2296, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2038](#pr-2038) · [#2296](#pr-2296) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2038"></a>
## #2038 — ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N2 ageOld;
N3["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N3 ageOld;
N4["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N6 ageOld;
N7["... (+2 more)"]
class N7 more;
N1 --> N2
N1 --> N3
N3 --> N4
N4 --> N5
N4 --> N6
N3 --> N6
N3 --> N7
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
class N2 ageOld;
N3["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 30 days"]
class N3 ageOld;
N4["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
class N4 ageAging;
N5["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#1708 feat: roadmap for finite group invariants<br/>ai-approved · awaiting-dependencies<br/>age: 19 days"]
class N6 ageAging;
N7["#1154 InductionRestrictionPartII: fixed fibers, parity obstructions and reduced multipliers<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N7 ageOld;
N8["... (+1 more)"]
class N8 more;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N4 --> N6
N6 --> N5
N6 --> N7
N7 --> N5
N6 --> N8
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#1154](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1154)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 21)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N2 ageOld;
N3["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#1034 Commutative algebra for deformation theory and patching<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N4 ageOld;
N5["#872 Commutative algebra for deformation theory and patching, part II: Kawasaki's Cohen–Macaulay blowing-ups<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["... (+2 more)"]
class N6 more;
N7["#1493 RefinedTraceMethods: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
class N7 ageOld;
N8["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N9 ageOld;
N10["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N10 ageOld;
N11["... (more levels)"]
class N11 more;
N12["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N12 ageOld;
N13["#1057 Prismatic cohomology, Part I: delta rings, prisms and relative cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N13 ageOld;
N14["... (+8 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N5
N2 --> N6
N1 --> N7
N7 --> N8
N8 --> N9
N9 --> N10
N10 --> N11
N8 --> N12
N7 --> N13
N13 --> N8
N7 --> N14
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#1034](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034) · [#872](https://github.com/TauCetiProject/TauCetiRoadmap/pull/872) · [#1493](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) · [#1057](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base (depth 25)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base<br/>ai-approved · awaiting-dependencies<br/>age: 9 days"]
class N1 ageRecent;
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N2 ageOld;
N3["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N3 ageOld;
N4["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N6 ageOld;
N7["... (+4 more)"]
class N7 more;
N1 --> N2
N1 --> N3
N3 --> N4
N3 --> N5
N5 --> N4
N5 --> N6
N1 --> N7
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879)
