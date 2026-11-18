# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **28 open terminal PRs** in the dependency analysis have no outstanding dependency arrows (their dependencies are complete or they have none). Rows in **bold** are your PRs. Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**. As of 2026-11-18 UTC.

| PR | Title | Depth from your PRs | Status | Owner |
|---|---|---:|---|---|
| **[#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058)** | **GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group** | **0** | **ai-approved** | **You** |
| **[#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059)** | **EllipticPeriods: elliptic functions, periods and complex multiplication** | **0** | **no status label** | **You** |
| **[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)** | **GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models** | **0** | **ai-approved** | **You** |
| **[#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061)** | **LefschetzStructures: Lefschetz structures and algebraic operators on cohomology** | **0** | **ai-approved** | **You** |
| **[#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519)** | **StratifiedSpacesAndTameTopology: stratified spaces, tubular data and tame topology** | **0** | **ai-approved** | **You** |
| **[#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)** | **GrothendieckTopoi: Grothendieck topoi** | **0** | **no status label** | **You** |
| **[#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)** | **Pseudoline arrangements and oriented matroids** | **0** | **ai-approved** | **You** |
| **[#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782)** | **LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces** | **0** | **ai-approved** | **You** |
| **[#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)** | **GrothendieckUniverses: Grothendieck universes, the inaccessible stages V_κ and the universe axiom** | **0** | **ai-approved** | **You** |
| **[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)** | **LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories** | **0** | **ai-approved** | **You** |
| **[#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)** | **FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity** | **0** | **ai-approved** | **You** |
| **[#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038)** | **ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices** | **0** | **ai-approved** | **You** |
| **[#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295)** | **ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem** | **0** | **ai-approved** | **You** |
| **[#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)** | **SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms** | **0** | **ai-approved** | **You** |
| **[#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339)** | **RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem** | **0** | **ai-approved** | **You** |
| **[#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)** | **StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems** | **0** | **ai-approved** | **You** |
| **[#2475](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2475)** | **Roadmap: cubic Szegő equation** | **0** | **no status label** | **You** |
| [#1691](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691) | GeometryOfNumbersAndQuadraticArithmeticPartII: roadmap | 1 | ai-approved |  |
| [#1834](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1834) | QuadraticFormInvariantsPartII: roadmap | 1 | ai-approved |  |
| [#2465](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2465) | FunctorOfPoints: affine test sites and scheme comparisons | 1 | awaiting-author |  |
| [#1065](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065) | Prismatic cohomology, Part II: Nygaard filtration, absolute prisms and q-de Rham theory | 2 | ai-approved |  |
| [#1063](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063) | Metaplectic groups, Weil representations and automorphic theta kernels | 3 | ai-approved |  |
| [#1172](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172) | ArithmeticStatisticsPartIV: finite groups, matrix laws and moment tools | 3 | ai-approved |  |
| [#1173](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1173) | ArithmeticStatisticsPartII: integral orbit dictionaries | 3 | ai-approved |  |
| [#1208](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208) | WeilConjectures: Weil conjectures and cohomological zeta functions | 3 | ai-approved |  |
| [#1005](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005) | Roadmap: Hilbert modular varieties and quaternionic Shimura curves | 4 | ai-approved |  |
| [#1430](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430) | K3BlochGroups: roadmap | 4 | ai-approved |  |
| [#1432](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1432) | K2SymbolsBrauerPartII: roadmap | 4 | ai-approved |  |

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
- Keep a « TODO: points for the human reviewers » section after that table: for each of the user's open PRs, the bullets of the « For the human reviewers » section of its latest AI review, as unticked checkboxes, with a link to that review; list the PRs whose section raises nothing on one line.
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

The individual graphs are ordered by ascending tree depth: the maximum number of edges on a non-repeating path from that root through unmerged PRs in the full dependency graph. Each diagram displays at most four levels and excludes merged PRs; displayed depth is calculated before applying the diagram limits.

For example, [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) has depth 15: its longest chain of unmerged dependencies runs through 16 PRs, from #1930 to [#1065](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065). The compact diagram shows only its first four levels.

<details><summary>The full chain</summary>

[#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) → [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) → [#1474](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474) → [#2284](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2284) → [#1487](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1487) → [#1406](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1406) → [#1018](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018) → [#1020](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020) → [#1007](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007) → [#1006](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006) → [#1235](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235) → [#1230](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230) → [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) → [#1205](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205) → [#1070](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070) → [#1065](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065)

</details>

| Page | PRs (depth) |
|---|---|
| [Part 1](Open-PR-Dependency-Graph-Part-1) | [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) (depth 0), [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) (depth 0), [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) (depth 0), [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) (depth 0), [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) (depth 0) |
| [Part 2](Open-PR-Dependency-Graph-Part-2) | [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) (depth 0), [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) (depth 0), [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) (depth 0), [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) (depth 0), [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) (depth 0) |
| [Part 3](Open-PR-Dependency-Graph-Part-3) | [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) (depth 0), [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) (depth 0), [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) (depth 0), [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) (depth 0), [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) (depth 0) |
| [Part 4](Open-PR-Dependency-Graph-Part-4) | [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346) (depth 0), [#2475](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2475) (depth 0), [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) (depth 1), [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) (depth 1), [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) (depth 1) |
| [Part 5](Open-PR-Dependency-Graph-Part-5) | [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) (depth 2), [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) (depth 5), [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) (depth 9), [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) (depth 9), [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) (depth 15) |
