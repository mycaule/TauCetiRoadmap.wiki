# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **16 open terminal PRs** in the dependency analysis have no outstanding dependency arrows (their dependencies are complete or they have none). Rows in **bold** are your PRs. Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**.

| PR | Title | Depth from your PRs | Status | Owner |
|---|---|---:|---|---|
| **[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)** | **GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models** | **0** | **ai-approved** | **You** |
| **[#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)** | **Pseudoline arrangements and oriented matroids** | **0** | **ai-approved** | **You** |
| **[#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)** | **GrothendieckUniverses: roadmap** | **0** | **ai-approved** | **You** |
| **[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)** | **LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories** | **0** | **ai-approved** | **You** |
| **[#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)** | **FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity** | **0** | **ai-approved** | **You** |
| **[#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296)** | **PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)** | **SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298)** | **RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types** | **0** | **no status label · awaiting-dependencies** | **You** |
| [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) | GeneralAlgebraicKTheory: general algebraic K-theory | 1 | ai-approved |  |
| [#1495](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495) | SieveMethodsAndPrimePatterns: roadmap | 1 | ai-approved |  |
| [#1421](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421) | ProbabilisticAndMetricNumberTheory: roadmap | 2 | ai-approved |  |
| [#1689](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689) | Roadmap: integral Hecke algebras and Galois determinants | 2 | ai-approved |  |
| [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) | Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent | 3 | ai-approved |  |
| [#1314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314) | Roadmap: Habiro cyclotomic completions | 3 | ai-approved |  |
| [#617](https://github.com/TauCetiProject/TauCetiRoadmap/pull/617) | fix(LocalFieldsRamification): supply Hasse–Arf arithmetic and complete graded norms | 4 | awaiting-reviewer |  |
| [#717](https://github.com/TauCetiProject/TauCetiRoadmap/pull/717) | Add a roadmap for certified permutation-group computation | — | no status label |  |

## Reproduce or update this analysis

Copy this prompt into an agent with GitHub access:

```text
Reproduce or refresh the open-PR dependency analysis in the TauCetiRoadmap wiki.

Source repository: TauCetiProject/TauCetiRoadmap.
Wiki repository: mycaule/TauCetiRoadmap (its GitHub wiki).
Find the current user's open pull requests in the source repository; do not assume the old PR list is still current.

For each PR, inspect its description for explicit dependency declarations, including dependency checklists and clear prose stating that another PR is required or must merge first. Treat a current `<!-- depends-on -->` checklist as authoritative for direct dependencies and preserve checked versus unchecked state. Do not treat arbitrary PR-number mentions as dependencies. Follow dependencies recursively until no further declared dependencies remain. Do not include merged PRs as nodes or follow through them in the displayed graphs. Refresh each PR's state and labels from GitHub.

Update the wiki's open-PR list and dependency analysis:
- Keep a review-first table near the top listing every open terminal PR in the dependency analysis, with clickable PR links, title, status, ownership, and dependency depth from the user's PRs. Sort by ascending depth and visually highlight PRs authored by the current user.
- Give `ai-approved` precedence over `awaiting-reviewer`; include other relevant states such as `awaiting-author`, `awaiting-dependencies`, and draft status.
- Make one compact left-to-right Mermaid graph per user's PR, with that PR as the root at far left. Exclude merged PRs from graph nodes and paths. Follow at most four dependency levels. To keep graphs readable, show at most two next unmerged dependencies at each PR, prioritizing reviewer-needed dependencies. Use `... (+N more)` when direct unmerged dependencies are omitted and `... (more levels)` when unmerged traversal continues beyond level four.
- Keep the full PR number, title, status, and age visible in every graph node. GitHub does not render Markdown links inside Mermaid labels, so use plain PR numbers in nodes and add a compact `PR links:` line immediately after each diagram, with one Markdown link around only each distinct PR number (`[#1234](URL)`). Do not put URLs in Mermaid labels or use a Mermaid `click` directive, which makes the whole node clickable. Use dashed arrows for dependencies marked complete; solid arrows for outstanding dependencies.
- Include the age of every PR node in whole elapsed days since its GitHub `created_at` timestamp, and state the UTC as-of date on the graph pages. Refresh ages, labels, and node colors from current GitHub data whenever updating the analysis. Color nodes by age: green for 0–7 days, yellow for 8–14 days, orange for 15–21 days, and red for 22 days or older; apply the same age color regardless of PR status.
- When generating a recursive graph, keep the Mermaid node ID returned for each child and use it as the edge endpoint; never emit placeholder or undefined endpoints such as `None`. Validate that every edge connects two declared node IDs, every PR node shows its number/title/status/age, and each distinct PR in a diagram has a matching link in its adjacent `PR links:` line.
- Calculate terminal-table depth as the minimum number of dependency edges from any user's PR root to that terminal PR, using only paths with no merged PRs; a root has depth 0, and use `—` if no such path exists. Sort reachable terminals by ascending depth and place unreachable terminals last.
- Calculate each root's tree depth as the maximum number of edges on any directed, non-repeating path from that root through unmerged PRs in the full dependency graph (root depth 0). Detect cycles and stop a path before revisiting a PR. Do not calculate this from the two-child or four-level display-truncated diagram. Sort root graphs by ascending tree depth and organize them into wiki pages with clear navigation.
- Preserve the graph direction (PR → dependency), explain the depth and ellipsis conventions, and check that all generated Mermaid diagrams render on GitHub. Keep the main page concise: review-first table, graph links, and this reproduction prompt.

Refresh counts and labels rather than copying stale values from this page. Publish the updated wiki pages.
```

## Individual dependency graphs

The individual graphs are ordered by ascending tree depth: the maximum number of edges on a non-repeating path from that root through unmerged PRs in the full dependency graph. Each diagram displays at most four levels and excludes merged PRs; displayed depth is calculated before applying the diagram limits. For example, [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) has depth 6 along the path [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) → [#1229](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229) → [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) → [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) → [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) → [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) → [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816). This path is not fully visible in #2036’s compact diagram because it limits the number of children per node.

- [Graphs for #1060 (depth 0), #1523 (depth 0), #1783 (depth 0), #1926 (depth 0), #1929 (depth 0)](Open-PR-Dependency-Graph-Part-1)
- [Graphs for #2296 (depth 0), #2297 (depth 0), #2298 (depth 0), #1521 (depth 1), #2036 (depth 6)](Open-PR-Dependency-Graph-Part-2)
- [Graphs for #1747 (depth 7), #1058 (depth 10), #1522 (depth 11), #1059 (depth 13), #1520 (depth 14)](Open-PR-Dependency-Graph-Part-3)
- [Graphs for #1927 (depth 15), #1997 (depth 15), #1061 (depth 16), #1782 (depth 17), #1519 (depth 19)](Open-PR-Dependency-Graph-Part-4)
- [Graphs for #2295 (depth 20), #2038 (depth 21), #2037 (depth 30), #1930 (depth 34)](Open-PR-Dependency-Graph-Part-5)
