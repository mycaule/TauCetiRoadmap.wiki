# Compact PR dependency graphs — #1061, #2337, #1782, #1519, #2295

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1061](#pr-1061) · [#2337](#pr-2337) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2295](#pr-2295)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-17 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 3)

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
N3["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#2132 FourierDeligneTransform: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N4 ageFresh;
N5["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N5 ageOld;
N6["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N6 ageOld;
N7["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N7 ageOld;
N8["#1266 Roadmap: hermitian K-theory of Poincaré categories<br/>ai-approved<br/>age: 28 days"]
class N8 ageOld;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N3
N1 --> N5
N5 --> N6
N6 --> N7
N6 --> N8
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#1266](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266)

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 3)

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
N4["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 23 days"]
class N4 ageOld;
N5["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N5
N1 --> N4
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922)

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces (depth 6)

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
N4["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#2132 FourierDeligneTransform: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N6 ageFresh;
N7["... (more levels)"]
class N7 more;
N8["#1158 Spectral manifolds: reconstruction, real structures and products<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N8 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N4 --> N6
N6 --> N7
N1 --> N8
N8 --> N2
```

PR links: [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) · [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) · [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132) · [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158)

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1519 StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology<br/>ai-approved · awaiting-dependencies<br/>age: 23 days"]
class N1 ageOld;
N2["#933 Roadmap: complex Shimura varieties and canonical models<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#931 Roadmap: GL₂ automorphic representations and transfer<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["#924 Roadmap: automorphic L-functions and local factors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["... (+1 more)"]
class N8 more;
N9["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 20 days"]
class N9 ageAging;
N10["#1040 Étale cohomology foundations, part II: refined duality, perverse decomposition and local traces<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N10 ageOld;
N11["... (+4 more)"]
class N11 more;
N12["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N12 ageOld;
N13["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 28 days"]
class N13 ageOld;
N14["#1044 Integral A_inf cohomology and Breuil–Kisin–Fargues structures<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N14 ageOld;
N15["#1266 Roadmap: hermitian K-theory of Poincaré categories<br/>ai-approved<br/>age: 28 days"]
class N15 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N3 --> N5
N5 --> N6
N6 --> N7
N3 --> N8
N1 --> N9
N9 --> N10
N10 --> N4
N10 --> N5
N10 --> N11
N9 --> N12
N12 --> N13
N13 --> N14
N13 --> N15
```

PR links: [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) · [#933](https://github.com/TauCetiProject/TauCetiRoadmap/pull/933) · [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#1694](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694) · [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) · [#1266](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266)

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 9)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>ai-approved · awaiting-dependencies<br/>age: 3 days"]
class N1 ageFresh;
N2["#1002 Roadmap: p-adic differential equations, rigid cohomology and p-adic weights<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N4["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#2132 FourierDeligneTransform: roadmap<br/>ai-approved · awaiting-dependencies<br/>age: 6 days"]
class N5 ageFresh;
N6["... (+3 more)"]
class N6 more;
N1 --> N2
N2 --> N3
N2 --> N4
N4 --> N3
N4 --> N5
N5 --> N3
N2 --> N6
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) · [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132)
