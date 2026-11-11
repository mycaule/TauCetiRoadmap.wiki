# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **12 open terminal PRs** have no outstanding dependency arrows (their dependencies are complete or they have none). They are sorted by ascending dependency depth from your PRs; status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**.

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
| [#717](https://github.com/TauCetiProject/TauCetiRoadmap/pull/717) | Add a roadmap for certified permutation-group computation | 4 | no status label |
| [#617](https://github.com/TauCetiProject/TauCetiRoadmap/pull/617) | fix(LocalFieldsRamification): supply Hasse–Arf arithmetic and complete graded norms | 5 | awaiting-reviewer |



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
- Make every PR node clickable and link it to its source pull request. Use dashed arrows for dependencies marked complete; solid arrows for outstanding dependencies.
- When generating a recursive graph, keep the Mermaid node ID returned for each child and use it as the edge endpoint; never emit placeholder or undefined endpoints such as `None`. Validate that every edge connects two declared node IDs and every PR node has its clickable link.
- Sort the individual root graphs by ascending tree depth (maximum shortest-path distance from that root in the full dependency graph), and organize them into wiki pages with clear navigation. Keep the main page concise: review-first table, graph links, and this reproduction prompt.
- Preserve the graph direction (PR → dependency), explain the depth and ellipsis conventions, and check that all generated Mermaid diagrams render on GitHub.

Refresh counts and labels rather than copying stale values from this page. Publish the updated wiki pages.
```

## Individual dependency graphs

The individual graphs are ordered by ascending dependency depth (farthest reachable dependency in hops). Each diagram displays at most four levels, excludes merged PRs, and is ordered by full dependency-tree depth.

- [Graphs for #1523 (depth 0), #1783 (depth 0), #1926 (depth 0), #1929 (depth 0), #1060 (depth 4)](Open-PR-Dependency-Graph-Part-1)
- [Graphs for #1521 (depth 4), #1747 (depth 7), #1930 (depth 7), #2037 (depth 7), #1520 (depth 8)](Open-PR-Dependency-Graph-Part-2)
- [Graphs for #1522 (depth 8), #1782 (depth 8), #1058 (depth 9), #1059 (depth 9), #1061 (depth 9)](Open-PR-Dependency-Graph-Part-3)
- [Graphs for #1519 (depth 9), #1927 (depth 9), #1997 (depth 9), #2036 (depth 9), #2038 (depth 9)](Open-PR-Dependency-Graph-Part-4)
