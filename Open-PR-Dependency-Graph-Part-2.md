# Compact PR dependency graphs — depth 4 to 8



[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521 (depth 4)](#pr-1521) · [#1747 (depth 7)](#pr-1747) · [#1930 (depth 7)](#pr-1930) · [#2037 (depth 7)](#pr-2037) · [#1520 (depth 8)](#pr-1520)



Graphs are ordered by ascending dependency depth: the greatest shortest-path distance from this PR to a reachable dependency in the full graph. Each diagram displays up to four levels and two dependencies per PR; `...` marks omitted dependencies or deeper levels. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.



<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 4)

```mermaid
flowchart LR
N1["#1521 HomotopyTheoryOfCategories: basic localize…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
N2["#1060<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N3["#1227<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N4["#942<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N5["#948<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N6["#1077<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M6["... (more levels)"]
N6-->M6
N4-.->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-.->N4
N7["#1142<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N8["#861<br/>merged"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M8["... (more levels)"]
N8-->M8
N7-.->N8
N3-.->N7
N2-->N3
N1-->N2
N9["#1227<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N10["#942<br/>merged"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N11["#948<br/>merged"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
N12["#1077<br/>merged"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M12["... (more levels)"]
N12-->M12
N11-.->N12
N10-.->N11
N13["#1077<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
N14["#860<br/>merged"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N13-.->N14
N15["#861<br/>merged"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M15["... (more levels)"]
N15-->M15
N13-.->N15
M15_3["... (+1 more)"]
N13-->M15_3
N10-.->N13
M15_2["... (+1 more)"]
N10-->M15_2
N9-.->N10
N16["#1142<br/>merged"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N17["#861<br/>merged"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
N18["#860<br/>merged"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N17-.->N18
N16-.->N17
N9-.->N16
N1-->N9
M18_0["... (+1 more)"]
N1-->M18_0
```

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 7)

```mermaid
flowchart LR
N1["#1747 PCurvature: p-curvature, Cartier descent a…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
N2["#857<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N3["#820<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N4["#813<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
N5["#816<br/>ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["#852<br/>ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+27 more)"]
N4-->M6_3
N3-.->N4
N7["#814<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
N8["#816<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#850<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
M9["... (more levels)"]
N9-->M9
N7-->N9
M9_3["... (+18 more)"]
N7-->M9_3
N3-.->N7
M9_2["... (+3 more)"]
N3-->M9_2
N2-->N3
N10["#868<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N11["#940<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N12["#816<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1410<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
M13["... (more levels)"]
N13-->M13
N11-.->N13
N10-->N11
N2-->N10
M13_1["... (+9 more)"]
N2-->M13_1
N1-->N2
N14["#868<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N15["#940<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N16["#816<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N17["#820<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M17["... (more levels)"]
N17-->M17
N16-->N17
N18["#813<br/>merged"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M18["... (more levels)"]
N18-->M18
N16-.->N18
M18_3["... (+3 more)"]
N16-->M18_3
N15-->N16
N19["#1410<br/>merged"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
N20["#1411<br/>awaiting-reviewer"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
M20["... (more levels)"]
N20-->M20
N19-->N20
N21["#1215<br/>merged"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
N19-.->N21
N15-.->N19
N14-->N15
N1-->N14
M21_0["... (+1 more)"]
N1-->M21_0
```

<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 7)

