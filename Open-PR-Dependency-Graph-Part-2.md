# Compact PR dependency graphs — #1521, #2036, #1747, #1058, #1522

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1521](#pr-1521) · [#2036](#pr-2036) · [#1747](#pr-1747) · [#1058](#pr-1058) · [#1522](#pr-1522)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Mermaid Markdown labels keep the full title, status, and age visible, with only the PR number linked; the rest of the label is not clickable. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1521"></a>
## #1521 — HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups (depth 2)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["`[#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) HomotopyTheoryOfCategories: basic localize…
ai-approved
age: 18 days`"]
N2["`[#1901](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901)
draft
age: 5 days`"]
N1-->N2
N3["`[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)
ai-approved
age: 25 days`"]
N4["`[#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
ai-approved · awaiting-author
age: 23 days`"]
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
N1["`[#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) HomologicalStabilityOfGeneralLinearGroups:…
ai-approved
age: 3 days`"]
N2["`[#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)
ai-approved
age: 24 days`"]
N3["`[#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
ai-approved · awaiting-author
age: 23 days`"]
N2-->N3
N1-->N2
N4["`[#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
ai-approved · awaiting-author
age: 23 days`"]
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
N1["`[#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) PCurvature: p-curvature, Cartier descent a…
ai-approved
age: 14 days`"]
N2["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
N3["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N2-->N3
N4["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
N5["`[#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
ai-approved
age: 28 days`"]
N6["`[#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)
ai-approved
age: 31 days`"]
M6["... (more levels)"]
N6-->M6
N5-->N6
N4-->N5
N2-->N4
M6_1["... (+1 more)"]
N2-->M6_1
N1-->N2
N7["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
N8["`[#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940)
ai-approved
age: 28 days`"]
N9["`[#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)
ai-approved
age: 31 days`"]
N10["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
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
N1["`[#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) GrothendieckTeichmuller: the profinite Gro…
no status label
age: 25 days`"]
N2["`[#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)
ai-approved
age: 30 days`"]
N3["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
N4["`[#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167)
ai-approved · awaiting-author
age: 24 days`"]
N3-->N4
N5["`[#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)
ai-approved · awaiting-author
age: 15 days`"]
N3-->N5
N2-->N3
N6["`[#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848)
ai-approved
age: 30 days`"]
N7["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N8["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N6-->N7
N9["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
N10["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N9-->N10
N11["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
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
N1["`[#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) GroupSchemesOverABase: multiplicative type…
ai-approved
age: 18 days`"]
N2["`[#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849)
ai-approved
age: 30 days`"]
N3["`[#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848)
ai-approved
age: 30 days`"]
N4["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N5["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M5["... (more levels)"]
N5-->M5
N4-->N5
N3-->N4
N6["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
N7["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N6-->N7
N8["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
M8["... (more levels)"]
N8-->M8
N6-->N8
M8_3["... (+1 more)"]
N6-->M8_3
N3-->N6
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N10["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
N11["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N10-->N11
N12["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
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
N13["`[#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)
ai-approved
age: 30 days`"]
N14["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
N15["`[#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167)
ai-approved · awaiting-author
age: 24 days`"]
N14-->N15
N16["`[#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)
ai-approved · awaiting-author
age: 15 days`"]
N14-->N16
N13-->N14
N17["`[#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848)
ai-approved
age: 30 days`"]
N18["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N19["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M19["... (more levels)"]
N19-->M19
N18-->N19
N17-->N18
N20["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
N21["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N20-->N21
N22["`[#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868)
ai-approved
age: 30 days`"]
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
