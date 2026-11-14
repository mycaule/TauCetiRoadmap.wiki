# Compact PR dependency graphs — #2295, #2038, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2295](#pr-2295) · [#2038](#pr-2038) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-14 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 20)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre&#x27;s problem and the Quillen–Suslin theorem<br/>no status label · awaiting-dependencies<br/>age: 0 days"]
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N3["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M2["... (more levels)"]
N8["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M3["... (more levels)"]
M4["... (+1 more)"]
M5["... (+1 more)"]
N9["#965 AdicCoefficientsAndComparisons: adic coefficients and scheme–v-sheaf comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
N10["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N11["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M6["... (more levels)"]
N12["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M7["... (more levels)"]
M8["... (+2 more)"]
N13["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N14["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M9["... (more levels)"]
N15["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M10["... (more levels)"]
M11["... (+1 more)"]
M12["... (+15 more)"]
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
N12--> M7
N10--> M8
N9--> N13
N13--> N14
N14--> M9
N13--> N15
N15--> M10
N9--> M11
N2--> M12
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15 ageOld;
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#965](https://github.com/TauCetiProject/TauCetiRoadmap/pull/965) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922)

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 21)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2038 Roadmap: ThetaInvariantsOfEuclideanLattices<br/>ai-approved · awaiting-dependencies<br/>age: 4 days"]
N2["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N3["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M2["... (more levels)"]
N8["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M3["... (more levels)"]
M4["... (+1 more)"]
M5["... (+1 more)"]
N9["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N10["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N11["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M6["... (more levels)"]
N12["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M7["... (more levels)"]
M8["... (+6 more)"]
N13["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N14["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N15["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N16["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M9["... (more levels)"]
N17["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M10["... (more levels)"]
M11["... (+1 more)"]
N18["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N19["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M12["... (more levels)"]
M13["... (+6 more)"]
N20["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M14["... (+2 more)"]
M15["... (+1 more)"]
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
N12--> M7
N2--> M8
N1--> N13
N13--> N14
N14--> N15
N15--> N16
N16--> M9
N15--> N17
N17--> M10
N15--> M11
N14--> N18
N18--> N19
N19--> M12
N14--> M13
N13--> N20
N13--> M14
N1--> M15
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16,N17,N18,N19,N20 ageOld;
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 30)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 4 days"]
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
N3["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N4["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
N5["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N6["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M2["... (more levels)"]
M3["... (+6 more)"]
N8["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N9["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M4["... (more levels)"]
N10["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M5["... (more levels)"]
M6["... (+2 more)"]
M7["... (+5 more)"]
N11["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N12["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N13["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M8["... (more levels)"]
N14["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M9["... (more levels)"]
M10["... (+1 more)"]
N15["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N16["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M11["... (more levels)"]
M12["... (+6 more)"]
M13["... (+8 more)"]
M14["... (+1 more)"]
N1--> N2
N1--> N3
N3--> N4
N4--> N5
N5--> N6
N6--> M1
N5--> N7
N7--> M2
N5--> M3
N4--> N8
N8--> N9
N9--> M4
N8--> N10
N10--> M5
N8--> M6
N4--> M7
N3--> N11
N11--> N12
N12--> N13
N13--> M8
N12--> N14
N14--> M9
N12--> M10
N11--> N15
N15--> N16
N16--> M11
N11--> M12
N3--> M13
N1--> M14
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16 ageOld;
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M2["... (more levels)"]
M3["... (+1 more)"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N8["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M4["... (more levels)"]
M5["... (+6 more)"]
N9["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M6["... (+2 more)"]
N10["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
N11["#1418 ArithmeticKTheory: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
N12["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N13["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M7["... (more levels)"]
N14["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M8["... (more levels)"]
M9["... (+6 more)"]
N15["#871 Arithmetic locally symmetric spaces and their cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N16["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M10["... (more levels)"]
N17["#1689 Roadmap: integral Hecke algebras and Galois determinants<br/>ai-approved<br/>age: 16 days"]
M11["... (+11 more)"]
N18["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M12["... (+3 more)"]
M13["... (+4 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N4--> N6
N6--> M2
N4--> M3
N3--> N7
N7--> N8
N8--> M4
N3--> M5
N2--> N9
N2--> M6
N1--> N10
N10--> N11
N11--> N12
N12--> N13
N13--> M7
N12--> N14
N14--> M8
N12--> M9
N11--> N15
N15--> N16
N16--> M10
N15--> N17
N11--> M11
N10--> N18
N10--> M12
N1--> M13
class N1 ageFresh;
class N10,N17 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N11,N12,N13,N14,N15,N16,N18 ageOld;
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1691](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691) · [#1418](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418) · [#871](https://github.com/TauCetiProject/TauCetiRoadmap/pull/871) · [#1689](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689)
