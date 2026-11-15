# Compact PR dependency graphs — #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-15 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 30)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N1 ageFresh;
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 26 days"]
class N2 ageOld;
N3["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N3 ageOld;
N4["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N5 ageOld;
N6["#816 Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent<br/>ai-approved<br/>age: 34 days"]
class N6 ageOld;
N7["#849 Abelian schemes and arithmetic moduli (the Jacobian challenge, part II)<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+6 more)"]
class N9 more;
N10["... (+2 more)"]
class N10 more;
N11["#857 Crystalline cohomology, de Rham–Witt complexes and logarithmic structures<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N11 ageOld;
N12["#868 Derived de Rham cohomology and the cotangent complex<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N12 ageOld;
N13["#940 PadicPeriodRings: p-adic period rings foundation roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N13 ageOld;
N14["... (more levels)"]
class N14 more;
N15["... (+8 more)"]
class N15 more;
N16["... (+1 more)"]
class N16 more;
N1 --> N2
N1 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N5 --> N7
N7 --> N8
N5 --> N9
N4 --> N2
N4 --> N10
N3 --> N11
N11 --> N12
N12 --> N13
N13 --> N14
N11 --> N13
N3 --> N15
N1 --> N16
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
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1930 QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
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
N12["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 26 days"]
class N12 ageOld;
N13["... (+2 more)"]
class N13 more;
N14["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N14 ageOld;
N15["... (+6 more)"]
class N15 more;
N16["... (+4 more)"]
class N16 more;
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
N2 --> N13
N1 --> N14
N14 --> N6
N14 --> N5
N14 --> N15
N1 --> N16
```

PR links: [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) · [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) · [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) · [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873)
