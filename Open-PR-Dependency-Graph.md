# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **12 open terminal PRs** have no outstanding dependency arrows (their dependencies are complete or they have none). Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**.

| PR | Title | Depth from your PRs | Status |
|---|---|---|---|
| [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) | FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity | 0 | awaiting-reviewer |
| [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) | Pseudoline arrangements and oriented matroids | 0 | no status label |
| [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) | GrothendieckUniverses: roadmap | 0 | no status label |
| [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) | LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories | 0 | awaiting-reviewer |
| [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227) | Homotopy foundations for algebraic K-theory | 1 | ai-approved |
| [#1901](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901) | HigherToposTheory: roadmap for HTT and HA chapter 1 (draft) | 1 | no status label · draft |
| [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) | Diamonds and v-stacks | 2 | ai-approved |
| [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) | AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system | 2 | ai-approved |
| [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) | Roadmap: smooth representations of local groups (depends on #785) | 2 | ai-approved |
| [#1314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314) | Roadmap: Habiro cyclotomic completions | 3 | ai-approved · awaiting-author |
| [#717](https://github.com/TauCetiProject/TauCetiRoadmap/pull/717) | Add a roadmap for certified permutation-group computation | — | no status label |
| [#617](https://github.com/TauCetiProject/TauCetiRoadmap/pull/617) | fix(LocalFieldsRamification): supply Hasse–Arf arithmetic and complete graded norms | — | awaiting-reviewer |


## My open PRs

Your 20 open PRs, with dependency-tree depth and age in whole days as of 2026-11-11 UTC. Depth is the maximum path length through unmerged dependencies, as defined below.

| PR | Title | Depth | Age (days) | Status |
|---|---|---:|---:|---|
| [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) | Roadmap: ThetaInvariantsOfEuclideanLattices | 22 | 2 | ai-approved |
| [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) | CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras | 31 | 2 | ai-approved |
| [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) | HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R) | 7 | 2 | ai-approved |
| [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) | ClassifyingTopoi: classifying topoi of geometric theories | 16 | 3 | awaiting-reviewer |
| [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) | QuadraticFormsOverABase: quadratic forms over a base without dividing by 2 — half-discriminant, smooth forms, O(q), quadratic algebras, binary discriminants | 34 | 4 | ai-approved |
| [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) | FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity | 0 | 4 | awaiting-reviewer |
| [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) | TotallyDistributiveTopoi: topoi with the infinitary exactness of sets — products of epimorphisms, products over coproducts, essential subtopoi of presheaf topoi | 16 | 4 | ai-approved |
| [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) | LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories | 0 | 4 | ai-approved |
| [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) | GrothendieckUniverses: roadmap | 0 | 10 | awaiting-reviewer |
| [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) | LocallyConvexDuality: roadmap | 18 | 10 | ai-approved |
| [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) | PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions | 8 | 13 | ai-approved |
| [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) | Pseudoline arrangements and oriented matroids | 0 | 17 | awaiting-reviewer |
| [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) | GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base | 12 | 17 | ai-approved |
| [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) | HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups | 2 | 17 | ai-approved |
| [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) | GrothendieckTopoi: Grothendieck topoi, geometric morphisms, subtopoi and localic topoi | 15 | 17 | ai-approved |
| [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) | StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology | 20 | 17 | ai-approved |
| [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) | LefschetzStructures: Lefschetz structures and algebraic operators on cohomology | 17 | 25 | ai-approved |
| [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) | GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models | 1 | 25 | ai-approved |
| [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) | EllipticPeriods: elliptic functions, periods and complex multiplication | 14 | 25 | ai-approved |
| [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) | GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group | 11 | 25 | no status label |



## Reproduce or update this analysis

Copy this prompt into an agent with GitHub access:

```text
Reproduce or refresh the open-PR dependency analysis in the TauCetiRoadmap wiki.

Source repository: TauCetiProject/TauCetiRoadmap.
Wiki repository: mycaule/TauCetiRoadmap (its GitHub wiki).
Find the current user's open pull requests in the source repository; do not assume the old PR list is still current.

For each PR, inspect its description for explicit dependency declarations, including dependency checklists and clear prose stating that another PR is required or must merge first. Do not treat arbitrary PR-number mentions as dependencies. Follow dependencies recursively until no further declared dependencies remain. Do not include merged PRs as nodes or follow through them in the displayed graphs. Refresh each PR's state and labels from GitHub.

Update the wiki's open-PR list and dependency analysis:
- Keep a review-first table near the top listing open PRs with no outstanding dependencies, with clickable PR links, title, status, and dependency depth from the user's PRs. Sort by ascending depth.
- Give `ai-approved` precedence over `awaiting-reviewer`; include other relevant states such as `awaiting-author` and draft status.
- Make one compact left-to-right Mermaid graph per user's PR, with that PR as the root at far left. Exclude merged PRs from graph nodes and paths. Follow at most four dependency levels. To keep graphs readable, show at most two next unmerged dependencies at each PR, prioritizing reviewer-needed dependencies. Use `... (+N more)` when direct unmerged dependencies are omitted and `... (more levels)` when unmerged traversal continues beyond level four.
- Keep the full PR number, title, status, and age visible in every graph node. Make only the PR number (`#1234`) clickable by embedding its link in the node label; do not use a Mermaid `click` directive, which makes the whole node clickable. Keep the title, status, and age unlinked. Use dashed arrows for dependencies marked complete; solid arrows for outstanding dependencies.
- Include the age of every PR node in whole elapsed days since its GitHub `created_at` timestamp, and state the UTC as-of date on the graph pages. Color nodes by age: green for 0–7 days, yellow for 8–14 days, orange for 15–21 days, and red for 22 days or older; apply the same age color regardless of PR status.
- When generating a recursive graph, keep the Mermaid node ID returned for each child and use it as the edge endpoint; never emit placeholder or undefined endpoints such as `None`. Validate that every edge connects two declared node IDs and every PR node has its clickable link.
- Calculate terminal-table depth as the minimum number of dependency edges from any user's PR root to that terminal PR, using only paths with no merged PRs; a root has depth 0, and use `—` if no such path exists. Sort reachable terminals by ascending depth and place unreachable terminals last.
- Calculate each root's tree depth as the maximum number of edges on any directed, non-repeating path from that root through unmerged PRs in the full dependency graph (root depth 0). Detect cycles and stop a path before revisiting a PR. Do not calculate this from the two-child or four-level display-truncated diagram. Sort root graphs by ascending tree depth and organize them into wiki pages with clear navigation.
- Preserve the graph direction (PR → dependency), explain the depth and ellipsis conventions, and check that all generated Mermaid diagrams render on GitHub. Keep the main page concise: review-first table, graph links, and this reproduction prompt.

Refresh counts and labels rather than copying stale values from this page. Publish the updated wiki pages.
```

## Individual dependency graphs

The individual graphs are ordered by ascending tree depth: the maximum number of dependency edges on a non-repeating path from that root through unmerged PRs in the full dependency graph. Each diagram displays at most four levels and excludes merged PRs; the displayed depth is calculated before applying the diagram's level and child-count limits. For example, [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) has depth 7 because a longest path is [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) → [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) → [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) → [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) → [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) → [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) → [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) → [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820), which contains seven edges. This path is not fully visible in #2036's compact diagram because that diagram limits the displayed depth and number of children.

- [Graphs for #1523 (depth 0), #1783 (depth 0), #1926 (depth 0), #1929 (depth 0), #1060 (depth 1)](Open-PR-Dependency-Graph-Part-1)
- [Graphs for #1521 (depth 2), #2036 (depth 7), #1747 (depth 8), #1058 (depth 11), #1522 (depth 12)](Open-PR-Dependency-Graph-Part-2)
- [Graphs for #1059 (depth 14), #1520 (depth 15), #1927 (depth 16), #1997 (depth 16), #1061 (depth 17)](Open-PR-Dependency-Graph-Part-3)
- [Graphs for #1782 (depth 18), #1519 (depth 20), #2038 (depth 22), #2037 (depth 31), #1930 (depth 34)](Open-PR-Dependency-Graph-Part-4)
