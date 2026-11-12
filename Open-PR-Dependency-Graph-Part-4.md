# Compact PR dependency graphs — #1782, #1519, #2038, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. PR number links are embedded in each label, so only the number is clickable while the title, status, and age remain visible and unlinked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 18)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782'&gt;#1782&lt;/a&gt; LocallyConvexDuality: roadmap&lt;br/&gt;ai-approved&lt;br/&gt;age: 11 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/925'&gt;#925&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N3-->N4
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N3-->N5
N2-->N3
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/856'&gt;#856&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N7-->N8
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N7-->N9
N6-->N7
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N10-->N11
N6-->N10
M11_2["... (+17 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+6 more)"]
N2-->M11_1
N1-->N2
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158'&gt;#1158&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/854'&gt;#854&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N14-->N15
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+1 more)"]
N14-->M16_3
N13-->N14
N17["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310'&gt;#1310&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N18["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
M18["... (more levels)"]
N18-->M18
N17-->N18
N19["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M19["... (more levels)"]
N19-->M19
N17-->N19
M19_3["... (+4 more)"]
N17-->M19_3
N13-->N17
M19_2["... (+1 more)"]
N13-->M19_2
N12-->N13
N20["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/925'&gt;#925&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N21["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N22["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N21-->N22
N23["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N21-->N23
N20-->N21
N24["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/856'&gt;#856&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N25["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
M25["... (more levels)"]
N25-->M25
N24-->N25
N26["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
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
class N1 ageRecent;
class N5,N9,N23 ageAging;
class N2,N3,N4,N6,N7,N8,N10,N11,N12,N13,N14,N15,N16,N17,N18,N19,N20,N21,N22,N24,N25,N26 ageOld;
```
<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 20)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519'&gt;#1519&lt;/a&gt; StratifiedSpacesAndTameTopology: stratifie…&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/933'&gt;#933&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N3-->N4
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N3-->N5
N2-->N3
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N9-->N10
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694'&gt;#1694&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 15 days"]
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N17["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N16-->N17
N18["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'&gt;#850&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N20["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N21["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N20-->N21
N22["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N20-->N22
N19-->N20
N23["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N24["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M24["... (more levels)"]
N24-->M24
N23-->N24
N25["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
class N1,N5,N12,N22 ageAging;
class N2,N3,N4,N6,N7,N8,N9,N10,N11,N13,N14,N15,N16,N17,N18,N19,N20,N21,N23,N24,N25 ageOld;
```
<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 22)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038'&gt;#2038&lt;/a&gt; Roadmap: ThetaInvariantsOfEuclideanLattices&lt;br/&gt;ai-approved&lt;br/&gt;age: 3 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'&gt;#851&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N3-->N4
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N3-->N5
N2-->N3
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N7-->N8
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N7-->N9
N6-->N7
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000'&gt;#1000&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 27 days"]
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N17["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N16-->N17
N18["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M18["... (more levels)"]
N18-->M18
N16-->N18
M18_3["... (+1 more)"]
N16-->M18_3
N13-->N16
M18_2["... (+1 more)"]
N13-->M18_2
N12-->N13
N19["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/849'&gt;#849&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N20["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N21["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M21["... (more levels)"]
N21-->M21
N20-->N21
N22["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N19-->N20
N23["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N24["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
class N1 ageFresh;
class N5,N9 ageAging;
class N2,N3,N4,N6,N7,N8,N10,N11,N12,N13,N14,N15,N16,N17,N18,N19,N20,N21,N22,N23,N24 ageOld;
```
<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 31)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037'&gt;#2037&lt;/a&gt; CyclicHomologyLieHomologyAndQuasiFreeAlgeb…&lt;br/&gt;ai-approved&lt;br/&gt;age: 3 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212'&gt;#1212&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N2-->N3
N1-->N2
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281'&gt;#1281&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'&gt;#851&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N6-->N7
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N6-->N8
N5-->N6
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
M10["... (more levels)"]
N10-->M10
N9-->N10
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
M11["... (more levels)"]
N11-->M11
N9-->N11
M11_3["... (+7 more)"]
N9-->M11_3
N5-->N9
M11_2["... (+5 more)"]
N5-->M11_2
N4-->N5
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N12-->N13
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/940'&gt;#940&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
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
class N1 ageFresh;
class N8 ageAging;
class N2,N3,N4,N5,N6,N7,N9,N10,N11,N12,N13,N14,N15 ageOld;
```
<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930'&gt;#1930&lt;/a&gt; QuadraticFormsOverABase: quadratic forms o…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/851'&gt;#851&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N3-->N4
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N3-->N5
N2-->N3
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N7-->N8
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N7-->N9
N6-->N7
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/873'&gt;#873&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N13-->N14
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N13-->N15
N12-->N13
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N17["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N18["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M18["... (more levels)"]
N18-->M18
N17-->N18
N16-->N17
N19["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N20["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N19-->N20
N21["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
class N1 ageFresh;
class N5,N9,N15 ageAging;
class N2,N3,N4,N6,N7,N8,N10,N11,N12,N13,N14,N16,N17,N18,N19,N20,N21 ageOld;
```
