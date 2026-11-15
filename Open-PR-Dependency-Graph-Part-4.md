# Compact PR dependency graphs — #1522, #1059, #1520, #1927, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1522](#pr-1522) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-15 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1522 GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base<br/>no status label · awaiting-dependencies<br/>age: 20 days"]
class N1 ageAging;
N2["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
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
N8["... (+1 more)"]
class N8 more;
N9["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N9 ageOld;
N10["... (+4 more)"]
class N10 more;
N11["... (+3 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N5
N3 --> N7
N2 --> N4
N2 --> N8
N1 --> N9
N9 --> N3
N9 --> N2
N9 --> N10
N1 --> N11
```

PR links: [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 13)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>no status label · awaiting-dependencies<br/>age: 28 days"]
class N1 ageOld;
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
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
N10["... (+9 more)"]
class N10 more;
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
```

PR links: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) · [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849)

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>no status label · awaiting-dependencies<br/>age: 20 days"]
class N1 ageAging;
N2["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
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
N12["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>no status label · awaiting-dependencies<br/>age: 32 days"]
class N12 ageOld;
N13["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N13 ageOld;
N14["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
class N14 ageOld;
N15["... (more levels)"]
class N15 more;
N16["... (+1 more)"]
class N16 more;
N17["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N17 ageOld;
N18["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N18 ageOld;
N19["... (more levels)"]
class N19 more;
N20["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N20 ageOld;
N21["... (more levels)"]
class N21 more;
N22["... (+2 more)"]
class N22 more;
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
N12 --> N13
N13 --> N5
N13 --> N14
N14 --> N15
N13 --> N16
N12 --> N17
N17 --> N18
N18 --> N19
N17 --> N20
N20 --> N21
N12 --> N22
```

PR links: [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1927 TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#1520 GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi<br/>no status label · awaiting-dependencies<br/>age: 20 days"]
class N2 ageAging;
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N3 ageOld;
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["... (+6 more)"]
class N8 more;
N9["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>no status label · awaiting-dependencies<br/>age: 32 days"]
class N9 ageOld;
N10["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N10 ageOld;
N11["... (more levels)"]
class N11 more;
N12["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N12 ageOld;
N13["... (more levels)"]
class N13 more;
N14["... (+2 more)"]
class N14 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N4 --> N6
N6 --> N7
N4 --> N8
N3 --> N9
N9 --> N10
N10 --> N11
N9 --> N12
N12 --> N13
N9 --> N14
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)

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
N14["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 25 days"]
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
