# Compact PR dependency graphs — #1061, #1782, #1519, #2038, #2296

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1061](#pr-1061) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038) · [#2296](#pr-2296)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-15 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N1 ageOld;
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N2 ageOld;
N3["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N11 ageOld;
N12["... (+4 more)"]
class N12 more;
N13["... (+4 more)"]
class N13 more;
N14["#1313 Roadmap: motives and algebraic cycles<br/>no status label · awaiting-dependencies<br/>age: 25 days"]
class N14 ageOld;
N15["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N15 ageOld;
N16["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 26 days"]
class N16 ageOld;
N17["... (+1 more)"]
class N17 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N5
N3 --> N10
N2 --> N11
N11 --> N4
N11 --> N3
N11 --> N12
N2 --> N13
N1 --> N14
N14 --> N4
N14 --> N15
N15 --> N5
N15 --> N16
N14 --> N17
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1782 LocallyConvexDuality: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 14 days"]
class N1 ageRecent;
N2["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N2 ageOld;
N3["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N10 ageOld;
N11["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N11 ageOld;
N12["... (more levels)"]
class N12 more;
N13["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N13 ageOld;
N14["... (more levels)"]
class N14 more;
N15["... (+2 more)"]
class N15 more;
N16["... (+1 more)"]
class N16 more;
N17["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N17 ageOld;
N18["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 34 days"]
class N18 ageOld;
N19["... (+6 more)"]
class N19 more;
N20["... (+3 more)"]
class N20 more;
N21["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N21 ageOld;
N22["#854 Locally analytic distributions, growth and character spaces<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N22 ageOld;
N23["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N23 ageOld;
N24["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N24 ageOld;
N25["... (more levels)"]
class N25 more;
N26["#1310 Roadmap: (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N26 ageOld;
N27["... (+4 more)"]
class N27 more;
N28["... (+1 more)"]
class N28 more;
N29["... (+2 more)"]
class N29 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N10
N10 --> N11
N11 --> N12
N10 --> N13
N13 --> N14
N10 --> N15
N3 --> N16
N2 --> N17
N17 --> N18
N17 --> N4
N17 --> N19
N2 --> N20
N1 --> N21
N21 --> N22
N22 --> N23
N23 --> N24
N24 --> N25
N23 --> N11
N22 --> N26
N26 --> N18
N26 --> N23
N26 --> N27
N22 --> N28
N21 --> N2
N21 --> N29
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) · [#854](https://github.com/TauCetiProject/TauCetiRoadmap/pull/854) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 19)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N1 ageAging;
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N2 ageOld;
N3["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["... (+1 more)"]
class N7 more;
N8["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N8 ageOld;
N9["... (+1 more)"]
class N9 more;
N10["... (+7 more)"]
class N10 more;
N11["#1694 AlgebraicTopologyPartII: roadmap<br/>no status label · awaiting-dependencies<br/>age: 17 days"]
class N11 ageAging;
N12["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N12 ageOld;
N13["... (+4 more)"]
class N13 more;
N14["... (+2 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N5
N3 --> N7
N2 --> N8
N8 --> N3
N8 --> N4
N8 --> N9
N2 --> N10
N1 --> N11
N11 --> N3
N11 --> N12
N12 --> N3
N12 --> N8
N12 --> N13
N11 --> N14
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 21)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 Roadmap: ThetaInvariantsOfEuclideanLattices<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N1 ageFresh;
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["... (+6 more)"]
class N11 more;
N12["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 26 days"]
class N12 ageOld;
N13["... (+2 more)"]
class N13 more;
N14["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N14 ageOld;
N15["... (+6 more)"]
class N15 more;
N16["... (+1 more)"]
class N16 more;
N1 --> N2
N2 --> N3
N3 --> N4
N3 --> N5
N5 --> N6
N6 --> N7
N5 --> N8
N8 --> N9
N5 --> N10
N3 --> N11
N2 --> N12
N2 --> N13
N1 --> N14
N14 --> N6
N14 --> N5
N14 --> N15
N1 --> N16
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 24)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-approved · awaiting-dependencies<br/>age: 15 days"]
class N2 ageAging;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N10 ageOld;
N11["... (+1 more)"]
class N11 more;
N12["... (+4 more)"]
class N12 more;
N13["#1708 feat: roadmap for finite group invariants<br/>ai-approved · awaiting-dependencies<br/>age: 17 days"]
class N13 ageAging;
N14["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N14 ageOld;
N15["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N15 ageOld;
N16["... (more levels)"]
class N16 more;
N17["... (+1 more)"]
class N17 more;
N18["... (+2 more)"]
class N18 more;
N19["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>no status label · awaiting-dependencies<br/>age: 20 days"]
class N19 ageAging;
N20["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>no status label<br/>age: 28 days"]
class N20 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N10
N10 --> N4
N10 --> N5
N10 --> N11
N3 --> N12
N2 --> N13
N13 --> N3
N13 --> N14
N14 --> N10
N14 --> N15
N15 --> N16
N14 --> N17
N13 --> N18
N1 --> N19
N19 --> N20
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)
