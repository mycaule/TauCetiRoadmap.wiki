# Compact PR dependency graphs — #1782, #1519, #2038, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 18)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1782 LocallyConvexDuality: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 11 days"]
N2["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N3["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N4["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N5["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
N6["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
M1["... (+6 more)"]
N7["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N8["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N9["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N10["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N11["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
N12["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
M2["... (+6 more)"]
N13["#1155 Specify compact quantum metric spaces and quantum GH geometry<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N14["#1149 Specify Heisenberg imprimitivity for phase-space lattices<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N15["#1145 Share real/complex smooth tensors and correct seminorm comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
M3["... (more levels)"]
N16["#1145 Share real/complex smooth tensors and correct seminorm comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N17["#1037 Automorphic forms on reductive groups<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
M4["... (more levels)"]
N18["#854 Locally analytic distributions, growth and character spaces<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
M6["... (+2 more)"]
N1--> N2
N2--> N3
N3--> N4
N3--> N5
N2--> N6
N2--> M1
N1--> N7
N7--> N8
N8--> N9
N9--> N10
N9--> N11
N8--> N12
N8--> M2
N7--> N13
N13--> N14
N14--> N15
N15--> M3
N13--> N16
N16--> N17
N17--> M4
N16--> N18
N18--> M5
N7--> M6
class N1 ageRecent;
class N5,N11 ageAging;
class N2,N3,N4,N6,N7,N8,N9,N10,N12,N13,N14,N15,N16,N17,N18 ageOld;
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) · [#1155](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1155) · [#1149](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1149) · [#1145](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1145) · [#1037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037) · [#854](https://github.com/TauCetiProject/TauCetiRoadmap/pull/854)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 20)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N2["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 15 days"]
N3["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N7["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
N8["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M3["... (+1 more)"]
M4["... (+1 more)"]
N9["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N10["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N11["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
N12["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M6["... (more levels)"]
M7["... (+1 more)"]
N13["#965 AdicCoefficientsAndComparisons: adic coefficients and scheme–v-sheaf comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
N14["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M8["... (more levels)"]
N15["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
M9["... (more levels)"]
M10["... (+2 more)"]
M11["... (+8 more)"]
M12["... (+3 more)"]
N16["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N17["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N18["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N19["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M13["... (more levels)"]
N20["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N21["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M14["... (more levels)"]
N22["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M15["... (more levels)"]
M16["... (+1 more)"]
M17["... (+1 more)"]
N23["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N24["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N25["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
M18["... (+8 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N3--> N6
N6--> N7
N7--> M2
N6--> N8
N6--> M3
N3--> M4
N2--> N9
N9--> N10
N10--> N11
N11--> M5
N10--> N12
N12--> M6
N10--> M7
N9--> N13
N13--> N14
N14--> M8
N13--> N15
N15--> M9
N13--> M10
N9--> M11
N2--> M12
N1--> N16
N16--> N17
N17--> N18
N18--> N19
N19--> M13
N17--> N20
N20--> N21
N21--> M14
N20--> N22
N22--> M15
N20--> M16
N17--> M17
N16--> N23
N23--> N24
N23--> N25
N16--> M18
class N1,N2,N25 ageAging;
class N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16,N17,N18,N19,N20,N21,N22,N23,N24 ageOld;
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#965](https://github.com/TauCetiProject/TauCetiRoadmap/pull/965) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 22)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2038 Roadmap: ThetaInvariantsOfEuclideanLattices<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
N2["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
N3["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
N8["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M3["... (more levels)"]
M4["... (+1 more)"]
M5["... (+1 more)"]
N9["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N10["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N11["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M6["... (more levels)"]
N12["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M7["... (+1 more)"]
M8["... (+6 more)"]
N13["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N14["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N15["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N16["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
N17["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
M9["... (+5 more)"]
M10["... (+1 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N3--> N6
N6--> N7
N7--> M2
N6--> N8
N8--> M3
N6--> M4
N3--> M5
N2--> N9
N9--> N10
N10--> N11
N11--> M6
N10--> N12
N10--> M7
N2--> M8
N1--> N13
N13--> N14
N14--> N15
N14--> N16
N13--> N17
N13--> M9
N1--> M10
class N1 ageFresh;
class N16 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N17 ageOld;
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 31)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N3["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 23 days"]
N4["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
N5["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N6["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N7["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N8["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M2["... (more levels)"]
M3["... (+7 more)"]
N9["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N10["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M4["... (more levels)"]
N11["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
M6["... (+3 more)"]
M7["... (+5 more)"]
N12["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N13["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N14["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M8["... (more levels)"]
N15["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M9["... (more levels)"]
M10["... (+1 more)"]
N16["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N17["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N18["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
M11["... (+7 more)"]
M12["... (+8 more)"]
M13["... (+1 more)"]
N1--> N2
N2--> N3
N1--> N4
N4--> N5
N5--> N6
N6--> N7
N7--> M1
N6--> N8
N8--> M2
N6--> M3
N5--> N9
N9--> N10
N10--> M4
N9--> N11
N11--> M5
N9--> M6
N5--> M7
N4--> N12
N12--> N13
N13--> N14
N14--> M8
N13--> N15
N15--> M9
N13--> M10
N12--> N16
N16--> N17
N16--> N18
N12--> M11
N4--> M12
N1--> M13
class N1 ageFresh;
class N18 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16,N17 ageOld;
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N3["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N4["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N5["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
N6["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
M1["... (+5 more)"]
N7["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 15 days"]
N8["#1418 ArithmeticKTheory: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
N9["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N10["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N11["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
N12["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N13["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
N14["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M3["... (more levels)"]
M4["... (+7 more)"]
M5["... (+13 more)"]
N15["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N16["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 23 days"]
M6["... (+3 more)"]
M7["... (+4 more)"]
N1--> N2
N2--> N3
N3--> N4
N3--> N5
N2--> N6
N2--> M1
N1--> N7
N7--> N8
N8--> N9
N9--> N10
N9--> N11
N8--> N12
N12--> N13
N13--> M2
N12--> N14
N14--> M3
N12--> M4
N8--> M5
N7--> N15
N15--> N16
N7--> M6
N1--> M7
class N1 ageFresh;
class N5,N7,N8,N11 ageAging;
class N2,N3,N4,N6,N9,N10,N12,N13,N14,N15,N16 ageOld;
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) · [#1691](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691) · [#1418](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
