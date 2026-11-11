# Compact PR dependency graphs — #1519, #1927, #1997, #2036, #2038

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1519](#pr-1519) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#2036](#pr-2036) · [#2038](#pr-2038)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 9)

```mermaid
flowchart LR
N1["#1519 StratifiedSpacesAndTameTopology: stratifie…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
N2["#933&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
N3["#792&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N3-->N4
N5["#1688&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#848&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N7["#853&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["#857&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N10["#820&lt;br/&gt;ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N9-->N10
N11["#868&lt;br/&gt;ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M11["... (more levels)"]
N11-->M11
N9-->N11
M11_3["... (+1 more)"]
N9-->M11_3
N6-->N9
M11_2["... (+1 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+8 more)"]
N2-->M11_1
N1-->N2
N12["#1694&lt;br/&gt;ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
N13["#848&lt;br/&gt;ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853&lt;br/&gt;ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N15["#857&lt;br/&gt;ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["#857&lt;br/&gt;ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N17["#820&lt;br/&gt;ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N16-->N17
N18["#868&lt;br/&gt;ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["#850&lt;br/&gt;ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N20["#792&lt;br/&gt;ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N21["#1167&lt;br/&gt;ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N20-->N21
N22["#1688&lt;br/&gt;ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N20-->N22
N19-->N20
N23["#848&lt;br/&gt;ai-approved"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N24["#853&lt;br/&gt;ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M24["... (more levels)"]
N24-->M24
N23-->N24
N25["#857&lt;br/&gt;ai-approved"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M25["... (more levels)"]
N25-->M25
N23-->N25
M25_3["... (+1 more)"]
N23-->M25_3
N19-->N23
M25_2["... (+5 more)"]
N19-->M25_2
N12-->N19
M25_1["... (+3 more)"]
N12-->M25_1
N1-->N12
```

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 9)

```mermaid
flowchart LR
N1["#1927 TotallyDistributiveTopoi: topoi with the i…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
N2["#1520&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N3["#922&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N4["#820&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N3-->N4
N5["#858&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N6["#792&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["#816&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M7["... (more levels)"]
N7-->M7
N5-->N7
M7_3["... (+7 more)"]
N5-->M7_3
N3-->N5
M7_2["... (+1 more)"]
N3-->M7_2
N2-->N3
N1-->N2
```

<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 9)

```mermaid
flowchart LR
N1["#1997 ClassifyingTopoi: classifying topoi of geo…&lt;br/&gt;awaiting-reviewer"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
N2["#1926&lt;br/&gt;no status label"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
N1-->N2
N3["#1520&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N4["#922&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N5["#820&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N4-->N5
N6["#858&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["#816&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M8["... (more levels)"]
N8-->M8
N6-->N8
M8_3["... (+7 more)"]
N6-->M8_3
N4-->N6
M8_2["... (+1 more)"]
N4-->M8_2
N3-->N4
N1-->N3
```

<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 9)

```mermaid
flowchart LR
N1["#2036 HomologicalStabilityOfGeneralLinearGroups:…&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
N2["#1212&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N3["#1227&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N2-->N3
N1-->N2
N4["#1227&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N1-->N4
M4_0["... (+1 more)"]
N1-->M4_0
```

<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 9)

```mermaid
flowchart LR
N1["#2038 ThetaInvariantsOfEuclideanLattices&lt;br/&gt;ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
N2["#851&lt;br/&gt;ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N3["#792&lt;br/&gt;ai-approved"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167&lt;br/&gt;ai-approved"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N3-->N4
N5["#1688&lt;br/&gt;ai-approved"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#858&lt;br/&gt;ai-approved"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792&lt;br/&gt;ai-approved"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N8["#1167&lt;br/&gt;ai-approved"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N7-->N8
N9["#1688&lt;br/&gt;ai-approved"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N7-->N9
N6-->N7
N10["#816&lt;br/&gt;ai-approved"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N11["#820&lt;br/&gt;ai-approved"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["#1000&lt;br/&gt;ai-approved"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
N13["#848&lt;br/&gt;ai-approved"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853&lt;br/&gt;ai-approved"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N15["#857&lt;br/&gt;ai-approved"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["#857&lt;br/&gt;ai-approved"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N17["#820&lt;br/&gt;ai-approved"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N16-->N17
N18["#868&lt;br/&gt;ai-approved"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["#849&lt;br/&gt;ai-approved"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N20["#848&lt;br/&gt;ai-approved"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N21["#853&lt;br/&gt;ai-approved"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M21["... (more levels)"]
N21-->M21
N20-->N21
N22["#857&lt;br/&gt;ai-approved"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N19-->N20
N23["#853&lt;br/&gt;ai-approved"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N24["#857&lt;br/&gt;ai-approved"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M24["... (more levels)"]
N24-->M24
N23-->N24
N19-->N23
M24_2["... (+1 more)"]
N19-->M24_2
N12-->N19
M24_1["... (+6 more)"]
N12-->M24_1
N1-->N12
M24_0["... (+1 more)"]
N1-->M24_0
```
