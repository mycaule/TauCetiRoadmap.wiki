# Compact PR dependency graphs — #1059, #1520, #1927, #1997, #1061

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1059](#pr-1059) · [#1520](#pr-1520) · [#1927](#pr-1927) · [#1997](#pr-1997) · [#1061](#pr-1061)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Mermaid Markdown labels keep the full title, status, and age visible, with only the PR number linked; the rest of the label is not clickable. Colors show age as of 2026-11-12 UTC: green 0–7 days, yellow 8–14 days, orange 15–21 days, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-1059"></a>
## #1059 — EllipticPeriods: elliptic functions, periods and complex multiplication (depth 14)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
N1["`[#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) EllipticPeriods: elliptic functions, perio…
ai-approved
age: 25 days`"]
N2["`[#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913)
ai-approved
age: 28 days`"]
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
N1["`[#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) GrothendieckTopoi: Grothendieck topoi, geo…
ai-approved
age: 18 days`"]
N2["`[#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922)
ai-approved
age: 28 days`"]
N3["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N2-->N3
N4["`[#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858)
ai-approved
age: 30 days`"]
N5["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
N6["`[#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167)
ai-approved · awaiting-author
age: 24 days`"]
N5-->N6
N7["`[#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)
ai-approved · awaiting-author
age: 15 days`"]
N5-->N7
N4-->N5
N8["`[#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)
ai-approved
age: 31 days`"]
N9["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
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
N1["`[#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) TotallyDistributiveTopoi: topoi with the i…
ai-approved
age: 4 days`"]
N2["`[#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)
ai-approved
age: 18 days`"]
N3["`[#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922)
ai-approved
age: 28 days`"]
N4["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N3-->N4
N5["`[#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858)
ai-approved
age: 30 days`"]
N6["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
M6["... (more levels)"]
N6-->M6
N5-->N6
N7["`[#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)
ai-approved
age: 31 days`"]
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
N1["`[#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) ClassifyingTopoi: classifying topoi of geo…
awaiting-reviewer
age: 3 days`"]
N2["`[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)
ai-approved
age: 4 days`"]
N1-->N2
N3["`[#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)
ai-approved
age: 18 days`"]
N4["`[#922](https://github.com/TauCetiProject/TauCetiRoadmap/pull/922)
ai-approved
age: 28 days`"]
N5["`[#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820)
ai-approved · awaiting-author
age: 31 days`"]
N4-->N5
N6["`[#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858)
ai-approved
age: 30 days`"]
N7["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
M7["... (more levels)"]
N7-->M7
N6-->N7
N8["`[#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)
ai-approved
age: 31 days`"]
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
N1["`[#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) LefschetzStructures: Lefschetz structures …
ai-approved
age: 25 days`"]
N2["`[#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929)
ai-approved
age: 28 days`"]
N3["`[#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849)
ai-approved
age: 30 days`"]
N4["`[#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848)
ai-approved
age: 30 days`"]
N5["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
M5["... (more levels)"]
N5-->M5
N4-->N5
N6["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M6["... (more levels)"]
N6-->M6
N4-->N6
M6_3["... (+1 more)"]
N4-->M6_3
N3-->N4
N7["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N8["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M8["... (more levels)"]
N8-->M8
N7-->N8
N3-->N7
M8_2["... (+1 more)"]
N3-->M8_2
N2-->N3
N9["`[#850](https://github.com/TauCetiProject/TauCetiRoadmap/pull/850)
ai-approved
age: 30 days`"]
N10["`[#792](https://github.com/TauCetiProject/TauCetiRoadmap/pull/792)
ai-approved
age: 33 days`"]
N11["`[#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167)
ai-approved · awaiting-author
age: 24 days`"]
N10-->N11
N12["`[#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688)
ai-approved · awaiting-author
age: 15 days`"]
N10-->N12
N9-->N10
N13["`[#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848)
ai-approved
age: 30 days`"]
N14["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
M14["... (more levels)"]
N14-->M14
N13-->N14
N15["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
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
N16["`[#1313](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313)
ai-approved · awaiting-author
age: 22 days`"]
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
N16-->N17
N23["`[#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229)
ai-approved
age: 23 days`"]
N24["`[#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853)
ai-approved
age: 30 days`"]
N25["`[#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857)
ai-approved
age: 30 days`"]
M25["... (more levels)"]
N25-->M25
N24-->N25
N23-->N24
N26["`[#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)
ai-approved
age: 24 days`"]
N27["`[#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227)
ai-approved · awaiting-author
age: 23 days`"]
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
