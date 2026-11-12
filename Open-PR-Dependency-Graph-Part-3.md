# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. PR number links are embedded in each label, so only the number is clickable while the title, status, and age remain visible and unlinked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059'&gt;#1059&lt;/a&gt; EllipticPeriods: elliptic functions, perio…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/913'&gt;#913&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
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
M11_1["... (+10 more)"]
N2-->M11_1
N1-->N2
class N5 ageAging;
class N1,N2,N3,N4,N6,N7,N8,N9,N10,N11 ageOld;
```
<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'&gt;#1520&lt;/a&gt; GrothendieckTopoi: Grothendieck topoi, geo…&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'&gt;#922&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N2-->N3
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N5-->N6
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N5-->N7
N4-->N5
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N8-->N9
N4-->N8
M9_2["... (+7 more)"]
N4-->M9_2
N2-->N4
M9_1["... (+1 more)"]
N2-->M9_1
N1-->N2
class N1,N7 ageAging;
class N2,N3,N4,N5,N6,N8,N9 ageOld;
```
<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927'&gt;#1927&lt;/a&gt; TotallyDistributiveTopoi: topoi with the i…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'&gt;#1520&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'&gt;#922&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N3-->N4
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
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
class N1 ageFresh;
class N2 ageAging;
class N3,N4,N5,N6,N7 ageOld;
```
<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997'&gt;#1997&lt;/a&gt; ClassifyingTopoi: classifying topoi of geo…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 3 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926'&gt;#1926&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
N1-->N2
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520'&gt;#1520&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/922'&gt;#922&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N4-->N5
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/858'&gt;#858&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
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
class N1,N2 ageFresh;
class N3 ageAging;
class N4,N5,N6,N7,N8 ageOld;
```
<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061'&gt;#1061&lt;/a&gt; LefschetzStructures: Lefschetz structures …&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/929'&gt;#929&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/849'&gt;#849&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-->N4
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N3-->N7
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'&gt;#850&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N10-->N11
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N10-->N12
N9-->N10
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M14["... (more levels)"]
N14-->M14
N13-->N14
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313'&gt;#1313&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 22 days"]
N17["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N18["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N19["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M19["... (more levels)"]
N19-->M19
N18-->N19
N17-->N18
N20["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N21["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N20-->N21
N22["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N17-->N20
M22_2["... (+1 more)"]
N17-->M22_2
N16-->N17
N23["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229'&gt;#1229&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N24["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N25["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M25["... (more levels)"]
N25-->M25
N24-->N25
N23-->N24
N26["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212'&gt;#1212&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N27["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N26-->N27
N23-->N26
M27_2["... (+1 more)"]
N23-->M27_2
N16-->N23
M27_1["... (+1 more)"]
N16-->M27_1
N1-->N16
class N12 ageAging;
class N1,N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N13,N14,N15,N16,N17,N18,N19,N20,N21,N22,N23,N24,N25,N26,N27 ageOld;
```
