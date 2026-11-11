# Compact PR dependency graphs — #1519 to #1058

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1519](#pr-1519) · [#1061](#pr-1061) · [#1060](#pr-1060) · [#1059](#pr-1059) · [#1058](#pr-1058)

Each diagram starts with one of your PRs and follows its dependencies to the right for up to four levels. To keep it readable, each PR node shows up to two next dependencies, with open/reviewer-needed PRs first. `... (+N more)` means other direct dependencies are omitted; `... (more levels)` means dependencies continue beyond level four. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology

```mermaid
flowchart LR
N1["#1519 StratifiedSpacesAndTameTopology: stratifie…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
N2["#933<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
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
N10["#848<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N11["#853<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N12["#857<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1199<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M13["... (more levels)"]
N13-->M13
N11-.->N13
N10-->N11
N14["#857<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N15["#820<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#868<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+9 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+2 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+8 more)"]
N2-->M16_1
N1-->N2
N17["#1694<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
N18["#848<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N19["#853<br/>ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N20["#857<br/>ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M20["... (more levels)"]
N20-->M20
N19-->N20
N21["#1199<br/>merged"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M21["... (more levels)"]
N21-->M21
N19-.->N21
N18-->N19
N22["#857<br/>ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N23["#820<br/>ai-approved"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M23["... (more levels)"]
N23-->M23
N22-->N23
N24["#868<br/>ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M24["... (more levels)"]
N24-->M24
N22-->N24
M24_3["... (+9 more)"]
N22-->M24_3
N18-->N22
M24_2["... (+2 more)"]
N18-->M24_2
N17-->N18
N25["#850<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N26["#792<br/>ai-approved"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N27["#1167<br/>ai-approved"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
M27["... (more levels)"]
N27-->M27
N26-->N27
N28["#1688<br/>ai-approved"]
click N28 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
M28["... (more levels)"]
N28-->M28
N26-->N28
M28_3["... (+2 more)"]
N26-->M28_3
N25-->N26
N29["#848<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N30["#853<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M30["... (more levels)"]
N30-->M30
N29-->N30
N31["#857<br/>ai-approved"]
click N31 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M31["... (more levels)"]
N31-->M31
N29-->N31
M31_3["... (+2 more)"]
N29-->M31_3
N25-->N29
M31_2["... (+6 more)"]
N25-->M31_2
N17-->N25
M31_1["... (+4 more)"]
N17-->M31_1
N1-->N17
```

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology

```mermaid
flowchart LR
N1["#1061 LefschetzStructures: Lefschetz structures …<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
N2["#929<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
N3["#849<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N4["#848<br/>ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N5["#853<br/>ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["#857<br/>ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+2 more)"]
N4-->M6_3
N3-->N4
N7["#853<br/>ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#1199<br/>merged"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M9["... (more levels)"]
N9-->M9
N7-.->N9
N3-->N7
M9_2["... (+2 more)"]
N3-->M9_2
N2-->N3
N10["#850<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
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
N14["#848<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N15["#853<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#857<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+2 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+6 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+4 more)"]
N2-->M16_1
N1-->N2
N17["#1313<br/>ai-approved · awaiting-author"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
N18["#848<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N19["#853<br/>ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N20["#857<br/>ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M20["... (more levels)"]
N20-->M20
N19-->N20
N21["#1199<br/>merged"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M21["... (more levels)"]
N21-->M21
N19-.->N21
N18-->N19
N22["#857<br/>ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N23["#820<br/>ai-approved"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M23["... (more levels)"]
N23-->M23
N22-->N23
N24["#868<br/>ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M24["... (more levels)"]
N24-->M24
N22-->N24
M24_3["... (+9 more)"]
N22-->M24_3
N18-->N22
M24_2["... (+2 more)"]
N18-->M24_2
N17-->N18
N25["#1229<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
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
N29["#1212<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N30["#1227<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
M30["... (more levels)"]
N30-->M30
N29-->N30
N31["#1142<br/>merged"]
click N31 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
M31["... (more levels)"]
N31-->M31
N29-.->N31
N25-->N29
M31_2["... (+2 more)"]
N25-->M31_2
N17-->N25
M31_1["... (+2 more)"]
N17-->M31_1
N1-->N17
```

<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models

```mermaid
flowchart LR
N1["#1060 GrothendieckInfinityGroupoids: Grothendiec…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N2["#1227<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N3["#942<br/>merged"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N4["#948<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
N5["#1077<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N3-.->N4
N6["#1077<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
N7["#860<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N6-.->N7
N8["#861<br/>merged"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M8["... (more levels)"]
N8-->M8
N6-.->N8
M8_3["... (+1 more)"]
N6-->M8_3
N3-.->N6
M8_2["... (+1 more)"]
N3-->M8_2
N2-.->N3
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
```

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication

```mermaid
flowchart LR
N1["#1059 EllipticPeriods: elliptic functions, perio…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
N2["#913<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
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
N10["#848<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N11["#853<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N12["#857<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1199<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M13["... (more levels)"]
N13-->M13
N11-.->N13
N10-->N11
N14["#857<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N15["#820<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#868<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+9 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+2 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+10 more)"]
N2-->M16_1
N1-->N2
N17["#1706<br/>merged"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1706"
N1-.->N17
```

<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group

```mermaid
flowchart LR
N1["#1058 GrothendieckTeichmuller: the profinite Gro…<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
N2["#850<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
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
N10["#848<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N11["#853<br/>ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N12["#857<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M12["... (more levels)"]
N12-->M12
N11-->N12
N13["#1199<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M13["... (more levels)"]
N13-->M13
N11-.->N13
N10-->N11
N14["#857<br/>ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N15["#820<br/>ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M15["... (more levels)"]
N15-->M15
N14-->N15
N16["#868<br/>ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+9 more)"]
N14-->M16_3
N10-->N14
M16_2["... (+2 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+6 more)"]
N2-->M16_1
N1-->N2
```
