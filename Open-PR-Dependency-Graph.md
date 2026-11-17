# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **24 open terminal PRs** in the dependency analysis have no outstanding dependency arrows (their dependencies are complete or they have none). Rows in **bold** are your PRs. Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**. As of 2026-11-17 UTC.

| PR | Title | Depth from your PRs | Status | Owner |
|---|---|---:|---|---|
| **[#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058)** | **GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group** | **0** | **ai-approved** | **You** |
| **[#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059)** | **EllipticPeriods: elliptic functions, periods and complex multiplication** | **0** | **no status label** | **You** |
| **[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)** | **GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models** | **0** | **ai-approved** | **You** |
| **[#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520)** | **GrothendieckTopoi: Grothendieck topoi** | **0** | **no status label** | **You** |
| **[#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522)** | **GroupSchemesOverABase: group schemes over a base** | **0** | **ai-approved** | **You** |
| **[#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)** | **Pseudoline arrangements and oriented matroids** | **0** | **ai-approved** | **You** |
| **[#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)** | **GrothendieckUniverses: Grothendieck universes, the inaccessible stages V_κ and the universe axiom** | **0** | **ai-approved** | **You** |
| **[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)** | **LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories** | **0** | **ai-approved** | **You** |
| **[#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)** | **FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity** | **0** | **ai-approved** | **You** |
| **[#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)** | **SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms** | **0** | **ai-approved** | **You** |
| **[#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339)** | **RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem** | **0** | **ai-approved** | **You** |
| **[#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)** | **StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems** | **0** | **ai-approved** | **You** |
| [#1158](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158) | Spectral manifolds: reconstruction, real structures and products | 1 | ai-approved · awaiting-dependencies |  |
| [#2465](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2465) | FunctorOfPoints: affine test sites and scheme comparisons | 1 | awaiting-author |  |
| [#1044](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044) | Integral A_inf cohomology and Breuil–Kisin–Fargues structures | 2 | ai-approved |  |
| [#1232](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1232) | Relative Jacobians and integral models of curves | 2 | ai-approved |  |
| [#1266](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266) | Roadmap: hermitian K-theory of Poincaré categories | 2 | ai-approved |  |
| [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132) | FourierDeligneTransform: roadmap | 2 | ai-approved |  |
| [#2258](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2258) | LocalFieldsRamificationPartII: roadmap | 2 | ai-approved |  |
| [#869](https://github.com/TauCetiProject/TauCetiRoadmap/pull/869) | Selmer groups, Selmer complexes and Iwasawa cohomology | 3 | ai-approved |  |
| [#927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/927) | Roadmap: six operations and duality for diamonds | 3 | ai-approved |  |
| [#1154](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1154) | InductionRestrictionPartII: fixed fibers, parity obstructions and reduced multipliers | 3 | ai-approved |  |
| [#870](https://github.com/TauCetiProject/TauCetiRoadmap/pull/870) | Néron models and semistable abelian varieties, part II: genus-one fibrations and rational elliptic surfaces | 4 | ai-approved |  |
| [#1545](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1545) | EllipticLegendreCharacterInterfaces: roadmap | 4 | ai-approved |  |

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

For example, [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) has depth 21: its longest chain of unmerged dependencies runs through 22 PRs, from #1930 to [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132). The compact diagram shows only its first four levels.

<details><summary>The full chain</summary>

[#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) → [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) → [#1474](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474) → [#2284](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2284) → [#1487](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1487) → [#1406](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1406) → [#1018](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018) → [#1020](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020) → [#1007](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007) → [#1006](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006) → [#1235](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235) → [#1230](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230) → [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) → [#1205](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205) → [#1062](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062) → [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) → [#1504](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504) → [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) → [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) → [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) → [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) → [#2132](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2132)

</details>

| Page | PRs (depth) |
|---|---|
| [Part 1](Open-PR-Dependency-Graph-Part-1) | [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) (depth 0), [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) (depth 0), [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) (depth 0), [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) (depth 0), [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) (depth 0) |
| [Part 2](Open-PR-Dependency-Graph-Part-2) | [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) (depth 0), [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) (depth 0), [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) (depth 0), [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) (depth 0), [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) (depth 0) |
| [Part 3](Open-PR-Dependency-Graph-Part-3) | [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) (depth 0), [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346) (depth 0), [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) (depth 1), [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) (depth 1), [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) (depth 1) |
| [Part 4](Open-PR-Dependency-Graph-Part-4) | [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) (depth 1), [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) (depth 2), [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) (depth 3), [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) (depth 6), [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) (depth 7) |
| [Part 5](Open-PR-Dependency-Graph-Part-5) | [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) (depth 8), [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) (depth 11), [#2467](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2467) (depth 15), [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) (depth 17), [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) (depth 21) |
