# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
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
N9["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N10["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N11["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
M6["... (+10 more)"]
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
N9--> N11
N2--> M6
class N11 ageAging;
class N1,N2,N3,N4,N5,N6,N7,N8,N9,N10 ageOld;
```

PR links: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) · [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N2["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
M3["... (+1 more)"]
N7["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N8["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N9["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
M4["... (+7 more)"]
N10["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N11["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N12["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
N13["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M6["... (more levels)"]
M7["... (+7 more)"]
N14["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N15["#1411 IntegralLattices: dyadic classification, reduction of forms and local densities; QuadraticFormInvariants: Checks<br/>awaiting-reviewer · awaiting-dependencies · draft<br/>age: 21 days"]
M8["... (more levels)"]
N16["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M9["... (more levels)"]
M10["... (+5 more)"]
M11["... (+3 more)"]
M12["... (+1 more)"]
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
N7--> N9
N3--> M4
N2--> N10
N10--> N11
N11--> N12
N12--> M5
N11--> N13
N13--> M6
N11--> M7
N10--> N14
N14--> N15
N15--> M8
N14--> N16
N16--> M9
N14--> M10
N10--> M11
N2--> M12
class N1,N9,N15 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N10,N11,N12,N13,N14,N16 ageOld;
```

PR links: [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1411](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1927 TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi<br/>ai-approved · awaiting-dependencies<br/>age: 5 days"]
N2["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M2["... (more levels)"]
M3["... (+7 more)"]
N7["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N8["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M4["... (more levels)"]
N9["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
M6["... (+3 more)"]
M7["... (+1 more)"]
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
N7--> N9
N9--> M5
N7--> M6
N3--> M7
class N1 ageFresh;
class N2 ageAging;
class N3,N4,N5,N6,N7,N8,N9 ageOld;
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856)

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 4 days"]
N2["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M2["... (more levels)"]
M3["... (+7 more)"]
N7["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N8["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M4["... (more levels)"]
N9["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
M6["... (+3 more)"]
M7["... (+1 more)"]
N10["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 5 days"]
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
N7--> N9
N9--> M5
N7--> M6
N3--> M7
N1--> N10
class N1,N10 ageFresh;
class N2 ageAging;
class N3,N4,N5,N6,N7,N8,N9 ageOld;
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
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
N9["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N10["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N11["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M6["... (more levels)"]
N12["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M7["... (more levels)"]
M8["... (+1 more)"]
N13["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
N14["#1167 AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system<br/>ai-approved · awaiting-author<br/>age: 24 days"]
N15["#1688 Roadmap: smooth representations of local groups (depends on #785)<br/>ai-approved · awaiting-author<br/>age: 15 days"]
M9["... (+7 more)"]
M10["... (+4 more)"]
N16["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-author · awaiting-dependencies<br/>age: 23 days"]
N17["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N18["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N19["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M11["... (more levels)"]
N20["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N21["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M12["... (more levels)"]
N22["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M13["... (+1 more)"]
M14["... (+1 more)"]
N23["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
N24["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N25["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M15["... (more levels)"]
N26["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M16["... (more levels)"]
M17["... (+5 more)"]
N27["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N28["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M18["... (more levels)"]
N29["#792 Roadmap: adelic algebraic groups (depends on #785)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
M19["... (more levels)"]
M20["... (+7 more)"]
M21["... (+8 more)"]
M22["... (+1 more)"]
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
N13--> N15
N9--> M9
N2--> M10
N1--> N16
N16--> N17
N17--> N18
N18--> N19
N19--> M11
N17--> N20
N20--> N21
N21--> M12
N20--> N22
N20--> M13
N17--> M14
N16--> N23
N23--> N24
N24--> N25
N25--> M15
N24--> N26
N26--> M16
N24--> M17
N23--> N27
N27--> N28
N28--> M18
N27--> N29
N29--> M19
N27--> M20
N23--> M21
N16--> M22
class N15 ageAging;
class N1,N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N16,N17,N18,N19,N20,N21,N22,N23,N24,N25,N26,N27,N28,N29 ageOld;
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875)
