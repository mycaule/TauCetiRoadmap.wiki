# Compact PR dependency graphs — #1782, #1519, #2038, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR node shows its age in whole days since creation, as of 2026-11-11 UTC. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 18)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782'>#1782</a> LocallyConvexDuality: roadmap&lt;br/&gt;ai-approved&lt;br/&gt;age: 10 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/925'>#925</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3-->N4
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N3-->N5
N2-->N3
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/856'>#856</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N7-->N8
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N7-->N9
N6-->N7
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10-->N11
N6-->N10
M11_2["... (+17 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+6 more)"]
N2-->M11_1
N1-->N2
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158'>#1158</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/854'>#854</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14-->N15
N16["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+1 more)"]
N14-->M16_3
N13-->N14
N17["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310'>#1310</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 22 days"]
N18["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M18["... (more levels)"]
N18-->M18
N17-->N18
N19["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M19["... (more levels)"]
N19-->M19
N17-->N19
M19_3["... (+4 more)"]
N17-->M19_3
N13-->N17
M19_2["... (+1 more)"]
N13-->M19_2
N12-->N13
N20["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/925'>#925</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N21["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N22["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N21-->N22
N23["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N21-->N23
N20-->N21
N24["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/856'>#856</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N25["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
M25["... (more levels)"]
N25-->M25
N24-->N25
N26["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M26["... (more levels)"]
N26-->M26
N24-->N26
M26_3["... (+17 more)"]
N24-->M26_3
N20-->N24
M26_2["... (+6 more)"]
N20-->M26_2
N12-->N20
M26_1["... (+2 more)"]
N12-->M26_1
N1-->N12
```
<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 20)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519'>#1519</a> StratifiedSpacesAndTameTopology: stratifie…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/933'>#933</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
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
M11_1["... (+8 more)"]
N2-->M11_1
N1-->N2
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694'>#1694</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N17["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N16-->N17
N18["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'>#850</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N20["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N21["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N20-->N21
N22["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N20-->N22
N19-->N20
N23["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N24["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M24["... (more levels)"]
N24-->M24
N23-->N24
N25["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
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
<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 22)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038'>#2038</a> ThetaInvariantsOfEuclideanLattices&lt;br/&gt;ai-approved&lt;br/&gt;age: 2 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'>#851</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3-->N4
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N3-->N5
N2-->N3
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N7-->N8
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N7-->N9
N6-->N7
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000'>#1000</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 26 days"]
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N17["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N16-->N17
N18["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/849'>#849</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N20["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N21["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M21["... (more levels)"]
N21-->M21
N20-->N21
N22["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N19-->N20
N23["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N24["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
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
<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 31)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037'>#2037</a> CyclicHomologyLieHomologyAndQuasiFreeAlgeb…&lt;br/&gt;ai-approved&lt;br/&gt;age: 2 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212'>#1212</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'>#1227</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N2-->N3
N1-->N2
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281'>#1281</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 22 days"]
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'>#851</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N6-->N7
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N6-->N8
N5-->N6
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
M10["... (more levels)"]
N10-->M10
N9-->N10
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M11["... (more levels)"]
N11-->M11
N9-->N11
M11_3["... (+7 more)"]
N9-->M11_3
N5-->N9
M11_2["... (+5 more)"]
N5-->M11_2
N4-->N5
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N12-->N13
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/940'>#940</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 27 days"]
M15["... (more levels)"]
N15-->M15
N14-->N15
N12-->N14
M15_2["... (+1 more)"]
N12-->M15_2
N4-->N12
M15_1["... (+8 more)"]
N4-->M15_1
N1-->N4
M15_0["... (+1 more)"]
N1-->M15_0
```
<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930'>#1930</a> QuadraticFormsOverABase: quadratic forms o…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'>#851</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N3["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N4["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3-->N4
N5["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N3-->N5
N2-->N3
N6["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'>#858</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N7["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N8["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N7-->N8
N9["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N7-->N9
N6-->N7
N10["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'>#816</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N11["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/873'>#873</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N13["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'>#792</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 32 days"]
N14["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'>#1167</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N13-->N14
N15["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'>#1688</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N13-->N15
N12-->N13
N16["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'>#848</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N17["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'>#853</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N18["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M18["... (more levels)"]
N18-->M18
N17-->N18
N16-->N17
N19["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'>#857</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
N20["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'>#820</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N19-->N20
N21["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'>#868</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 29 days"]
M21["... (more levels)"]
N21-->M21
N19-->N21
M21_3["... (+1 more)"]
N19-->M21_3
N16-->N19
M21_2["... (+1 more)"]
N16-->M21_2
N12-->N16
M21_1["... (+8 more)"]
N12-->M21_1
N1-->N12
M21_0["... (+4 more)"]
N1-->M21_0
```
