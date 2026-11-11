# Compact PR dependency graphs — depth 0 to 4



[Back to the review-first table](Open-PR-Dependency-Graph) · [#1523 (depth 0)](#pr-1523) · [#1783 (depth 0)](#pr-1783) · [#1926 (depth 0)](#pr-1926) · [#1929 (depth 0)](#pr-1929) · [#1060 (depth 4)](#pr-1060)



Graphs are ordered by ascending dependency depth: the greatest shortest-path distance from this PR to a reachable dependency in the full graph. Each diagram displays up to four levels and two dependencies per PR; `...` marks omitted dependencies or deeper levels. Dashed arrows indicate completed or merged dependencies. Click a PR number to open it.



<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids (depth 0)

```mermaid
flowchart LR
N1["#1523 Pseudoline arrangements and oriented matroids<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
```

<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap (depth 0)

```mermaid
flowchart LR
N1["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
```

<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories (depth 0)

```mermaid
flowchart LR
N1["#1926 LocallyPresentableCategories: locally pres…<br/>no status label"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
```

<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
N1["#1929 FiniteEquivalenceRelations: quotients by f…<br/>awaiting-reviewer"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
```

<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models (depth 4)

```mermaid
flowchart LR
N1["#1060 GrothendieckInfinityGroupoids: Grothendiec…<br/>ai-approved"]
click N1 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
N2["#1227<br/>ai-approved"]
click N2 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
N3["#942<br/>merged"]
click N3 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
N4["#948<br/>merged"]
click N4 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
N5["#1077<br/>merged"]
click N5 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
M5["... (more levels)"]
N5-->M5
N4-.->N5
N3-.->N4
N6["#1077<br/>merged"]
click N6 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
N7["#860<br/>merged"]
click N7 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N6-.->N7
N8["#861<br/>merged"]
click N8 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
M8["... (more levels)"]
N8-->M8
N6-.->N8
M8_3["... (+1 more)"]
N6-->M8_3
N3-.->N6
M8_2["... (+1 more)"]
N3-->M8_2
N2-.->N3
N9["#1142<br/>merged"]
click N9 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
N10["#861<br/>merged"]
click N10 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
N11["#860<br/>merged"]
click N11 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
N10-.->N11
N9-.->N10
N2-.->N9
N1-->N2
```
