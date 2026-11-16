# Compact PR dependency graphs — #1747, #2036, #1522, #2339, #1059

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1747](#pr-1747) · [#2036](#pr-2036) · [#1522](#pr-1522) · [#2339](#pr-2339) · [#1059](#pr-1059)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-16 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 1)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1747 PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions<br/>no status label · awaiting-dependencies<br/>age: 17 days"]
class N1 ageAging;
N2["#1056 Formal connections, opers and Drinfeld–Sokolov geometry<br/>ai-approved<br/>age: 29 days"]
class N2 ageOld;
N1 --> N2
```

PR links: [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) · [#1056](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056)

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability of general linear groups (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2036 HomologicalStabilityOfGeneralLinearGroups: homological stability of general linear groups<br/>ai-approved · awaiting-dependencies<br/>age: 7 days"]
class N1 ageFresh;
N2["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N2 ageOld;
N3["#1229 K-theory of schemes, localisation and operations<br/>ai-approved · awaiting-dependencies<br/>age: 27 days"]
class N3 ageOld;
N1 --> N2
N1 --> N3
N3 --> N2
```

PR links: [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) · [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229)

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: group schemes over a base (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1522 GroupSchemesOverABase: group schemes over a base<br/>no status label · awaiting-dependencies<br/>age: 21 days"]
class N1 ageAging;
N2["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N2 ageOld;
N3["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#1312 Roadmap: p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N4 ageOld;
N5["#1307 Roadmap: noncommutative and equivariant Iwasawa theory<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#1310 Roadmap: (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 26 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N9 ageOld;
N10["... (+1 more)"]
class N10 more;
N11["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N11 ageOld;
N12["... (+2 more)"]
class N12 more;
N13["... (+1 more)"]
class N13 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N2 --> N9
N9 --> N3
N9 --> N5
N9 --> N10
N1 --> N11
N11 --> N2
N11 --> N3
N11 --> N12
N1 --> N13
```

PR links: [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852)

<a id="pr-2339"></a>
## #2339 — RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2339 RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem<br/>ai-approved · awaiting-dependencies<br/>age: 1 days"]
class N1 ageFresh;
N2["#936 Four-manifold topology, controlled surgery and geometric examples<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#851 Geometry of numbers, quadratic forms and homogeneous arithmetic<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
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
N10["#1212 GeneralAlgebraicKTheory: general algebraic K-theory<br/>ai-approved<br/>age: 27 days"]
class N10 ageOld;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N4 --> N9
N3 --> N10
N2 --> N10
```

PR links: [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) · [#936](https://github.com/TauCetiProject/TauCetiRoadmap/pull/936) · [#851](https://github.com/TauCetiProject/TauCetiRoadmap/pull/851) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) · [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 10)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#1059 EllipticPeriods: elliptic functions, periods and complex multiplication<br/>ai-approved · awaiting-dependencies<br/>age: 29 days"]
class N1 ageOld;
N2["#913 Roadmap: modular curves, part II — uniformization, integral boundary and Hecke cohomology<br/>ai-approved · awaiting-dependencies<br/>age: 32 days"]
class N2 ageOld;
N3["#852 Néron models and semistable abelian varieties<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N3 ageOld;
N4["#850 Inverse Galois theory and arithmetic fundamental groups<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N4 ageOld;
N5["#856 Arithmetic Galois representations and conductors<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N5 ageOld;
N6["... (more levels)"]
class N6 more;
N7["#858 Continuous cohomology of profinite groups, part II: compact coefficients and arithmetic duality<br/>ai-approved · awaiting-dependencies<br/>age: 33 days"]
class N7 ageOld;
N8["... (more levels)"]
class N8 more;
N9["... (+2 more)"]
class N9 more;
N10["... (+3 more)"]
class N10 more;
N1 --> N2
N2 --> N3
N3 --> N4
N4 --> N5
N5 --> N6
N4 --> N7
N7 --> N8
N3 --> N5
N3 --> N9
N2 --> N5
N2 --> N10
```

PR links: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) · [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) · [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) · [#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850) · [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) · [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858)
