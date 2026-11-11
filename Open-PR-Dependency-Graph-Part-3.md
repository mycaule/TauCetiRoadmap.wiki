# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR node shows its age in whole days since creation, as of 2026-11-11 UTC. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059'>#1059</a> EllipticPeriods: elliptic functions, perio…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/913'>#913</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3-->N4
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N3-->N5
N2-->N3
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N9-->N10
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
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
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'>#1520</a> GrothendieckTopoi: Grothendieck topoi, geo…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'>#922</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N2-->N3
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N5-->N6
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N5-->N7
N4-->N5
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927'>#1927</a> TotallyDistributiveTopoi: topoi with the i…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'>#1520</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'>#922</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N3-->N4
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997'>#1997</a> ClassifyingTopoi: classifying topoi of geo…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 3 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926'>#1926</a>&lt;br/&gt;no status label&lt;br/&gt;age: 4 days"]
N1-->N2
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'>#1520</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'>#922</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N4-->N5
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061'>#1061</a> LefschetzStructures: Lefschetz structures …&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/929'>#929</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/849'>#849</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-->N4
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N3-->N7
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'>#850</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N10-->N11
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N10-->N12
N9-->N10
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M14["... (more levels)"]
N14-->M14
N13-->N14
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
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
N16["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313'>#1313</a>&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 22 days"]
N17["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N18["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N19["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M19["... (more levels)"]
N19-->M19
N18-->N19
N17-->N18
N20["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N21["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N20-->N21
N22["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N17-->N20
M22_2["... (+1 more)"]
N17-->M22_2
N16-->N17
N23["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229'>#1229</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N24["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N25["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M25["... (more levels)"]
N25-->M25
N24-->N25
N23-->N24
N26["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212'>#1212</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N27["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'>#1227</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N26-->N27
N23-->N26
M27_2["... (+1 more)"]
N23-->M27_2
N16-->N23
M27_1["... (+1 more)"]
N16-->M27_1
N1-->N16
```
