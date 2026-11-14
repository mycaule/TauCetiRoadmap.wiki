# Compact PR dependency graphs — #2295, #2296, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2295](#pr-2295) · [#2296](#pr-2296) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-14 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 23)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>ai-approved · awaiting-dependencies<br/>age: 0 days"]
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
N3["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N4["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M6["... (more levels)"]
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M8["... (more levels)"]
M9["... (+1 more)"]
N10["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N11["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M12["... (more levels)"]
M13["... (+1 more)"]
N14["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N15["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N16["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M17["... (more levels)"]
N18["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M19["... (more levels)"]
M20["... (+1 more)"]
N21["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N22["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M23["... (more levels)"]
N24["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M25["... (more levels)"]
M26["... (+1 more)"]
M27["... (+4 more)"]
M28["... (+15 more)"]
N29["#1209 RelativeFarguesFontaine: relative Fargues–Fontaine curves and period geometry<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N30["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N31["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N32["#964 FarguesFontaineDiamonds: the Fargues–Fontaine curve as a diamond<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
N33["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N34["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M35["... (more levels)"]
N36["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M37["... (more levels)"]
N38["#965 AdicCoefficientsAndComparisons: adic coefficients and scheme–v-sheaf comparisons<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
N39["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M40["... (more levels)"]
N41["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M42["... (more levels)"]
M43["... (+1 more)"]
M44["... (+4 more)"]
N5--> M6
N4--> N5
N7--> M8
N4--> N7
N4--> M9
N3--> N4
N11--> M12
N10--> N11
N3--> N10
N3--> M13
N2--> N3
N16--> M17
N15--> N16
N18--> M19
N15--> N18
N15--> M20
N14--> N15
N22--> M23
N21--> N22
N24--> M25
N21--> N24
N21--> M26
N14--> N21
N14--> M27
N2--> N14
N2--> M28
N1--> N2
N30--> N31
N29--> N30
N34--> M35
N33--> N34
N36--> M37
N33--> N36
N32--> N33
N39--> M40
N38--> N39
N41--> M42
N38--> N41
N38--> M43
N32--> N38
N29--> N32
N29--> M44
N1--> N29
class N1 ageFresh;
class N2,N3,N4,N5,N7,N10,N11,N14,N15,N16,N18,N21,N22,N24,N29,N30,N31,N32,N33,N34,N36,N38,N39,N41 ageOld;
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#964](https://github.com/TauCetiProject/TauCetiRoadmap/pull/964) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#965](https://github.com/TauCetiProject/TauCetiRoadmap/pull/965)

<a id="pr-2296"></a>
## #2296 — PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes (depth 24)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2296 PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes<br/>ai-approved · awaiting-dependencies<br/>age: 0 days"]
N2["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
N3["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved<br/>age: 27 days"]
N4["#1777 OddOrderTheorem: Feit–Thompson and reusable local analysis<br/>ai-approved · awaiting-dependencies<br/>age: 14 days"]
N5["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M8["... (more levels)"]
N9["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M10["... (more levels)"]
M11["... (+1 more)"]
N12["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N13["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M14["... (more levels)"]
N15["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M16["... (more levels)"]
M17["... (+1 more)"]
M18["... (+4 more)"]
N19["#1708 feat: roadmap for finite group invariants<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
N20["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N21["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M22["... (more levels)"]
N23["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M24["... (more levels)"]
M25["... (+4 more)"]
N26["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N27["#1411 IntegralLattices: dyadic classification, reduction of forms and local densities; QuadraticFormInvariants: Checks<br/>awaiting-reviewer · awaiting-dependencies · draft<br/>age: 22 days"]
M28["... (more levels)"]
N29["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M30["... (more levels)"]
M31["... (+2 more)"]
M32["... (+2 more)"]
N2--> N3
N1--> N2
N7--> M8
N6--> N7
N9--> M10
N6--> N9
N6--> M11
N5--> N6
N13--> M14
N12--> N13
N15--> M16
N12--> N15
N12--> M17
N5--> N12
N5--> M18
N4--> N5
N21--> M22
N20--> N21
N23--> M24
N20--> N23
N20--> M25
N19--> N20
N27--> M28
N26--> N27
N29--> M30
N26--> N29
N26--> M31
N19--> N26
N19--> M32
N4--> N19
N1--> N4
class N1 ageFresh;
class N2,N19 ageAging;
class N3,N5,N6,N7,N9,N12,N13,N15,N20,N21,N23,N26,N27,N29 ageOld;
class N4 ageRecent;
```

PR links: [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) · [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1777](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1777) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#1708](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1708) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1411](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411)

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 30)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
N3["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N4["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N5["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N6["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N7["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M8["... (more levels)"]
M9["... (+6 more)"]
N10["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M11["... (+2 more)"]
N12["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N13["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N14["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M15["... (more levels)"]
N16["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N17["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
M18["... (+8 more)"]
M19["... (+1 more)"]
N1--> N2
N5--> N6
N7--> M8
N5--> N7
N5--> M9
N4--> N5
N4--> N10
N4--> M11
N3--> N4
N14--> M15
N13--> N14
N12--> N13
N16--> N17
N12--> N16
N3--> N12
N3--> M18
N1--> N3
N1--> M19
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N10,N12,N13,N14,N16,N17 ageOld;
```

PR links: [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N5["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M7["... (more levels)"]
N8["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M9["... (more levels)"]
M10["... (+1 more)"]
M11["... (+6 more)"]
N12["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M13["... (+2 more)"]
N14["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N15["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N16["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N17["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M18["... (more levels)"]
N19["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N20["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M21["... (more levels)"]
N22["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M23["... (more levels)"]
M24["... (+1 more)"]
N25["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N26["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N27["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M28["... (more levels)"]
N29["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M30["... (more levels)"]
M31["... (+1 more)"]
N32["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N33["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M34["... (more levels)"]
M35["... (+1 more)"]
M36["... (+6 more)"]
M37["... (+4 more)"]
N3--> N4
N6--> M7
N5--> N6
N8--> M9
N5--> N8
N5--> M10
N3--> N5
N3--> M11
N2--> N3
N2--> N12
N2--> M13
N1--> N2
N17--> M18
N16--> N17
N15--> N16
N20--> M21
N19--> N20
N22--> M23
N19--> N22
N15--> N19
N15--> M24
N14--> N15
N27--> M28
N26--> N27
N29--> M30
N26--> N29
N26--> M31
N25--> N26
N33--> M34
N32--> N33
N25--> N32
N25--> M35
N14--> N25
N14--> M36
N1--> N14
N1--> M37
class N1 ageFresh;
class N2,N3,N4,N5,N6,N8,N12,N14,N15,N16,N17,N19,N20,N22,N25,N26,N27,N29,N32,N33 ageOld;
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
