# Compact PR dependency graphs — #1747 to #1520

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1747](#pr-1747) · [#1523](#pr-1523) · [#1522](#pr-1522) · [#1521](#pr-1521) · [#1520](#pr-1520)

Each diagram starts with one of your PRs and follows its dependencies to the right for up to four levels. To keep it readable, each PR node shows up to two next dependencies, with open/reviewer-needed PRs first. `... (+N more)` means other direct dependencies are omitted; `... (more levels)` means dependencies continue beyond level four. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.

<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions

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

<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids

```mermaid
flowchart LR
N1["#1523 Pseudoline arrangements and oriented matroids<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
```

<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base

```mermaid
flowchart LR
N1["#1522 GroupSchemesOverABase: multiplicative type…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
N2["#849<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N3["#848<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N4["#853<br/>ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N5["#857<br/>ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["#1199<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M6["... (more levels)"]
N6-->M6
N4-.->N6
N3-->N4
N7["#857<br/>ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N8["#820<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#868<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M9["... (more levels)"]
N9-->M9
N7-->N9
M9_3["... (+9 more)"]
N7-->M9_3
N3-->N7
M9_2["... (+2 more)"]
N3-->M9_2
N2-->N3
N10["#853<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N11["#857<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N12["#820<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#868<br/>ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M13["... (more levels)"]
N13-->M13
N11-->N13
M13_3["... (+9 more)"]
N11-->M13_3
N10-->N11
N14["#1199<br/>merged"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
N15["#899<br/>merged"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/899"
M15["... (more levels)"]
N15-->M15
N14-.->N15
N10-.->N14
N2-->N10
M15_1["... (+2 more)"]
N2-->M15_1
N1-->N2
N16["#850<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N17["#792<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N18["#1167<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N19["#1126<br/>merged"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
N18-.->N19
N20["#1320<br/>merged"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
N18-.->N20
N17-->N18
N21["#1688<br/>ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N22["#785<br/>merged"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
M22["... (more levels)"]
N22-->M22
N21-.->N22
N23["#789<br/>merged"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
M23["... (more levels)"]
N23-->M23
N21-.->N23
N17-->N21
M23_2["... (+2 more)"]
N17-->M23_2
N16-->N17
N24["#848<br/>ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N25["#853<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N26["#857<br/>ai-approved"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M26["... (more levels)"]
N26-->M26
N25-->N26
N27["#1199<br/>merged"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M27["... (more levels)"]
N27-->M27
N25-.->N27
N24-->N25
N28["#857<br/>ai-approved"]
click N28 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N29["#820<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M29["... (more levels)"]
N29-->M29
N28-->N29
N30["#868<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M30["... (more levels)"]
N30-->M30
N28-->N30
M30_3["... (+9 more)"]
N28-->M30_3
N24-->N28
M30_2["... (+2 more)"]
N24-->M30_2
N16-->N24
M30_1["... (+6 more)"]
N16-->M30_1
N1-->N16
M30_0["... (+5 more)"]
N1-->M30_0
```

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups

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

<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi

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
