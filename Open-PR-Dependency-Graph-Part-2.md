# Compact PR dependency graphs — #1521, #2036, #1747, #1058, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#2036](#pr-2036) · [#1747](#pr-1747) · [#1058](#pr-1058) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR is represented by a clickable number and a separate, unlinked details box so only the number opens the PR. Colors show age as of 2026-11-11 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1521"]
D1["HomotopyTheoryOfCategories: basic localize…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
N2["#1901"]
D2["no status label&lt;br/&gt;age: 5 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901"
N1~~~D1
N2~~~D2
N3~~~D3
N4~~~D4
N1-->N2
N3["#1060"]
D3["ai-approved&lt;br/&gt;age: 25 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N4["#1227"]
D4["ai-approved&lt;br/&gt;age: 23 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N3-->N4
N1-->N3
M4_0["... (+1 more)"]
N1-->M4_0
class N2,D2 ageFresh;
class N1,D1 ageAging;
class N3,D3,N4,D4 ageOld;
```
<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#2036"]
D1["HomologicalStabilityOfGeneralLinearGroups:…&lt;br/&gt;ai-approved&lt;br/&gt;age: 2 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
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
N2-->N3
N1-->N2
N4["#1227"]
D4["ai-approved&lt;br/&gt;age: 23 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N1-->N4
M4_0["... (+1 more)"]
N1-->M4_0
class N1,D1 ageFresh;
class N2,D2,N3,D3,N4,D4 ageOld;
```
<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1747"]
D1["PCurvature: p-curvature, Cartier descent a…&lt;br/&gt;ai-approved&lt;br/&gt;age: 13 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
N2["#857"]
D2["ai-approved&lt;br/&gt;age: 29 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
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
N10~~~D10
N2-->N3
N4["#868"]
D4["ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N5["#940"]
D5["ai-approved&lt;br/&gt;age: 27 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N6["#816"]
D6["ai-approved&lt;br/&gt;age: 30 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
M6["... (more levels)"]
N6-->M6
N5-->N6
N4-->N5
N2-->N4
M6_1["... (+1 more)"]
N2-->M6_1
N1-->N2
N7["#868"]
D7["ai-approved&lt;br/&gt;age: 29 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
N8["#940"]
D8["ai-approved&lt;br/&gt;age: 27 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
N9["#816"]
D9["ai-approved&lt;br/&gt;age: 30 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
N10["#820"]
D10["ai-approved&lt;br/&gt;age: 30 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N9-->N10
N8-->N9
N7-->N8
N1-->N7
M10_0["... (+1 more)"]
N1-->M10_0
class N1,D1 ageRecent;
class N2,D2,N3,D3,N4,D4,N5,D5,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10 ageOld;
```
<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1058"]
D1["GrothendieckTeichmuller: the profinite Gro…&lt;br/&gt;no status label&lt;br/&gt;age: 25 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
N2["#850"]
D2["ai-approved&lt;br/&gt;age: 29 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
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
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
class N5,D5 ageRecent;
class N1,D1,N2,D2,N3,D3,N4,D4,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10,N11,D11 ageOld;
```
<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["#1522"]
D1["GroupSchemesOverABase: multiplicative type…&lt;br/&gt;ai-approved&lt;br/&gt;age: 17 days"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
N2["#849"]
D2["ai-approved&lt;br/&gt;age: 29 days"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
N3["#848"]
D3["ai-approved&lt;br/&gt;age: 29 days"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
N4["#853"]
D4["ai-approved&lt;br/&gt;age: 29 days"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N5["#857"]
D5["ai-approved&lt;br/&gt;age: 29 days"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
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
N5-->M5
N4-->N5
N3-->N4
N6["#857"]
D6["ai-approved&lt;br/&gt;age: 29 days"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N7["#820"]
D7["ai-approved&lt;br/&gt;age: 30 days"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N6-->N7
N8["#868"]
D8["ai-approved&lt;br/&gt;age: 29 days"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M8["... (more levels)"]
N8-->M8
N6-->N8
M8_3["... (+1 more)"]
N6-->M8_3
N3-->N6
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["#853"]
D9["ai-approved&lt;br/&gt;age: 29 days"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
N10["#857"]
D10["ai-approved&lt;br/&gt;age: 29 days"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
N11["#820"]
D11["ai-approved&lt;br/&gt;age: 30 days"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
N10-->N11
N12["#868"]
D12["ai-approved&lt;br/&gt;age: 29 days"]
click N12 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
M12["... (more levels)"]
N12-->M12
N10-->N12
M12_3["... (+1 more)"]
N10-->M12_3
N9-->N10
N2-->N9
M12_1["... (+1 more)"]
N2-->M12_1
N1-->N2
N13["#850"]
D13["ai-approved&lt;br/&gt;age: 29 days"]
click N13 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
N14["#792"]
D14["ai-approved&lt;br/&gt;age: 32 days"]
click N14 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
N15["#1167"]
D15["ai-approved&lt;br/&gt;age: 24 days"]
click N15 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
N14-->N15
N16["#1688"]
D16["ai-approved&lt;br/&gt;age: 14 days"]
click N16 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
N14-->N16
N13-->N14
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
N13-->N17
M22_1["... (+5 more)"]
N13-->M22_1
N1-->N13
M22_0["... (+3 more)"]
N1-->M22_0
class N16,D16 ageRecent;
class N1,D1 ageAging;
class N2,D2,N3,D3,N4,D4,N5,D5,N6,D6,N7,D7,N8,D8,N9,D9,N10,D10,N11,D11,N12,D12,N13,D13,N14,D14,N15,D15,N17,D17,N18,D18,N19,D19,N20,D20,N21,D21,N22,D22 ageOld;
```
