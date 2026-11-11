# Compact PR dependency graphs — #1521, #1747, #1930, #2037, #1520

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#1747](#pr-1747) · [#1930](#pr-1930) · [#2037](#pr-2037) · [#1520](#pr-1520)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 4)

```mermaid
flowchart LR
N1["#1521 HomotopyTheoryOfCategories: basic localize…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
N2["#1901&lt;br/&gt;no status label"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901"
N1-->None
N3["#1060&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N4["#1227&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N3-->None
N1-->None
M4_0["... (+1 more)"]
N1-->M4_0
```

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 7)

```mermaid
flowchart LR
N1["#1747 PCurvature: p-curvature, Cartier descent a…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
N2["#857&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N3["#820&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N2-->None
N4["#868&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N5["#940&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N6["#816&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M6["... (more levels)"]
N6-->M6
N5-->None
N4-->None
N2-->None
M6_1["... (+1 more)"]
N2-->M6_1
N1-->None
N7["#868&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N8["#940&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N9["#816&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N10["#820&lt;br/&gt;ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N9-->None
N8-->None
N7-->None
N1-->None
M10_0["... (+1 more)"]
N1-->M10_0
```

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 7)

```mermaid
flowchart LR
N1["#1930 QuadraticFormsOverABase: quadratic forms o…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
N2["#851&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N3["#792&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N3-->None
N5["#1688&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->None
N2-->None
N6["#858&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N8["#1167&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N7-->None
N9["#1688&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N7-->None
N6-->None
N10["#816&lt;br/&gt;ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N11["#820&lt;br/&gt;ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->None
N6-->None
M11_2["... (+7 more)"]
N6-->M11_2
N2-->None
M11_1["... (+5 more)"]
N2-->M11_1
N1-->None
N12["#873&lt;br/&gt;ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
N13["#792&lt;br/&gt;ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N14["#1167&lt;br/&gt;ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N13-->None
N15["#1688&lt;br/&gt;ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N13-->None
N12-->None
N16["#848&lt;br/&gt;ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N17["#853&lt;br/&gt;ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N18["#857&lt;br/&gt;ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M18["... (more levels)"]
N18-->M18
N17-->None
N16-->None
N19["#857&lt;br/&gt;ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N20["#820&lt;br/&gt;ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N19-->None
N21["#868&lt;br/&gt;ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M21["... (more levels)"]
N21-->M21
N19-->None
M21_3["... (+1 more)"]
N19-->M21_3
N16-->None
M21_2["... (+1 more)"]
N16-->M21_2
N12-->None
M21_1["... (+8 more)"]
N12-->M21_1
N1-->None
M21_0["... (+4 more)"]
N1-->M21_0
```

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 7)

```mermaid
flowchart LR
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgeb…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
N2["#1212&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N3["#1227&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N2-->None
N1-->None
N4["#1281&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
N5["#851&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N6["#792&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N7["#1167&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N6-->None
N8["#1688&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N6-->None
N5-->None
N9["#858&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N10["#792&lt;br/&gt;ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M10["... (more levels)"]
N10-->M10
N9-->None
N11["#816&lt;br/&gt;ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M11["... (more levels)"]
N11-->M11
N9-->None
M11_3["... (+7 more)"]
N9-->M11_3
N5-->None
M11_2["... (+5 more)"]
N5-->M11_2
N4-->None
N12["#857&lt;br/&gt;ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N13["#820&lt;br/&gt;ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N12-->None
N14["#868&lt;br/&gt;ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N15["#940&lt;br/&gt;ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
M15["... (more levels)"]
N15-->M15
N14-->None
N12-->None
M15_2["... (+1 more)"]
N12-->M15_2
N4-->None
M15_1["... (+8 more)"]
N4-->M15_1
N1-->None
M15_0["... (+1 more)"]
N1-->M15_0
```

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 8)

```mermaid
flowchart LR
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geo…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N2["#922&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N3["#820&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N2-->None
N4["#858&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N5["#792&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N6["#1167&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N5-->None
N7["#1688&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N5-->None
N4-->None
N8["#816&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N9["#820&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N8-->None
N4-->None
M9_2["... (+7 more)"]
N4-->M9_2
N2-->None
M9_1["... (+1 more)"]
N2-->M9_1
N1-->None
```