```mermaid
flowchart LR
N1["#1930 QuadraticFormsOverABase: quadratic forms o…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
N2["#851<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N3["#792<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167<br/>ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N5["#1126<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
N4-.->N5
N6["#1320<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
N4-.->N6
N3-->N4
N7["#1688<br/>ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N8["#785<br/>merged"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
M8["... (more levels)"]
N8-->M8
N7-.->N8
N9["#789<br/>merged"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
M9["... (more levels)"]
N9-->M9
N7-.->N9
N3-->N7
M9_2["... (+2 more)"]
N3-->M9_2
N2-->N3
N10["#858<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N11["#792<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N12["#1167<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1688<br/>ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
M13["... (more levels)"]
N13-->M13
N11-->N13
M13_3["... (+2 more)"]
N11-->M13_3
N10-->N11
N14["#816<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N15["#820<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#813<br/>merged"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M16["... (more levels)"]
N16-->M16
N14-.->N16
M16_3["... (+3 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+7 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+8 more)"]
N2-->M16_1
N1-->N2
N17["#873<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
N18["#792<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N19["#1167<br/>ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N20["#1126<br/>merged"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
N19-.->N20
N21["#1320<br/>merged"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
N19-.->N21
N18-->N19
N22["#1688<br/>ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N23["#785<br/>merged"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
M23["... (more levels)"]
N23-->M23
N22-.->N23
N24["#789<br/>merged"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
M24["... (more levels)"]
N24-->M24
N22-.->N24
N18-->N22
M24_2["... (+2 more)"]
N18-->M24_2
N17-->N18
N25["#848<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N26["#853<br/>ai-approved"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N27["#857<br/>ai-approved"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M27["... (more levels)"]
N27-->M27
N26-->N27
N28["#1199<br/>merged"]
click N28 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M28["... (more levels)"]
N28-->M28
N26-.->N28
N25-->N26
N29["#857<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N30["#820<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M30["... (more levels)"]
N30-->M30
N29-->N30
N31["#868<br/>ai-approved"]
click N31 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M31["... (more levels)"]
N31-->M31
N29-->N31
M31_3["... (+9 more)"]
N29-->M31_3
N25-->N29
M31_2["... (+2 more)"]
N25-->M31_2
N17-->N25
M31_1["... (+8 more)"]
N17-->M31_1
N1-->N17
M31_0["... (+4 more)"]
N1-->M31_0
```

<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 7)

```mermaid
flowchart LR
N1["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgeb…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
N2["#1212<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N3["#1227<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N4["#942<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N5["#948<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N6["#1077<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M6["... (more levels)"]
N6-->M6
N4-.->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-.->N4
N7["#1142<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N8["#861<br/>merged"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M8["... (more levels)"]
N8-->M8
N7-.->N8
N3-.->N7
N2-->N3
N9["#1142<br/>merged"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N10["#861<br/>merged"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
N11["#860<br/>merged"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N10-.->N11
N9-.->N10
N2-.->N9
N1-->N2
N12["#1281<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
N13["#851<br/>ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N14["#792<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N15["#1167<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#1688<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+2 more)"]
N14-->M16_3
N13-->N14
N17["#858<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N18["#792<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M18["... (more levels)"]
N18-->M18
N17-->N18
N19["#816<br/>ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M19["... (more levels)"]
N19-->M19
N17-->N19
M19_3["... (+7 more)"]
N17-->M19_3
N13-->N17
M19_2["... (+8 more)"]
N13-->M19_2
N12-->N13
N20["#857<br/>ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N21["#820<br/>ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N22["#813<br/>merged"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M22["... (more levels)"]
N22-->M22
N21-.->N22
N23["#814<br/>merged"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
M23["... (more levels)"]
N23-->M23
N21-.->N23
M23_3["... (+3 more)"]
N21-->M23_3
N20-->N21
N24["#868<br/>ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N25["#940<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
M25["... (more levels)"]
N25-->M25
N24-->N25
N20-->N24
M25_2["... (+9 more)"]
N20-->M25_2
N12-->N20
M25_1["... (+9 more)"]
N12-->M25_1
N1-->N12
M25_0["... (+2 more)"]
N1-->M25_0
```

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 8)

```mermaid
flowchart LR
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geo…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N2["#922<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N3["#820<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N4["#813<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
N5["#816<br/>ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["#852<br/>ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+27 more)"]
N4-->M6_3
N3-.->N4
N7["#814<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
N8["#816<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#850<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
M9["... (more levels)"]
N9-->M9
N7-->N9
M9_3["... (+18 more)"]
N7-->M9_3
N3-.->N7
M9_2["... (+3 more)"]
N3-->M9_2
N2-->N3
N10["#858<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N11["#792<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N12["#1167<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1688<br/>ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
M13["... (more levels)"]
N13-->M13
N11-->N13
M13_3["... (+2 more)"]
N11-->M13_3
N10-->N11
N14["#816<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N15["#820<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#813<br/>merged"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M16["... (more levels)"]
N16-->M16
N14-.->N16
M16_3["... (+3 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+7 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+1 more)"]
N2-->M16_1
N1-->N2
```
