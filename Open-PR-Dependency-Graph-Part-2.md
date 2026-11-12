# Compact PR dependency graphs — #1521, #2036, #1747, #1058, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#2036](#pr-2036) · [#1747](#pr-1747) · [#1058](#pr-1058) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. PR number links are embedded in each label, so only the number is clickable while the title, status, and age remain visible and unlinked. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521'&gt;#1521&lt;/a&gt; HomotopyTheoryOfCategories: basic localize…&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901'&gt;#1901&lt;/a&gt;&lt;br/&gt;draft&lt;br/&gt;age: 5 days"]
N1-->N2
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060'&gt;#1060&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N3-->N4
N1-->N3
M4_0["... (+1 more)"]
N1-->M4_0
class N2 ageFresh;
class N1 ageAging;
class N3,N4 ageOld;
```
<a id="pr-2036"></a>
## #2036 — HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) (depth 7)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036'&gt;#2036&lt;/a&gt; HomologicalStabilityOfGeneralLinearGroups:…&lt;br/&gt;ai-approved&lt;br/&gt;age: 3 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212'&gt;#1212&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 24 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N2-->N3
N1-->N2
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'&gt;#1227&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 23 days"]
N1-->N4
M4_0["... (+1 more)"]
N1-->M4_0
class N1 ageFresh;
class N2,N3,N4 ageOld;
```
<a id="pr-1747"></a>
## #1747 — PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions (depth 8)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747'&gt;#1747&lt;/a&gt; PCurvature: p-curvature, Cartier descent a…&lt;br/&gt;ai-approved&lt;br/&gt;age: 14 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N2-->N3
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/940'&gt;#940&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
M6["... (more levels)"]
N6-->M6
N5-->N6
N4-->N5
N2-->N4
M6_1["... (+1 more)"]
N2-->M6_1
N1-->N2
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/940'&gt;#940&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 28 days"]
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/816'&gt;#816&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 31 days"]
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N9-->N10
N8-->N9
N7-->N8
N1-->N7
M10_0["... (+1 more)"]
N1-->M10_0
class N1 ageRecent;
class N2,N3,N4,N5,N6,N7,N8,N9,N10 ageOld;
```
<a id="pr-1058"></a>
## #1058 — GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group (depth 11)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058'&gt;#1058&lt;/a&gt; GrothendieckTeichmuller: the profinite Gro…&lt;br/&gt;no status label&lt;br/&gt;age: 25 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'&gt;#850&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
M11_1["... (+5 more)"]
N2-->M11_1
N1-->N2
class N5 ageAging;
class N1,N2,N3,N4,N6,N7,N8,N9,N10,N11 ageOld;
```
<a id="pr-1522"></a>
## #1522 — GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base (depth 12)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522'&gt;#1522&lt;/a&gt; GroupSchemesOverABase: multiplicative type…&lt;br/&gt;ai-approved&lt;br/&gt;age: 18 days"]
N2["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/849'&gt;#849&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N3["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/848'&gt;#848&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N4["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N5["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M5["... (more levels)"]
N5-->M5
N4-->N5
N3-->N4
N6["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N7["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N6-->N7
N8["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
M8["... (more levels)"]
N8-->M8
N6-->N8
M8_3["... (+1 more)"]
N6-->M8_3
N3-->N6
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/853'&gt;#853&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N10["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/857'&gt;#857&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N11["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/820'&gt;#820&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 31 days"]
N10-->N11
N12["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/868'&gt;#868&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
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
N13["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/850'&gt;#850&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 30 days"]
N14["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/792'&gt;#792&lt;/a&gt;&lt;br/&gt;ai-approved&lt;br/&gt;age: 33 days"]
N15["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167'&gt;#1167&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 24 days"]
N14-->N15
N16["&lt;a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688'&gt;#1688&lt;/a&gt;&lt;br/&gt;ai-approved · awaiting-author&lt;br/&gt;age: 15 days"]
N14-->N16
N13-->N14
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
N13-->N17
M22_1["... (+5 more)"]
N13-->M22_1
N1-->N13
M22_0["... (+3 more)"]
N1-->M22_0
class N1,N16 ageAging;
class N2,N3,N4,N5,N6,N7,N8,N9,N10,N11,N12,N13,N14,N15,N17,N18,N19,N20,N21,N22 ageOld;
```
