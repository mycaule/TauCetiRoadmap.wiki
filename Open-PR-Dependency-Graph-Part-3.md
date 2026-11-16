# Compact PR dependency graphs — #2339, #1059, #1520, #1927, #1997

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2339](#pr-2339) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2339"></a>
## #2339 — RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2339 RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#936 Four-manifold topology, controlled surgery and geometric examples<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved<br/>age: 34 days"]
class N3 ageOld;
N1 --> N2
N2 --> N3
```

PR links: [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) · [#936](https://github.com/TauCetiProject/TauCetiRoadmap/pull/936) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851)

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 4)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>ai-approved · awaiting-dependencies<br/>age: 30 days"]
class N1 ageOld;
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N3 ageOld;
N4["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N4 ageOld;
N5["#879 Roadmap: finite flat group schemes and integral p-adic Hodge theory<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N6 ageOld;
N7["... (+1 more)"]
class N7 more;
N1 --> N2
N2 --> N3
N3 --> N4
N3 --> N5
N2 --> N6
N6 --> N4
N6 --> N3
N2 --> N7
```

PR links: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) · [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873)

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi (depth 5)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 22 days"]
class N1 ageOld;
N2["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N3 ageOld;
N4["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved<br/>age: 34 days"]
class N5 ageOld;
N6["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N4 --> N6
N6 --> N7
```

PR links: [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1927 TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets<br/>ai-approved · awaiting-dependencies<br/>age: 9 days"]
class N1 ageRecent;
N2["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 22 days"]
class N2 ageOld;
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N4 ageOld;
N5["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873)

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 6)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 9 days"]
class N2 ageRecent;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 22 days"]
class N3 ageOld;
N4["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N5 ageOld;
N6["#873 Lefschetz pencils, nearby cycles and vanishing cycles<br/>ai-approved · awaiting-dependencies<br/>age: 34 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N1 --> N2
N1 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#873](https://github.com/TauCetiProject/TauCetiRoadmap/pull/873)
