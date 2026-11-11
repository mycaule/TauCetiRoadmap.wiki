# Compact PR dependency graphs — depth 8 to 9



[Back to the review-first table](Open-PR-Dependency-Graph) · [#1522 (depth 8)](#pr-1522) · [#1782 (depth 8)](#pr-1782) · [#1058 (depth 9)](#pr-1058) · [#1059 (depth 9)](#pr-1059) · [#1061 (depth 9)](#pr-1061)



Graphs are ordered by ascending dependency depth: the greatest shortest-path distance from this PR to a reachable dependency in the full graph. Each diagram displays up to four levels and two dependencies per PR; `...` marks omitted dependencies or deeper levels. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.



<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 8)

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

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 8)

```mermaid
flowchart LR
N1["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
N2["#925<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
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
N10["#856<br/>ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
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
M16_2["... (+23 more)"]
N10-->M16_2
N2-->N10
M16_1["... (+8 more)"]
N2-->M16_1
N1-->N2
N17["#1158<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158"
N18["#854<br/>ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
N19["#857<br/>ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N20["#820<br/>ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
M20["... (more levels)"]
N20-->M20
N19-->N20
N21["#868<br/>ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M21["... (more levels)"]
N21-->M21
N19-->N21
M21_3["... (+9 more)"]
N19-->M21_3
N18-->N19
N22["#1310<br/>ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
N23["#816<br/>ai-approved"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M23["... (more levels)"]
N23-->M23
N22-->N23
N24["#857<br/>ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M24["... (more levels)"]
N24-->M24
N22-->N24
M24_3["... (+4 more)"]
N22-->M24_3
N18-->N22
M24_2["... (+1 more)"]
N18-->M24_2
N17-->N18
N25["#925<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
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
N29["#856<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
N30["#792<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M30["... (more levels)"]
N30-->M30
N29-->N30
N31["#816<br/>ai-approved"]
click N31 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M31["... (more levels)"]
N31-->M31
N29-->N31
M31_3["... (+23 more)"]
N29-->M31_3
N25-->N29
M31_2["... (+8 more)"]
N25-->M31_2
N17-->N25
M31_1["... (+5 more)"]
N17-->M31_1
N1-->N17
```

<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group (depth 9)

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

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 9)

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

<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 9)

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
