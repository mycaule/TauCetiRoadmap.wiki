# Compact PR dependency graphs — #1520, #1927, #1997, #1061, #2337

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061) · [#2337](#pr-2337)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N1 ageAging;
N2["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N8 ageOld;
N9["... (+1 more)"]
class N9 more;
N10["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N10 ageOld;
N11["... (+1 more)"]
class N11 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N8
N3 --> N9
N2 --> N10
N10 --> N4
N10 --> N3
N10 --> N11
```

PR links: [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875)

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1927 TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets<br/>ai-approved · awaiting-dependencies<br/>age: 8 days"]
class N1 ageRecent;
N2["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N2 ageAging;
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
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
N10 --> N5
N10 --> N4
N10 --> N11
```

PR links: [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875)

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>no status label · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 8 days"]
class N2 ageRecent;
N3["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N3 ageAging;
N4["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N4 ageOld;
N5["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N6 ageOld;
N7["... (more levels)"]
class N7 more;
N8["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N11 ageOld;
N12["... (+1 more)"]
class N12 more;
N1 --> N2
N1 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N6 --> N7
N5 --> N8
N8 --> N9
N5 --> N10
N4 --> N11
N11 --> N6
N11 --> N5
N11 --> N12
```

PR links: [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875)

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 13)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1061 LefschetzStructures: Lefschetz structures and algebraic operators on cohomology<br/>no status label · awaiting-dependencies<br/>age: 29 days"]
class N1 ageOld;
N2["#929 Roadmap: Deligne weights, purity and the Weil bounds<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N8 ageOld;
N9["... (more levels)"]
class N9 more;
N10["... (+1 more)"]
class N10 more;
N11["... (+3 more)"]
class N11 more;
N12["#1313 Roadmap: motives and algebraic cycles<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N12 ageOld;
N13["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N13 ageOld;
N14["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N14 ageOld;
N15["#1281 Roadmap: K-theory of finite and local fields<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N15 ageOld;
N16["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N16 ageOld;
N17["... (+7 more)"]
class N17 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N3 --> N7
N7 --> N4
N7 --> N8
N8 --> N9
N7 --> N10
N2 --> N4
N2 --> N11
N1 --> N12
N12 --> N13
N13 --> N14
N12 --> N15
N15 --> N16
N16 --> N7
N16 --> N14
N15 --> N7
N15 --> N17
```

PR links: [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) · [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1281](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851)

<a id="pr-2337"></a>
## #2337 — ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories (depth 13)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2337 ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#1520 GrothendieckTopoi: Grothendieck topoi<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N2 ageAging;
N3["#922 Roadmap: étale cohomology of diamonds and its four operations<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N3 ageOld;
N4["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+1 more)"]
class N9 more;
N10["#875 Classical analytic étale cohomology: the classical inputs to the étale cohomology of diamonds<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N10 ageOld;
N11["... (+1 more)"]
class N11 more;
N12["#1997 ClassifyingTopoi: classifying topoi of geometric theories<br/>no status label · awaiting-dependencies<br/>age: 7 days"]
class N12 ageFresh;
N13["#1926 LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories<br/>ai-approved<br/>age: 8 days"]
class N13 ageRecent;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N10
N10 --> N5
N10 --> N4
N10 --> N11
N1 --> N12
N12 --> N13
N12 --> N2
```

PR links: [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) · [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) · [#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#875](https://github.com/TauCetiProject/TauCetiRoadmap/pull/875) · [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) · [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)
