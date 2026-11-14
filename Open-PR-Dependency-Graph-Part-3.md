# Compact PR dependency graphs — #1747, #1058, #1522, #1059, #1520

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1747](#pr-1747) · [#1058](#pr-1058) · [#1522](#pr-1522) · [#1059](#pr-1059) · [#1520](#pr-1520)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-14 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1747 PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions<br/>ai-approved · awaiting-dependencies<br/>age: 15 days"]
N2["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N3["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N6["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N7["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
N8["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N9["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N10["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
M1["... (+1 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N2--> N6
N6--> N7
N1--> N8
N8--> N9
N9--> N10
N1--> M1
class N1 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10 ageOld;
```

PR links: [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)

<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1058 GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group<br/>ai-approved<br/>age: 27 days"]
N2["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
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
M8["... (+4 more)"]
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
class N1,N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12 ageOld;
```

PR links: [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1522 GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base<br/>ai-approved · awaiting-dependencies<br/>age: 19 days"]
N2["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N3["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N4["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N5["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N6["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M2["... (more levels)"]
N7["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N8["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N9["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M3["... (more levels)"]
N10["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N11["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M4["... (more levels)"]
N12["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M5["... (more levels)"]
M6["... (+1 more)"]
M7["... (+1 more)"]
N13["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N14["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N15["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N16["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M8["... (more levels)"]
N17["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N18["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 33 days"]
M9["... (+3 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N4--> N6
N6--> M2
N2--> N7
N7--> N8
N8--> N9
N9--> M3
N7--> N10
N10--> N11
N11--> M4
N10--> N12
N12--> M5
N7--> M6
N2--> M7
N1--> N13
N13--> N14
N14--> N15
N15--> N16
N16--> M8
N14--> N17
N17--> N18
N1--> M9
class N1 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16,N17,N18 ageOld;
```

PR links: [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 13)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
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
M8["... (+9 more)"]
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
class N1,N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12 ageOld;
```

PR links: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) · [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>ai-approved · awaiting-dependencies<br/>age: 19 days"]
N2["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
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
N9["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N10["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N11["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M6["... (more levels)"]
N12["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M7["... (more levels)"]
M8["... (+6 more)"]
N13["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N14["#1411 IntegralLattices: dyadic classification, reduction of forms and local densities; QuadraticFormInvariants: Checks<br/>awaiting-reviewer · awaiting-dependencies · draft<br/>age: 22 days"]
M9["... (more levels)"]
N15["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M10["... (more levels)"]
M11["... (+2 more)"]
M12["... (+2 more)"]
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
N13--> M11
N9--> M12
class N1 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15 ageOld;
```

PR links: [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1411](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411)
