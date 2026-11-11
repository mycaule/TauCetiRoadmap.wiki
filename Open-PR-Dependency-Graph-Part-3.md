# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR is represented by a clickable number and a separate, unlinked details box so only the number opens the PR. Colors show age as of 2026-11-11 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1059"]
D1["EllipticPeriods: elliptic functions, perio…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
N2["#913"]
D2["ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
N3["#792"]
D3["ai-approved&lt;br/&gt;age: 32 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N4["#1167"]
D4["ai-approved&lt;br/&gt;age: 24 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N5~~~D5
N6~~~D6
N7~~~D7
N8~~~D8
N9~~~D9
N10~~~D10
N11~~~D11
N3-->N4
N5["#1688"]
D5["ai-approved&lt;br/&gt;age: 14 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#848"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N7["#853"]
D7["ai-approved&lt;br/&gt;age: 29 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857"]
D8["ai-approved&lt;br/&gt;age: 29 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["#857"]
D9["ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N10["#820"]
D10["ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N9-->N10
N11["#868"]
D11["ai-approved&lt;br/&gt;age: 29 days"]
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
class N5,D5 ageRecent;
class N1,D1,N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10,N11,D11 ageOld;
```
<a id="pr-1520"></a>
## #1520 — GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi (depth 15)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1520"]
D1["GrothendieckTopoi: Grothendieck topoi, geo…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N2["#922"]
D2["ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N3["#820"]
D3["ai-approved&lt;br/&gt;age: 30 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N5~~~D5
N6~~~D6
N7~~~D7
N8~~~D8
N9~~~D9
N2-->N3
N4["#858"]
D4["ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N5["#792"]
D5["ai-approved&lt;br/&gt;age: 32 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N6["#1167"]
D6["ai-approved&lt;br/&gt;age: 24 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N5-->N6
N7["#1688"]
D7["ai-approved&lt;br/&gt;age: 14 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N5-->N7
N4-->N5
N8["#816"]
D8["ai-approved&lt;br/&gt;age: 30 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N9["#820"]
D9["ai-approved&lt;br/&gt;age: 30 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N8-->N9
N4-->N8
M9_2["... (+7 more)"]
N4-->M9_2
N2-->N4
M9_1["... (+1 more)"]
N2-->M9_1
N1-->N2
class N7,D7 ageRecent;
class N1,D1 ageAging;
class N2,D2,N3,D3,N4,D4,N5,D5,N6,D6,N8,D8,N9,D9 ageOld;
```
<a id="pr-1927"></a>
## #1927 — TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1927"]
D1["TotallyDistributiveTopoi: topoi with the i…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
N2["#1520"]
D2["ai-approved&lt;br/&gt;age: 17 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N3["#922"]
D3["ai-approved&lt;br/&gt;age: 28 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N4["#820"]
D4["ai-approved&lt;br/&gt;age: 30 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N5~~~D5
N6~~~D6
N7~~~D7
N3-->N4
N5["#858"]
D5["ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N6["#792"]
D6["ai-approved&lt;br/&gt;age: 32 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["#816"]
D7["ai-approved&lt;br/&gt;age: 30 days"]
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
class N1,D1 ageFresh;
class N2,D2 ageAging;
class N3,D3,N4,D4,N5,D5,N6,D6,N7,D7 ageOld;
```
<a id="pr-1997"></a>
## #1997 — ClassifyingTopoi: classifying topoi of geometric theories (depth 16)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1997"]
D1["ClassifyingTopoi: classifying topoi of geo…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 3 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
N2["#1926"]
D2["no status label&lt;br/&gt;age: 4 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N5~~~D5
N6~~~D6
N7~~~D7
N8~~~D8
N1-->N2
N3["#1520"]
D3["ai-approved&lt;br/&gt;age: 17 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
N4["#922"]
D4["ai-approved&lt;br/&gt;age: 28 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
N5["#820"]
D5["ai-approved&lt;br/&gt;age: 30 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N4-->N5
N6["#858"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792"]
D7["ai-approved&lt;br/&gt;age: 32 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["#816"]
D8["ai-approved&lt;br/&gt;age: 30 days"]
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
class N1,D1,N2,D2 ageFresh;
class N3,D3 ageAging;
class N4,D4,N5,D5,N6,D6,N7,D7,N8,D8 ageOld;
```
<a id="pr-1061"></a>
## #1061 — LefschetzStructures: Lefschetz structures and algebraic operators on cohomology (depth 17)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1061"]
D1["LefschetzStructures: Lefschetz structures …&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
N2["#929"]
D2["ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
N3["#849"]
D3["ai-approved&lt;br/&gt;age: 29 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N4["#848"]
D4["ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N5["#853"]
D5["ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M5["... (more levels)"]
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N5~~~D5
N6~~~D6
N7~~~D7
N8~~~D8
N9~~~D9
N10~~~D10
N11~~~D11
N12~~~D12
N13~~~D13
N14~~~D14
N15~~~D15
N16~~~D16
N17~~~D17
N18~~~D18
N19~~~D19
N20~~~D20
N21~~~D21
N22~~~D22
N23~~~D23
N24~~~D24
N25~~~D25
N26~~~D26
N27~~~D27
N5-->M5
N4-->N5
N6["#857"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-->N4
N7["#853"]
D7["ai-approved&lt;br/&gt;age: 29 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N8["#857"]
D8["ai-approved&lt;br/&gt;age: 29 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M8["... (more levels)"]
N8-->M8
N7-->N8
N3-->N7
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["#850"]
D9["ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N10["#792"]
D10["ai-approved&lt;br/&gt;age: 32 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N11["#1167"]
D11["ai-approved&lt;br/&gt;age: 24 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N10-->N11
N12["#1688"]
D12["ai-approved&lt;br/&gt;age: 14 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N10-->N12
N9-->N10
N13["#848"]
D13["ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853"]
D14["ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M14["... (more levels)"]
N14-->M14
N13-->N14
N15["#857"]
D15["ai-approved&lt;br/&gt;age: 29 days"]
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
N16["#1313"]
D16["ai-approved · awaiting-author&lt;br/&gt;age: 22 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
N17["#848"]
D17["ai-approved&lt;br/&gt;age: 29 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N18["#853"]
D18["ai-approved&lt;br/&gt;age: 29 days"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N19["#857"]
D19["ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M19["... (more levels)"]
N19-->M19
N18-->N19
N17-->N18
N20["#857"]
D20["ai-approved&lt;br/&gt;age: 29 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N21["#820"]
D21["ai-approved&lt;br/&gt;age: 30 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N20-->N21
N22["#868"]
D22["ai-approved&lt;br/&gt;age: 29 days"]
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
N23["#1229"]
D23["ai-approved&lt;br/&gt;age: 23 days"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
N24["#853"]
D24["ai-approved&lt;br/&gt;age: 29 days"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N25["#857"]
D25["ai-approved&lt;br/&gt;age: 29 days"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M25["... (more levels)"]
N25-->M25
N24-->N25
N23-->N24
N26["#1212"]
D26["ai-approved&lt;br/&gt;age: 23 days"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N27["#1227"]
D27["ai-approved&lt;br/&gt;age: 23 days"]
click N27 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N26-->N27
N23-->N26
M27_2["... (+1 more)"]
N23-->M27_2
N16-->N23
M27_1["... (+1 more)"]
N16-->M27_1
N1-->N16
class N12,D12 ageRecent;
class N1,D1,N2,D2,N3,D3,N4,D4,N5,D5,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10,N11,D11,N13,D13,N14,D14,N15,D15,N16,D16,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21,N22,D22,N23,D23,N24,D24,N25,D25,N26,D26,N27,D27 ageOld;
```
