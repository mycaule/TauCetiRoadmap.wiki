# Compact PR dependency graphs — depth 9 to 9



[Back to the review-first table](Open-PR-Dependency-Graph) · [#1519 (depth 9)](#pr-1519) · [#1927 (depth 9)](#pr-1927) · [#1997 (depth 9)](#pr-1997) · [#2036 (depth 9)](#pr-2036) · [#2038 (depth 9)](#pr-2038)



Graphs are ordered by ascending dependency depth: the greatest shortest-path distance from this PR to a reachable dependency in the full graph. Each diagram displays up to four levels and two dependencies per PR; `...` marks omitted dependencies or deeper levels. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.



<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 9)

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

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 9)

```mermaid
flowchart LR
N1["#1927 TotallyDistributiveTopoi: topoi with the i…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
N2["#1520<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N3["#922<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N4["#820<br/>ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N5["#813<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N6["#814<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
M6["... (more levels)"]
N6-->M6
N4-.->N6
M6_3["... (+3 more)"]
N4-->M6_3
N3-->N4
N7["#858<br/>ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N8["#792<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#816<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M9["... (more levels)"]
N9-->M9
N7-->N9
M9_3["... (+7 more)"]
N7-->M9_3
N3-->N7
M9_2["... (+1 more)"]
N3-->M9_2
N2-->N3
N1-->N2
```

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 9)

```mermaid
flowchart LR
N1["#1997 ClassifyingTopoi: classifying topoi of geo…<br/>awaiting-reviewer"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
N2["#1520<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N3["#922<br/>ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N4["#820<br/>ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N5["#813<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N6["#814<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
M6["... (more levels)"]
N6-->M6
N4-.->N6
M6_3["... (+3 more)"]
N4-->M6_3
N3-->N4
N7["#858<br/>ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N8["#792<br/>ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M8["... (more levels)"]
N8-->M8
N7-->N8
N9["#816<br/>ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M9["... (more levels)"]
N9-->M9
N7-->N9
M9_3["... (+7 more)"]
N7-->M9_3
N3-->N7
M9_2["... (+1 more)"]
N3-->M9_2
N2-->N3
N1-->N2
N10["#1926<br/>no status label"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
N1-->N10
```

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 9)

```mermaid
flowchart LR
N1["#2036 HomologicalStabilityOfGeneralLinearGroups:…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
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
N12["#1227<br/>ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N13["#942<br/>merged"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N14["#948<br/>merged"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
N15["#1077<br/>merged"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M15["... (more levels)"]
N15-->M15
N14-.->N15
N13-.->N14
N16["#1077<br/>merged"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
N17["#860<br/>merged"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N16-.->N17
N18["#861<br/>merged"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M18["... (more levels)"]
N18-->M18
N16-.->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-.->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-.->N13
N19["#1142<br/>merged"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N20["#861<br/>merged"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
N21["#860<br/>merged"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N20-.->N21
N19-.->N20
N12-.->N19
N1-->N12
M21_0["... (+2 more)"]
N1-->M21_0
```

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 9)

```mermaid
flowchart LR
N1["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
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
N17["#1000<br/>ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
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
N25["#849<br/>ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N26["#848<br/>ai-approved"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N27["#853<br/>ai-approved"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M27["... (more levels)"]
N27-->M27
N26-->N27
N28["#857<br/>ai-approved"]
click N28 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M28["... (more levels)"]
N28-->M28
N26-->N28
M28_3["... (+2 more)"]
N26-->M28_3
N25-->N26
N29["#853<br/>ai-approved"]
click N29 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N30["#857<br/>ai-approved"]
click N30 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M30["... (more levels)"]
N30-->M30
N29-->N30
N31["#1199<br/>merged"]
click N31 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
M31["... (more levels)"]
N31-->M31
N29-.->N31
N25-->N29
M31_2["... (+2 more)"]
N25-->M31_2
N17-->N25
M31_1["... (+6 more)"]
N17-->M31_1
N1-->N17
M31_0["... (+1 more)"]
N1-->M31_0
```
