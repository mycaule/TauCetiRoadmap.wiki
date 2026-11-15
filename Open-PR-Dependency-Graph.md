# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **20 open terminal PRs** in the dependency analysis have no outstanding dependency arrows (their dependencies are complete or they have none). Rows in **bold** are your PRs. Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**. As of 2026-11-15 UTC.

| PR | Title | Depth from your PRs | Status | Owner |
|---|---|---:|---|---|
| **[#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058)** | **GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group** | **0** | **no status label** | **You** |
| **[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)** | **GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models** | **0** | **no status label** | **You** |
| **[#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)** | **Pseudoline arrangements and oriented matroids** | **0** | **no status label** | **You** |
| **[#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747)** | **PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)** | **GrothendieckUniverses: roadmap** | **0** | **ai-approved** | **You** |
| **[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)** | **LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories** | **0** | **no status label** | **You** |
| **[#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)** | **FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity** | **0** | **no status label** | **You** |
| **[#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997)** | **ClassifyingTopoi: classifying topoi of geometric theories** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295)** | **ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem** | **0** | **ai-approved · awaiting-dependencies** | **You** |
| **[#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)** | **SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms** | **0** | **ai-approved · awaiting-dependencies** | **You** |
| **[#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298)** | **RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types** | **0** | **ai-approved · awaiting-dependencies** | **You** |
| **[#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337)** | **ToposTheoreticBridges: Morita equivalence of small categories, invariants of presheaf topoi, bridges between sites and between theories** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339)** | **RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem** | **0** | **no status label · awaiting-dependencies** | **You** |
| **[#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)** | **StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems** | **0** | **no status label** | **You** |
| [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) | GeneralAlgebraicKTheory: general algebraic K-theory | 1 | ai-approved |  |
| [#1495](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495) | SieveMethodsAndPrimePatterns: roadmap | 1 | ai-approved |  |
| [#1421](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421) | ProbabilisticAndMetricNumberTheory: roadmap | 2 | ai-approved |  |
| [#1689](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689) | Roadmap: integral Hecke algebras and Galois determinants | 2 | ai-approved |  |
| [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816) | Perfectoid towers: finite quotients, closed perfectoid loci and continuous torsor descent | 3 | ai-approved |  |
| [#1314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314) | Roadmap: Habiro cyclotomic completions | 3 | ai-approved |  |

## TODO: points for the human reviewers

The latest AI review of each of your open PRs ends with a « For the human reviewers » section: points the automated review could not settle (sources it could not read, licences, unpublished or preprint sources, ownership overlaps, choices of scope). This list collects them: **30 points in 15 PRs**, from the reviews as of 15 November 2026. Tick a point once a human reviewer has looked at it; each PR links to the review the points come from.

### [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058#issuecomment-6887680240).

- [x] README:605–606 cites Grothendieck's unpublished working notes (Montpellier archive, folder 145, p. 35, grothendieck.umontpellier.fr) for a remark in 4.3. No target rests on them. *Done: the citation was removed in 4de95756.*
- [ ] Not tested this round: wording and arrangement were compared on changed passages only, and there were none. Schneps 1997 holds the largest share of locators (17 README lines) and was not reopened.

### [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060#issuecomment-6887723483).

- [ ] Licence: `README.md:634–676` describes and cites the Apache-2.0 Lean development github.com/openai/math `lean/OAI/CategoryTheory/Globular/` (`Table n`, `GlobularTheory`, `IsCoherator`). This round did not fetch it, so `Suggested.lean`'s declarations were not compared with it.
- [ ] Scope: the Research context section (`README.md:599–676`) rests partly on unrefereed preprints (OpenAI, 24 September 2026; Henry arXiv:1609.04622 and arXiv:1807.02627). `README.md:601` says nothing there is a target. The headline source, Ara 2013 (J. Pure Appl. Algebra), is refereed.

### [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521#issuecomment-6888059367).

- [ ] Licence: `bhk1983`, `brownspencer1976` and `joyalstreet1993` are recorded as `uncertified` in the manifest (paywalled). The README cites them by locator only, and no text was compared with them.

### [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) GroupSchemesOverABase: multiplicative type, ranks, flag Picard groups and the Steinberg map over a base

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522#issuecomment-6889478853).

- [ ] **Ownership.** #1840 PurityForFlatCohomology (160e354) lines 211–217 says diagonalizable groups, multiplicative type and tori over an arbitrary base are "owned here" (§§7.12a–7.12e); this README lines 41–48 owns the same. The edit is in #1840.
- [ ] **Ownership.** #1017 HeightsRationalPointsAndObstructions (3dc9d71) §3.8e, line 1560, proves the Picard groups of a split reductive group over a field itself; 6.2 here (line 1207) owns them. The edit is in #1017.

### [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) Pseudoline arrangements and oriented matroids

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523#issuecomment-6887829431).

- [x] **Licence.** README References lines 1790–1793 cite Grothendieck's unpublished manuscript (Montpellier fonds, folder 80, an image-only institutional scan) for 3.8 (b) and 3.8 (c). It is an unpublished source. *Done: the citation was removed in 17f1025b.*
- [ ] **Not tested.** No passage was compared with a source this round. BLSWZ (20 mentions) is paywalled, and neither this review nor the previous one compared its wording.

### [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747#issuecomment-6888581499).

- [ ] Licence: Fürnsinn–Pannier, arXiv:2510.00892, is a preprint; `TauCetiRoadmap/PCurvature/README.md` lines 603 and 664–666 cite its Theorems for Kronecker's theorem and the effective form of Honda's theorem, beside published sources.
- [x] Scope: `TauCetiRoadmap/PCurvature/README.md` lines 744–748 cite Grothendieck's unpublished notes (Montpellier fonds, folder 93) in *Research context* only; no target rests on them. *Done: the citation was removed in 85511397.*

### [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) GrothendieckUniverses: roadmap

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783#issuecomment-6887823802).

- [x] **Licence.** README lines 324–328 and 385–390 cite four unpublished Bourbaki typescripts (Archives Henri Poincaré, rédactions n° 301, 307, 307 bis, 453) for historical context. No target or locator rests on them. *Done: the citation was removed in 3b04c379.*

### [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926#issuecomment-6887908380).

- [ ] Not tested: Adámek–Rosický 1994 (paywalled, unread) carries 22 of 106 locator tokens, the second-largest share after Kelly's 40. Its theorem numbers in 1.1–1.5, 2.1, 3.2 and 3.5 rest on the author's citation, and the description asks a reader of the book to check them.

### [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929#issuecomment-6887950460).

- [ ] Scope: no published source states `not_isEffectiveEquivalenceRelation_raicuArtin` or `raicuCocycle_not_mem_differenceIdeal` (README 3.2–3.3). README lines 476–478 call the example this roadmap's own and say it answers FGA III's question (fga3 lines 156–164). The proof is an unpublished rank computation, reproduced here at 173 primes.
- [ ] Priority: kollar2012 lines 143–144 call Venken 1971 and Philippe 1973 closely related. Branch commit c2992349 described Venken 1971, Corollaire 3.1, as a non-effective relation on a 33-dimensional local artinian algebra; 7a81d5f3 dropped it as unchecked. Venken was not read.
- [ ] README lines 799–803 report an unpublished exhaustive search. It was reproduced here only for `k[x]/(x³)` and `k[x,y]/m²` over `𝔽₂` and `𝔽₃`, and for `𝔽₂[x]/(x⁴)`.

### [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) ClassifyingTopoi: classifying topoi of geometric theories

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997#issuecomment-6887678278).

- [ ] **Not tested.** Elephant has 15 of the README's 61 locators (tied largest) and Mac Lane–Moerdijk has 11. Neither text could be read, so the wording of 1.1–1.5, 2.1–2.3 and 3.2–3.4 was not compared with them.
- [ ] **Scope.** The converse of 2.5 and 3.6 (a) are now stated only in the universe `max u₁ u₂ u`. Whether to plan the general statement, definability on every classifying site in every universe, is a choice of scope.

### [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) HomologicalStabilityOfGeneralLinearGroups: homological stability for GL_n(R)

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036#issuecomment-6888559768).

- [ ] Two passages rest on computations that the README labels "own computation", with no published source: - lines 664–672: `H¹(GL_n(𝔽₂); 𝔽₂ⁿ)` for `n ≤ 5`; - lines 724–728: `H_m(GL_n(ℤ/9); ℤ)` for `m ≤ 2`.

### [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem

From the [review of 2026-11-14](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295#issuecomment-6871798640).

- [ ] **Licence.** Quillen1976 lines 22–27: the GDZ scan carries terms restricting reproduction; the README and this report give locators and restatements only.
- [ ] **Licence.** `TauCetiRoadmap/ProjectiveModulesOverPolynomialRings/README.md:770-772` cites an unpublished preprint (Schäppi, arXiv:2311.04104v1) for a claimed counterexample in Research context; no target depends on it.
- [ ] **Scope.** `TauCetiRoadmap/ProjectiveModulesOverPolynomialRings/README.md:168-177`: target 4.4 depends on RelativeFarguesFontaine §6.5 (Beauville–Laszlo), a roadmap still in a pull request, for a gluing over two comaximal localisations.

### [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes

From the [review of 2026-11-14](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296#issuecomment-6871414272).

- [ ] **Not tested.** `quillen1978` has the largest share of locators (13 of 39); its text and table of contents remain unavailable, so wording and arrangement were not compared with it.
- [ ] **Licence.** `mccord1966` and, in the previous review, `barmak2011` were read on a third party's University of Edinburgh page, rather than an author or publisher page; redistribution permission remains unverified.
- [ ] **Licence.** `diaz_ramos2023` (arXiv:2303.15613) is an unpublished preprint; `TauCetiRoadmap/PosetHomotopyAndSubgroupComplexes/README.md:940` labels it as such and no target rests on it.

### [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297#issuecomment-6887623007).

- [ ] **Not tested.** BGV1992 (18 locators) and Quillen1988 could not be read: README.md:820–825's Theorem 9.2, Corollary 9.6, Theorem 9.7, their pages and the estimate attributed to Theorem 9.2 are unchecked against the text.
- [ ] **Licence.** The description lists Berline–Getzler–Vergne Ch. 9 under “Read in open copies”, as “page images of a printed copy”; `packages/SuperconnectionsAndMathaiQuillenForms/sources.toml` records BGV1992 as uncertified; the origin of the images is not stated.
- [ ] **Licence.** README.md cites Knuth (arXiv:math/9503234) and Harvey–Lawson (arXiv:math/9407216); `packages/SuperconnectionsAndMathaiQuillenForms/sources.toml` has no entry for either.

### [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298) RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298#issuecomment-6888714812).

- [ ] **Not tested.** FHT2001 and DGMS1975 are uncertified, and Quillen 1969 and Bousfield–Gugenheim 1976 have no open text here. The comparisons for Layers 5–7 used only Hess2007, Morgan1978, Sullivan1977 and the Félix–Halperin survey.
- [ ] **Licence.** Earlier reviews found no public formalisation like `Suggested.lean` among the pinned libraries or open roadmaps; nothing outside them was searched. No Lean declaration has changed since.

Reviews whose « For the human reviewers » section raises nothing: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059), [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520), [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337), [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339).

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

For example, [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) has depth 34: its longest chain of unmerged dependencies runs through 35 PRs, from #1930 to [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816). The compact diagram shows only its first four levels.

<details><summary>The full chain</summary>

[#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) → [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) → [#1474](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474) → [#2284](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2284) → [#1487](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1487) → [#1406](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1406) → [#1018](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018) → [#1020](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020) → [#1007](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007) → [#1006](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006) → [#1235](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235) → [#1230](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230) → [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) → [#1205](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205) → [#1062](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062) → [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) → [#1504](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504) → [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) → [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) → [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) → [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) → [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) → [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) → [#1225](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225) → [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) → [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) → [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) → [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) → [#849](https://github.com/TauCetiProject/TauCetiRoadmap/pull/849) → [#848](https://github.com/TauCetiProject/TauCetiRoadmap/pull/848) → [#853](https://github.com/TauCetiProject/TauCetiRoadmap/pull/853) → [#857](https://github.com/TauCetiProject/TauCetiRoadmap/pull/857) → [#868](https://github.com/TauCetiProject/TauCetiRoadmap/pull/868) → [#940](https://github.com/TauCetiProject/TauCetiRoadmap/pull/940) → [#816](https://github.com/TauCetiProject/TauCetiRoadmap/pull/816)

</details>

| Page | PRs (depth) |
|---|---|
| [Part 1](Open-PR-Dependency-Graph-Part-1) | [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) (depth 0), [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) (depth 0), [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) (depth 0), [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) (depth 0), [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) (depth 0) |
| [Part 2](Open-PR-Dependency-Graph-Part-2) | [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) (depth 0), [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) (depth 0), [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) (depth 0), [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) (depth 0), [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) (depth 0) |
| [Part 3](Open-PR-Dependency-Graph-Part-3) | [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298) (depth 0), [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) (depth 0), [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) (depth 0), [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346) (depth 0), [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) (depth 1) |
| [Part 4](Open-PR-Dependency-Graph-Part-4) | [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) (depth 6), [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) (depth 11), [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) (depth 13), [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) (depth 14), [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) (depth 15) |
| [Part 5](Open-PR-Dependency-Graph-Part-5) | [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) (depth 16), [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) (depth 17), [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) (depth 19), [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) (depth 21), [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) (depth 24) |
| [Part 6](Open-PR-Dependency-Graph-Part-6) | [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) (depth 30), [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) (depth 34) |
