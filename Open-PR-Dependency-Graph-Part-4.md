# Compact PR dependency graphs — #1061, #2337, #1782, #1519, #2295

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1061](#pr-1061) · [#2337](#pr-2337) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2295](#pr-2295)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N1 ageOld;
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N6 ageOld;
N7["... (+2 more)"]
class N7 more;
N8["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N8 ageOld;
N9["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N9 ageOld;
N10["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N10 ageOld;
N11["#1034 Commutative algebra for deformation theory and patching<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N11 ageOld;
N12["#872 Commutative algebra for deformation theory and patching, part II: Kawasaki's Cohen–Macaulay blowing-ups<br/>ai-approved<br/>age: 34 days"]
class N12 ageOld;
N13["... (+2 more)"]
class N13 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N3
N4 --> N5
N5 --> N3
N5 --> N6
N2 --> N7
N1 --> N8
N8 --> N9
N9 --> N10
N9 --> N11
N11 --> N12
N9 --> N13
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#1034](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034) · [#872](https://github.com/TauCetiProject/TauCetiRoadmap/pull/872)

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>ai-approved · awaiting-dependencies<br/>age: 2 days"]
class N1 ageFresh;
N2["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N2 ageRecent;
N3["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 9 days"]
class N3 ageRecent;
N4["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 22 days"]
class N4 ageOld;
N5["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N1 --> N4
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875)

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1782 LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces<br/>ai-approved · awaiting-dependencies<br/>age: 16 days"]
class N1 ageAging;
N2["#925 Roadmap: automorphic spectral theory and trace distributions<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#924 Roadmap: automorphic L-functions and local factors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["... (+2 more)"]
class N8 more;
N9["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N9 ageOld;
N10["#936 Four-manifold topology, controlled surgery and geometric examples<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N10 ageOld;
N11["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N11 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N3 --> N5
N5 --> N4
N5 --> N6
N6 --> N7
N5 --> N8
N1 --> N9
N9 --> N2
N9 --> N10
N10 --> N11
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) · [#936](https://github.com/TauCetiProject/TauCetiRoadmap/pull/936) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 22 days"]
class N1 ageOld;
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["... (+2 more)"]
class N6 more;
N7["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 19 days"]
class N7 ageAging;
N8["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N8 ageOld;
N9["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N9 ageOld;
N10["... (+6 more)"]
class N10 more;
N11["... (+1 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N3
N4 --> N5
N2 --> N6
N1 --> N7
N7 --> N3
N7 --> N8
N8 --> N3
N8 --> N9
N9 --> N3
N9 --> N4
N8 --> N10
N7 --> N11
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873)

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 31 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N6 ageOld;
N7["... (+7 more)"]
class N7 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N3
N4 --> N5
N5 --> N3
N5 --> N6
N2 --> N7
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879)
