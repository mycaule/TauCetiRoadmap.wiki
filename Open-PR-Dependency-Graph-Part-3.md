# Compact PR dependency graphs — #1521, #2036, #1747, #2298, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#2036](#pr-2036) · [#1747](#pr-1747) · [#2298](#pr-2298) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-15 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1521 HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N1 ageAging;
N2["#1060 GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models<br/>no status label<br/>age: 28 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) · [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability of general linear groups (depth 5)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2036 HomologicalStabilityOfGeneralLinearGroups: homological stability of general linear groups<br/>no status label · awaiting-dependencies<br/>age: 6 days"]
class N1 ageFresh;
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 26 days"]
class N2 ageOld;
N3["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N3 ageOld;
N4["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved<br/>age: 31 days"]
class N8 ageOld;
N1 --> N2
N1 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N5 --> N8
N3 --> N2
```

PR links: [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) · [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) · [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)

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
N2["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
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
N1["#2298 RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved<br/>age: 31 days"]
class N3 ageOld;
N4["#871 Arithmetic locally symmetric spaces and their cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#848 Complex comparison, part II: coherent analytic sheaves, algebraization and the de Rham–Betti comparison<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#853 Algebraic moduli and representability for arithmetic geometry<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N6 ageOld;
N7["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#1689 Roadmap: integral Hecke algebras and Galois determinants<br/>ai-approved<br/>age: 17 days"]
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
N5["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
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
