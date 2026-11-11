# Compact PR dependency graphs — #1523, #1783, #1926, #1929, #1060

[Back to the review-first table](Open-PR-Dependency-Graph) · [#1523](#pr-1523) · [#1783](#pr-1783) · [#1926](#pr-1926) · [#1929](#pr-1929) · [#1060](#pr-1060)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Each PR node shows its age in whole days since creation, as of 2026-11-11 UTC. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete. Click a PR number to open it.

<a id="pr-1523"></a>
## #1523 — Pseudoline arrangements and oriented matroids (depth 0)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523'>#1523</a> Pseudoline arrangements and oriented matroids&lt;br/&gt;no status label&lt;br/&gt;age: 17 days"]

```
<a id="pr-1783"></a>
## #1783 — GrothendieckUniverses: roadmap (depth 0)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783'>#1783</a> GrothendieckUniverses: roadmap&lt;br/&gt;no status label&lt;br/&gt;age: 10 days"]

```
<a id="pr-1926"></a>
## #1926 — LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories (depth 0)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926'>#1926</a> LocallyPresentableCategories: locally pres…&lt;br/&gt;no status label&lt;br/&gt;age: 4 days"]

```
<a id="pr-1929"></a>
## #1929 — FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity (depth 0)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929'>#1929</a> FiniteEquivalenceRelations: quotients by f…&lt;br/&gt;awaiting-reviewer&lt;br/&gt;age: 4 days"]

```
<a id="pr-1060"></a>
## #1060 — GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models (depth 1)

```mermaid
flowchart LR
N1["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060'>#1060</a> GrothendieckInfinityGroupoids: Grothendiec…&lt;br/&gt;ai-approved&lt;br/&gt;age: 25 days"]
N2["<a href='https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227'>#1227</a>&lt;br/&gt;ai-approved&lt;br/&gt;age: 23 days"]
N1-->N2
```
