# Compact PR dependency graphs — #1521, #2036, #1747, #1058, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#2036](#pr-2036) · [#1747](#pr-1747) · [#1058](#pr-1058) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N2["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
N3["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 23 days"]
N4["#1901 HigherToposTheory: roadmap for HTT and HA chapter 1 (draft)<br/>draft<br/>age: 5 days"]
M1["... (+1 more)"]
N1--> N2
N2--> N3
N1--> N4
N1--> M1
class N4 ageFresh;
class N1 ageAging;
class N2,N3 ageOld;
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) · [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227) · [#1901](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901)

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2036 HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R)<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N3["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 23 days"]
N4["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
N5["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N6["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N7["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N8["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M2["... (+1 more)"]
N9["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved · awaiting-dependencies<br/>age: 24 days"]
N10["#1227 Homotopy foundations for algebraic K-theory<br/>ai-approved · awaiting-author<br/>age: 23 days"]
M3["... (+1 more)"]
M4["... (+1 more)"]
N1--> N2
N2--> N3
N1--> N4
N4--> N5
N5--> N6
N6--> N7
N7--> M1
N6--> N8
N6--> M2
N4--> N9
N9--> N10
N4--> M3
N1--> M4
class N1 ageFresh;
class N2,N3,N4,N5,N6,N7,N8,N9,N10 ageOld;
```

PR links: [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1747 PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions<br/>ai-approved · awaiting-dependencies<br/>age: 14 days"]
N2["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N3["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N5["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
M1["... (more levels)"]
N6["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M2["... (+1 more)"]
N7["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N8["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
N9["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
N10["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M3["... (+1 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N2--> N6
N2--> M2
N1--> N7
N7--> N8
N8--> N9
N9--> N10
N1--> M3
class N1 ageRecent;
class N2,N3,N4,N5,N6,N7,N8,N9,N10 ageOld;
```

PR links: [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)

<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1058 GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group<br/>no status label<br/>age: 26 days"]
N2["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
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
M6["... (+5 more)"]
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

PR links: [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792) · [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) · [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1522 GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base<br/>ai-approved · awaiting-dependencies<br/>age: 18 days"]
N2["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N3["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N4["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N5["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M1["... (more levels)"]
N6["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M2["... (+1 more)"]
N7["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N8["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N9["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M3["... (more levels)"]
N10["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N11["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
M4["... (more levels)"]
N12["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M5["... (+1 more)"]
M6["... (+1 more)"]
M7["... (+1 more)"]
N13["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N14["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N15["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
N16["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
M8["... (more levels)"]
N17["#820 Diamonds and v-stacks<br/>ai-approved · awaiting-author<br/>age: 31 days"]
M9["... (+1 more)"]
M10["... (+3 more)"]
N1--> N2
N2--> N3
N3--> N4
N4--> N5
N5--> M1
N4--> N6
N4--> M2
N2--> N7
N7--> N8
N8--> N9
N9--> M3
N7--> N10
N10--> N11
N11--> M4
N10--> N12
N10--> M5
N7--> M6
N2--> M7
N1--> N13
N13--> N14
N14--> N15
N15--> N16
N16--> M8
N14--> N17
N14--> M9
N1--> M10
class N1 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N16,N17 ageOld;
```

PR links: [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
