# Compact PR dependency graphs — #1997, #1061, #1782, #1519, #2038

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1997](#pr-1997) · [#1061](#pr-1061) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-14 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
N2["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N6["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M7["... (more levels)"]
M8["... (+6 more)"]
N9["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N10["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M11["... (more levels)"]
N12["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M13["... (more levels)"]
M14["... (+2 more)"]
N15["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 6 days"]
N4--> N5
N6--> M7
N4--> N6
N4--> M8
N3--> N4
N10--> M11
N9--> N10
N12--> M13
N9--> N12
N9--> M14
N3--> N9
N2--> N3
N1--> N2
N1--> N15
class N1,N15 ageFresh;
class N2 ageAging;
class N3,N4,N5,N6,N9,N10,N12 ageOld;
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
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
M28["... (+4 more)"]
N29["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N30["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N31["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N32["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M33["... (more levels)"]
N34["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N35["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M36["... (more levels)"]
N37["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M38["... (more levels)"]
M39["... (+1 more)"]
N40["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
N41["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N42["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M43["... (more levels)"]
N44["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 25 days"]
M45["... (+1 more)"]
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
N32--> M33
N31--> N32
N30--> N31
N35--> M36
N34--> N35
N37--> M38
N34--> N37
N30--> N34
N30--> M39
N29--> N30
N42--> M43
N41--> N42
N40--> N41
N40--> N44
N29--> N40
N29--> M45
N1--> N29
class N1,N2,N3,N4,N5,N7,N10,N11,N14,N15,N16,N18,N21,N22,N24,N29,N30,N31,N32,N34,N35,N37,N40,N41,N42,N44 ageOld;
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1782 LocallyConvexDuality: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 13 days"]
N2["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N3["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#1411 IntegralLattices: dyadic classification, reduction of forms and local densities; QuadraticFormInvariants: Checks<br/>awaiting-reviewer · awaiting-dependencies · draft<br/>age: 22 days"]
N5["#617 fix(LocalFieldsRamification): supply Hasse–Arf arithmetic and complete graded norms<br/>awaiting-reviewer<br/>age: 43 days"]
N6["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N7["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M8["... (more levels)"]
N9["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M10["... (more levels)"]
M11["... (+1 more)"]
M12["... (+2 more)"]
N13["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N14["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N15["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N16["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M17["... (more levels)"]
N18["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M19["... (more levels)"]
M20["... (+1 more)"]
M21["... (+6 more)"]
M22["... (+3 more)"]
N23["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N24["#854 Locally analytic distributions, growth and character spaces<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N25["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N26["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M27["... (more levels)"]
N28["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M29["... (more levels)"]
N30["#1310 Roadmap: (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N31["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N32["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M33["... (more levels)"]
M34["... (+4 more)"]
M35["... (+1 more)"]
N36["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N37["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N38["#1411 IntegralLattices: dyadic classification, reduction of forms and local densities; QuadraticFormInvariants: Checks<br/>awaiting-reviewer · awaiting-dependencies · draft<br/>age: 22 days"]
M39["... (more levels)"]
N40["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M41["... (more levels)"]
M42["... (+2 more)"]
N43["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N44["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N45["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M46["... (more levels)"]
M47["... (+6 more)"]
M48["... (+3 more)"]
M49["... (+2 more)"]
N4--> N5
N3--> N4
N7--> M8
N6--> N7
N9--> M10
N6--> N9
N6--> M11
N3--> N6
N3--> M12
N2--> N3
N13--> N14
N16--> M17
N15--> N16
N18--> M19
N15--> N18
N15--> M20
N13--> N15
N13--> M21
N2--> N13
N2--> M22
N1--> N2
N26--> M27
N25--> N26
N28--> M29
N25--> N28
N24--> N25
N30--> N31
N32--> M33
N30--> N32
N30--> M34
N24--> N30
N24--> M35
N23--> N24
N38--> M39
N37--> N38
N40--> M41
N37--> N40
N37--> M42
N36--> N37
N43--> N44
N45--> M46
N43--> N45
N43--> M47
N36--> N43
N36--> M48
N23--> N36
N23--> M49
N1--> N23
class N1 ageRecent;
class N2,N3,N4,N5,N6,N7,N9,N13,N14,N15,N16,N18,N23,N24,N25,N26,N28,N30,N31,N32,N36,N37,N38,N40,N43,N44,N45 ageOld;
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1411](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411) · [#617](https://github.com/TauCetiProject/TauCetiRoadmap/pull/617) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) · [#854](https://github.com/TauCetiProject/TauCetiRoadmap/pull/854) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 19)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N3["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M6["... (more levels)"]
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N8["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M9["... (more levels)"]
N10["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M11["... (more levels)"]
M12["... (+1 more)"]
N13["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N14["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N15["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M16["... (more levels)"]
N17["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M18["... (more levels)"]
M19["... (+1 more)"]
N20["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N21["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M22["... (more levels)"]
M23["... (+1 more)"]
M24["... (+7 more)"]
N25["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
N26["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N27["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N28["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M29["... (more levels)"]
N30["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N31["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M32["... (more levels)"]
N33["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M34["... (more levels)"]
M35["... (+1 more)"]
N36["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N37["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N38["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M39["... (more levels)"]
N40["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M41["... (more levels)"]
M42["... (+1 more)"]
N43["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
N44["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M45["... (more levels)"]
N46["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
M47["... (more levels)"]
M48["... (+1 more)"]
M49["... (+4 more)"]
M50["... (+2 more)"]
N5--> M6
N4--> N5
N3--> N4
N8--> M9
N7--> N8
N10--> M11
N7--> N10
N3--> N7
N3--> M12
N2--> N3
N15--> M16
N14--> N15
N17--> M18
N14--> N17
N14--> M19
N13--> N14
N21--> M22
N20--> N21
N13--> N20
N13--> M23
N2--> N13
N2--> M24
N1--> N2
N28--> M29
N27--> N28
N26--> N27
N31--> M32
N30--> N31
N33--> M34
N30--> N33
N26--> N30
N26--> M35
N25--> N26
N38--> M39
N37--> N38
N40--> M41
N37--> N40
N37--> M42
N36--> N37
N44--> M45
N43--> N44
N46--> M47
N43--> N46
N43--> M48
N36--> N43
N36--> M49
N25--> N36
N25--> M50
N1--> N25
class N1,N25 ageAging;
class N2,N3,N4,N5,N7,N8,N10,N13,N14,N15,N17,N20,N21,N26,N27,N28,N30,N31,N33,N36,N37,N38,N40,N43,N44,N46 ageOld;
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 21)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2038 Roadmap: ThetaInvariantsOfEuclideanLattices<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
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
N14["#1000 Roadmap: Arakelov geometry and heights of abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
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
M37["... (+1 more)"]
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

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1000](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
