# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR node shows its age in whole days since creation, as of 2026-11-11 UTC. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
N1["#1059 EllipticPeriods: elliptic functions, perio…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
N2["#913&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
N3["#792&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N3-->N4
N5["#1688&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#848&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N7["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N10["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N9-->N10
N11["#868&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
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
M11_1["... (+10 more)"]
N2-->M11_1
N1-->N2
```
<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 15)

```mermaid
flowchart LR
N1["#1520 GrothendieckTopoi: Grothendieck topoi, geo…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N2["#922&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N3["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N2-->N3
N4["#858&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N5["#792&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N6["#1167&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N5-->N6
N7["#1688&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N5-->N7
N4-->N5
N8["#816&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N9["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N8-->N9
N4-->N8
M9_2["... (+7 more)"]
N4-->M9_2
N2-->N4
M9_1["... (+1 more)"]
N2-->M9_1
N1-->N2
```
<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 16)

```mermaid
flowchart LR
N1["#1927 TotallyDistributiveTopoi: topoi with the i…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
N2["#1520&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N3["#922&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N4["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N3-->N4
N5["#858&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N6["#792&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["#816&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 16)

```mermaid
flowchart LR
N1["#1997 ClassifyingTopoi: classifying topoi of geo…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 3 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
N2["#1926&lt;br/&gt;no status label&lt;br/&gt;age: 4 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
N1-->N2
N3["#1520&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N4["#922&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N5["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N4-->N5
N6["#858&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["#816&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 17)

```mermaid
flowchart LR
N1["#1061 LefschetzStructures: Lefschetz structures …&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
N2["#929&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
N3["#849&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N4["#848&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N5["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-->N4
N7["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N3-->N7
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["#850&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N10["#792&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N11["#1167&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N10-->N11
N12["#1688&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N10-->N12
N9-->N10
N13["#848&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M14["... (more levels)"]
N14-->M14
N13-->N14
N15["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M15["... (more levels)"]
N15-->M15
N13-->N15
M15_3["... (+1 more)"]
N13-->M15_3
N9-->N13
M15_2["... (+5 more)"]
N9-->M15_2
N2-->N9
M15_1["... (+4 more)"]
N2-->M15_1
N1-->N2
N16["#1313&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 22 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
N17["#848&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N18["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N19["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M19["... (more levels)"]
N19-->M19
N18-->N19
N17-->N18
N20["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N21["#820&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N20-->N21
N22["#868&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N17-->N20
M22_2["... (+1 more)"]
N17-->M22_2
N16-->N17
N23["#1229&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
N24["#853&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N25["#857&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M25["... (more levels)"]
N25-->M25
N24-->N25
N23-->N24
N26["#1212&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N27["#1227&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N26-->N27
N23-->N26
M27_2["... (+1 more)"]
N23-->M27_2
N16-->N23
M27_1["... (+1 more)"]
N16-->M27_1
N1-->N16
```
