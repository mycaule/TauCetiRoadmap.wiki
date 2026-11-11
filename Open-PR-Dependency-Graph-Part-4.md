# Compact PR dependency graphs — #1782, #1519, #2038, #2037, #1930

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1782](#pr-1782) · [#1519](#pr-1519) · [#2038](#pr-2038) · [#2037](#pr-2037) · [#1930](#pr-1930)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR is represented by a clickable number and a separate, unlinked details box so only the number opens the PR. Colors show age as of 2026-11-11 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1782"></a>
## #1782 — LocallyConvexDuality: roadmap (depth 18)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1782"]
D1["LocallyConvexDuality: roadmap&lt;br/&gt;ai-approved&lt;br/&gt;age: 10 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
N2["#925"]
D2["ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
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
N3-->N4
N5["#1688"]
D5["ai-approved&lt;br/&gt;age: 14 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#856"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
N7["#792"]
D7["ai-approved&lt;br/&gt;age: 32 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N8["#1167"]
D8["ai-approved&lt;br/&gt;age: 24 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N7-->N8
N9["#1688"]
D9["ai-approved&lt;br/&gt;age: 14 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N7-->N9
N6-->N7
N10["#816"]
D10["ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N11["#820"]
D11["ai-approved&lt;br/&gt;age: 30 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->N11
N6-->N10
M11_2["... (+17 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+6 more)"]
N2-->M11_1
N1-->N2
N12["#1158"]
D12["ai-approved&lt;br/&gt;age: 24 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158"
N13["#854"]
D13["ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
N14["#857"]
D14["ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N15["#820"]
D15["ai-approved&lt;br/&gt;age: 30 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N14-->N15
N16["#868"]
D16["ai-approved&lt;br/&gt;age: 29 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M16["... (more levels)"]
N16-->M16
N14-->N16
M16_3["... (+1 more)"]
N14-->M16_3
N13-->N14
N17["#1310"]
D17["ai-approved&lt;br/&gt;age: 22 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
N18["#816"]
D18["ai-approved&lt;br/&gt;age: 30 days"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M18["... (more levels)"]
N18-->M18
N17-->N18
N19["#857"]
D19["ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M19["... (more levels)"]
N19-->M19
N17-->N19
M19_3["... (+4 more)"]
N17-->M19_3
N13-->N17
M19_2["... (+1 more)"]
N13-->M19_2
N12-->N13
N20["#925"]
D20["ai-approved&lt;br/&gt;age: 28 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
N21["#792"]
D21["ai-approved&lt;br/&gt;age: 32 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N22["#1167"]
D22["ai-approved&lt;br/&gt;age: 24 days"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N21-->N22
N23["#1688"]
D23["ai-approved&lt;br/&gt;age: 14 days"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N21-->N23
N20-->N21
N24["#856"]
D24["ai-approved&lt;br/&gt;age: 29 days"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
N25["#792"]
D25["ai-approved&lt;br/&gt;age: 32 days"]
click N25 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M25["... (more levels)"]
N25-->M25
N24-->N25
N26["#816"]
D26["ai-approved&lt;br/&gt;age: 30 days"]
click N26 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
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
class N1,D1,N5,D5,N9,D9,N23,D23 ageRecent;
class N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N10,D10,N11,D11,N12,D12,N13,D13,N14,D14,N15,D15,N16,D16,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21,N22,D22,N24,D24,N25,D25,N26,D26 ageOld;
```
<a id="pr-1519"></a>
## #1519 — StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology (depth 20)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1519"]
D1["StratifiedSpacesAndTameTopology: stratifie…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
N2["#933"]
D2["ai-approved&lt;br/&gt;age: 28 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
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
M11_1["... (+8 more)"]
N2-->M11_1
N1-->N2
N12["#1694"]
D12["ai-approved&lt;br/&gt;age: 14 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
N13["#848"]
D13["ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853"]
D14["ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N15["#857"]
D15["ai-approved&lt;br/&gt;age: 29 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["#857"]
D16["ai-approved&lt;br/&gt;age: 29 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N17["#820"]
D17["ai-approved&lt;br/&gt;age: 30 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N16-->N17
N18["#868"]
D18["ai-approved&lt;br/&gt;age: 29 days"]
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
N19["#850"]
D19["ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N20["#792"]
D20["ai-approved&lt;br/&gt;age: 32 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N21["#1167"]
D21["ai-approved&lt;br/&gt;age: 24 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N20-->N21
N22["#1688"]
D22["ai-approved&lt;br/&gt;age: 14 days"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N20-->N22
N19-->N20
N23["#848"]
D23["ai-approved&lt;br/&gt;age: 29 days"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N24["#853"]
D24["ai-approved&lt;br/&gt;age: 29 days"]
click N24 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M24["... (more levels)"]
N24-->M24
N23-->N24
N25["#857"]
D25["ai-approved&lt;br/&gt;age: 29 days"]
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
class N5,D5,N12,D12,N22,D22 ageRecent;
class N1,D1 ageAging;
class N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10,N11,D11,N13,D13,N14,D14,N15,D15,N16,D16,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21,N23,D23,N24,D24,N25,D25 ageOld;
```
<a id="pr-2038"></a>
## #2038 — Roadmap: ThetaInvariantsOfEuclideanLattices (depth 22)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2038"]
D1["ThetaInvariantsOfEuclideanLattices&lt;br/&gt;ai-approved&lt;br/&gt;age: 2 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
N2["#851"]
D2["ai-approved&lt;br/&gt;age: 29 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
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
N3-->N4
N5["#1688"]
D5["ai-approved&lt;br/&gt;age: 14 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#858"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792"]
D7["ai-approved&lt;br/&gt;age: 32 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N8["#1167"]
D8["ai-approved&lt;br/&gt;age: 24 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N7-->N8
N9["#1688"]
D9["ai-approved&lt;br/&gt;age: 14 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N7-->N9
N6-->N7
N10["#816"]
D10["ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N11["#820"]
D11["ai-approved&lt;br/&gt;age: 30 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["#1000"]
D12["ai-approved&lt;br/&gt;age: 26 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
N13["#848"]
D13["ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N14["#853"]
D14["ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N15["#857"]
D15["ai-approved&lt;br/&gt;age: 29 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M15["... (more levels)"]
N15-->M15
N14-->N15
N13-->N14
N16["#857"]
D16["ai-approved&lt;br/&gt;age: 29 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N17["#820"]
D17["ai-approved&lt;br/&gt;age: 30 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N16-->N17
N18["#868"]
D18["ai-approved&lt;br/&gt;age: 29 days"]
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
N19["#849"]
D19["ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N20["#848"]
D20["ai-approved&lt;br/&gt;age: 29 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N21["#853"]
D21["ai-approved&lt;br/&gt;age: 29 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
M21["... (more levels)"]
N21-->M21
N20-->N21
N22["#857"]
D22["ai-approved&lt;br/&gt;age: 29 days"]
click N22 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M22["... (more levels)"]
N22-->M22
N20-->N22
M22_3["... (+1 more)"]
N20-->M22_3
N19-->N20
N23["#853"]
D23["ai-approved&lt;br/&gt;age: 29 days"]
click N23 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N24["#857"]
D24["ai-approved&lt;br/&gt;age: 29 days"]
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
class N1,D1 ageFresh;
class N5,D5,N9,D9 ageRecent;
class N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N10,D10,N11,D11,N12,D12,N13,D13,N14,D14,N15,D15,N16,D16,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21,N22,D22,N23,D23,N24,D24 ageOld;
```
<a id="pr-2037"></a>
## #2037 — CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras (depth 31)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2037"]
D1["CyclicHomologyLieHomologyAndQuasiFreeAlgeb…&lt;br/&gt;ai-approved&lt;br/&gt;age: 2 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
N2["#1212"]
D2["ai-approved&lt;br/&gt;age: 23 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
N3["#1227"]
D3["ai-approved&lt;br/&gt;age: 23 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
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
N2-->N3
N1-->N2
N4["#1281"]
D4["ai-approved&lt;br/&gt;age: 22 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
N5["#851"]
D5["ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
N6["#792"]
D6["ai-approved&lt;br/&gt;age: 32 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N7["#1167"]
D7["ai-approved&lt;br/&gt;age: 24 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N6-->N7
N8["#1688"]
D8["ai-approved&lt;br/&gt;age: 14 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N6-->N8
N5-->N6
N9["#858"]
D9["ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N10["#792"]
D10["ai-approved&lt;br/&gt;age: 32 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
M10["... (more levels)"]
N10-->M10
N9-->N10
N11["#816"]
D11["ai-approved&lt;br/&gt;age: 30 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M11["... (more levels)"]
N11-->M11
N9-->N11
M11_3["... (+7 more)"]
N9-->M11_3
N5-->N9
M11_2["... (+5 more)"]
N5-->M11_2
N4-->N5
N12["#857"]
D12["ai-approved&lt;br/&gt;age: 29 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N13["#820"]
D13["ai-approved&lt;br/&gt;age: 30 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N12-->N13
N14["#868"]
D14["ai-approved&lt;br/&gt;age: 29 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N15["#940"]
D15["ai-approved&lt;br/&gt;age: 27 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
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
class N1,D1 ageFresh;
class N8,D8 ageRecent;
class N2,D2,N3,D3,N4,D4,N5,D5,N6,D6,N7,D7,N9,D9,N10,D10,N11,D11,N12,D12,N13,D13,N14,D14,N15,D15 ageOld;
```
<a id="pr-1930"></a>
## #1930 — QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants (depth 34)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1930"]
D1["QuadraticFormsOverABase: quadratic forms o…&lt;br/&gt;ai-approved&lt;br/&gt;age: 4 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
N2["#851"]
D2["ai-approved&lt;br/&gt;age: 29 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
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
N3-->N4
N5["#1688"]
D5["ai-approved&lt;br/&gt;age: 14 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N3-->N5
N2-->N3
N6["#858"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
N7["#792"]
D7["ai-approved&lt;br/&gt;age: 32 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N8["#1167"]
D8["ai-approved&lt;br/&gt;age: 24 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N7-->N8
N9["#1688"]
D9["ai-approved&lt;br/&gt;age: 14 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N7-->N9
N6-->N7
N10["#816"]
D10["ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N11["#820"]
D11["ai-approved&lt;br/&gt;age: 30 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->N11
N6-->N10
M11_2["... (+7 more)"]
N6-->M11_2
N2-->N6
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
N12["#873"]
D12["ai-approved&lt;br/&gt;age: 29 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
N13["#792"]
D13["ai-approved&lt;br/&gt;age: 32 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N14["#1167"]
D14["ai-approved&lt;br/&gt;age: 24 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N13-->N14
N15["#1688"]
D15["ai-approved&lt;br/&gt;age: 14 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N13-->N15
N12-->N13
N16["#848"]
D16["ai-approved&lt;br/&gt;age: 29 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N17["#853"]
D17["ai-approved&lt;br/&gt;age: 29 days"]
click N17 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N18["#857"]
D18["ai-approved&lt;br/&gt;age: 29 days"]
click N18 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
M18["... (more levels)"]
N18-->M18
N17-->N18
N16-->N17
N19["#857"]
D19["ai-approved&lt;br/&gt;age: 29 days"]
click N19 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N20["#820"]
D20["ai-approved&lt;br/&gt;age: 30 days"]
click N20 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N19-->N20
N21["#868"]
D21["ai-approved&lt;br/&gt;age: 29 days"]
click N21 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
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
class N1,D1 ageFresh;
class N5,D5,N9,D9,N15,D15 ageRecent;
class N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N10,D10,N11,D11,N12,D12,N13,D13,N14,D14,N16,D16,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21 ageOld;
```
