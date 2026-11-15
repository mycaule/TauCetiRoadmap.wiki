# Compact PR dependency graphs — #1747, #2298, #1522, #2339, #1059

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1747](#pr-1747) · [#2298](#pr-2298) · [#1522](#pr-1522) · [#2339](#pr-2339) · [#1059](#pr-1059)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-15 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1747 PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions<br/>ai-approved · awaiting-dependencies<br/>age: 17 days"]
class N1 ageAging;
N2["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved<br/>age: 31 days"]
class N4 ageOld;
N5["... (+1 more)"]
class N5 more;
N1 --> N2
N2 --> N3
N3 --> N4
N2 --> N4
N1 --> N3
N1 --> N5
```

PR links: [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

<a id="pr-2298"></a>
## #2298 — RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2298 RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types<br/>ai-approved · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N2["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved<br/>age: 31 days"]
class N3 ageOld;
N4["#871 Arithmetic locally symmetric spaces and their cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N6 ageOld;
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#1689 Roadmap: integral Hecke algebras and Galois determinants<br/>ai-approved<br/>age: 18 days"]
class N10 ageAging;
N1 --> N2
N2 --> N3
N1 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N7 --> N8
N5 --> N7
N5 --> N9
N4 --> N10
```

PR links: [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) · [#871](https://github.com/TauCetiProject/TauCetiRoadmap/pull/871) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#1689](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689)

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: group schemes over a base (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1522 GroupSchemesOverABase: group schemes over a base<br/>ai-approved · awaiting-dependencies<br/>age: 21 days"]
class N1 ageAging;
N2["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["... (+1 more)"]
class N7 more;
N8["... (+1 more)"]
class N8 more;
N9["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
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

<a id="pr-2339"></a>
## #2339 — RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2339 RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem<br/>ai-approved · awaiting-dependencies<br/>age: 0 days"]
class N1 ageFresh;
N2["#936 Four-manifold topology, controlled surgery and geometric examples<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N2 ageOld;
N3["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+5 more)"]
class N9 more;
N10["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N10 ageOld;
N11["... (+1 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N10
N3 --> N11
N2 --> N10
```

PR links: [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) · [#936](https://github.com/TauCetiProject/TauCetiRoadmap/pull/936) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N1 ageOld;
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["... (+1 more)"]
class N7 more;
N8["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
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
