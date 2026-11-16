# Compact PR dependency graphs — #1782, #1519, #2295, #2038, #2296

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2295](#pr-2295) · [#2038](#pr-2038) · [#2296](#pr-2296)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1782 LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces<br/>ai-approved · awaiting-dependencies<br/>age: 15 days"]
class N1 ageAging;
N2["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N4 ageOld;
N5["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1310 Roadmap: (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N9 ageOld;
N10["... (+1 more)"]
class N10 more;
N11["... (+2 more)"]
class N11 more;
N12["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N12 ageOld;
N13["#854 Locally analytic distributions, growth and character spaces<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N13 ageOld;
N14["... (+2 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N2 --> N9
N9 --> N3
N9 --> N5
N9 --> N10
N2 --> N11
N1 --> N12
N12 --> N13
N13 --> N7
N13 --> N4
N12 --> N2
N12 --> N14
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) · [#854](https://github.com/TauCetiProject/TauCetiRoadmap/pull/854)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 21 days"]
class N1 ageAging;
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N11 ageOld;
N12["... (+2 more)"]
class N12 more;
N13["... (+3 more)"]
class N13 more;
N14["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
class N14 ageAging;
N15["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N15 ageOld;
N16["... (+7 more)"]
class N16 more;
N17["... (+1 more)"]
class N17 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N4
N7 --> N8
N8 --> N9
N7 --> N10
N2 --> N11
N11 --> N3
N11 --> N4
N11 --> N12
N2 --> N13
N1 --> N14
N14 --> N3
N14 --> N15
N15 --> N3
N15 --> N4
N15 --> N16
N14 --> N17
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040)

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>no status label · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["#854 Locally analytic distributions, growth and character spaces<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N11 ageOld;
N12["#1310 Roadmap: (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N12 ageOld;
N13["#1309 Roadmap: Coleman power series<br/>ai-approved<br/>age: 26 days"]
class N13 ageOld;
N14["... (+11 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N4
N7 --> N8
N8 --> N9
N7 --> N10
N2 --> N11
N11 --> N12
N12 --> N8
N12 --> N13
N11 --> N5
N2 --> N14
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#854](https://github.com/TauCetiProject/TauCetiRoadmap/pull/854) · [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310) · [#1309](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309)

<a id="pr-2038"></a>
## #2038 — ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices (depth 18)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N8 ageOld;
N9["... (+1 more)"]
class N9 more;
N10["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N10 ageOld;
N11["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N11 ageOld;
N12["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N12 ageOld;
N13["... (+2 more)"]
class N13 more;
N14["... (+3 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N8
N3 --> N9
N2 --> N8
N1 --> N10
N10 --> N11
N11 --> N12
N12 --> N4
N12 --> N3
N11 --> N4
N11 --> N13
N10 --> N3
N10 --> N14
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 21)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-approved · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N2["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
class N2 ageAging;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["#1708 feat: roadmap for finite group invariants<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
class N11 ageAging;
N12["... (+2 more)"]
class N12 more;
N13["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N13 ageAging;
N14["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 29 days"]
class N14 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N4
N7 --> N8
N8 --> N9
N7 --> N10
N2 --> N11
N11 --> N3
N11 --> N4
N11 --> N12
N1 --> N13
N13 --> N14
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)
