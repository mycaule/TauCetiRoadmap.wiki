# Compact PR dependency graphs — #1929 to #1782

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1929](#pr-1929) · [#1927](#pr-1927) · [#1926](#pr-1926) · [#1783](#pr-1783) · [#1782](#pr-1782)

Each diagram starts with one of your PRs and follows its dependencies to the right for up to four levels. To keep it readable, each PR node shows up to two next dependencies, with open/reviewer-needed PRs first. `... (+N more)` means other direct dependencies are omitted; `... (more levels)` means dependencies continue beyond level four. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.

<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity

```mermaid
flowchart LR
N1["#1929 FiniteEquivalenceRelations: quotients by f…<br/>awaiting-reviewer"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
```

<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi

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

<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories

```mermaid
flowchart LR
N1["#1926 LocallyPresentableCategories: locally pres…<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
```

<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap

```mermaid
flowchart LR
N1["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
```

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap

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
