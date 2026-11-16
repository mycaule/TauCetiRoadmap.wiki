# Open PR dependency graph

The dependency diagrams are split into individual, compact graphs—one for each of your PRs—so you can follow one PR at a time. Each PR shows its age in days, with age-based colors: green for 0–7 days, yellow for 8–14, orange for 15–21, and red for 22 days or older. The review-first table is below. The graphs exclude merged PRs, follow up to four levels, and use `...` when unmerged dependencies are omitted.

## Terminal PRs to review first

These **13 open terminal PRs** in the dependency analysis have no outstanding dependency arrows (their dependencies are complete or they have none). Rows in **bold** are your PRs. Depth is the minimum number of dependency edges from any of your PRs to the terminal PR, along paths that exclude merged PRs; your PRs have depth 0. `—` means no such unmerged path exists. Status reflects current GitHub labels, with **ai-approved** taking precedence over **awaiting-reviewer**. As of 2026-11-16 UTC.

| PR | Title | Depth from your PRs | Status | Owner |
|---|---|---:|---|---|
| **[#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058)** | **GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group** | **0** | **no status label** | **You** |
| **[#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060)** | **GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models** | **0** | **ai-approved** | **You** |
| **[#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523)** | **Pseudoline arrangements and oriented matroids** | **0** | **ai-approved** | **You** |
| **[#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783)** | **GrothendieckUniverses: Grothendieck universes, the inaccessible stages V_κ and the universe axiom** | **0** | **no status label** | **You** |
| **[#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926)** | **LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories** | **0** | **ai-approved** | **You** |
| **[#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929)** | **FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity** | **0** | **no status label** | **You** |
| **[#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)** | **SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms** | **0** | **ai-approved · awaiting-dependencies** | **You** |
| **[#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298)** | **RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types** | **0** | **no status label** | **You** |
| **[#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)** | **StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems** | **0** | **no status label** | **You** |
| [#1056](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056) | Formal connections, opers and Drinfeld–Sokolov geometry | 1 | ai-approved |  |
| [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212) | GeneralAlgebraicKTheory: general algebraic K-theory | 1 | ai-approved |  |
| [#1314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314) | Roadmap: Habiro cyclotomic completions | 3 | ai-approved |  |
| [#1309](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309) | Roadmap: Coleman power series | 4 | ai-approved |  |

## TODO: points for the human reviewers

The latest AI review of each of your open PRs ends with a « For the human reviewers » section: points the automated review could not settle (sources it could not read, licences, unpublished or preprint sources, ownership overlaps, choices of scope). This list collects them: **51 points in 21 PRs**, from the reviews as of 16 November 2026. Tick a point once a human reviewer has looked at it; each PR links to the review the points come from.

### [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) GrothendieckTeichmuller: the profinite Grothendieck–Teichmüller group

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058#issuecomment-6903239831).

- [ ] Licence: README §Provenance and References name AxiomMath, *The Stacks Project in Lean*, at commit c496df0, under the Apache 2.0 licence (the Stacks Project text itself is under the GFDL). `Suggested.lean` declares nothing on the étale fundamental group or Galois categories, the topics of the cited directory.
- [ ] Not tested this round: wording and arrangement were compared on changed passages only. Schneps 1997 holds the largest share of locators (17 README lines) and was not reopened.

### [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) GrothendieckInfinityGroupoids: Grothendieck ∞-groupoids: globular theories, coherators and their models

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060#issuecomment-6893261562).

- [ ] Licence: `README.md:634–676` describes and cites the Apache-2.0 Lean development github.com/openai/math `lean/OAI/CategoryTheory/Globular/` (`Table n`, `GlobularTheory`, `IsCoherator`). It was not fetched, so `Suggested.lean`'s declarations were not compared with it.
- [ ] Scope: the Research context section (`README.md:599–676`) rests partly on unrefereed preprints (OpenAI, 24 September 2026; Henry arXiv:1609.04622 and arXiv:1807.02627). `README.md:601` says nothing there is a target. The headline source, Ara 2013 (J. Pure Appl. Algebra), is refereed.

### [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) LefschetzStructures: Lefschetz structures and algebraic operators on cohomology

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061#issuecomment-6903320888).

- [ ] **Licence.** README 560–586 cites AxiomMath Stacks (`c496df0`) and Weil (`27cdb20`). Both are Apache-2.0 (Stacks README; Weil `LICENSE`), AI-written, and recorded by their READMEs as not reviewed by humans. The description says their maintainers have not been contacted. `Suggested.lean` states Layer 0–1 linear algebra, which no file name or tag in the cited directories covers.

### [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) GrothendieckTopoi: Grothendieck topoi

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520#issuecomment-6903150263).

- [ ] Licence: README line 1633 names AxiomMath, *The Stacks Project in Lean* (Apache 2.0 at c496df0). `Suggested.lean` line 356, `GeometricMorphism.IsEmbedding`, matches its `Subtopos/Embedding.lean` line 37, `MorphismOfTopoi.IsEmbedding`, up to field and namespace names.
- [ ] Coordination: the description says AxiomMath's maintainers "have not been contacted about this roadmap". The project README (*Porting existing work*) asks an independent development of the same mathematics to cite the existing work and coordinate where possible.

### [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) HomotopyTheoryOfCategories: basic localizers, test categories, direct categories, derivators and 2-groups

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521#issuecomment-6903488562).

- [ ] Licence: the manifest records `bhk1983`, `brownspencer1976` and `joyalstreet1993` as `uncertified` (paywalled). The README cites them by locator only, and no text was compared with them.
- [ ] Licence: LeanPool's `NOTICE` lists FactorizationSystems among MIT originals ("Copyright (c) 2024 ivankobe"). Its `Examples.lean` header at f8b9b72 says "Released under Apache 2.0" with copyright 2026 Ivan Kobe. Nothing from LeanPool is adapted in `Suggested.lean`.

### [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) GroupSchemesOverABase: group schemes over a base

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522#issuecomment-6903617050).

- [ ] **Licence.** `README.md` lines 1479–1503 and 1554–1558 cite AxiomMath/Stacks (Apache-2.0 at c496df0). `Suggested.lean` is unchanged; its 4.5 statements differ from that repository's in name and binders (`exists_reduced_subgroup` adds `LocallyOfFiniteType` and `Smooth`).
- [ ] **Coordination.** `README.md` line 1486 says "adaptation is agreed with its maintainers first"; the description's `## Provenance` now records that the maintainers "have not been contacted about this roadmap".
- [ ] **Ownership.** PurityForFlatCohomology (open, a825987) line 208 says diagonalizable groups, multiplicative type and tori over an arbitrary base are "owned here" (§§7.12a–7.12e, line 2215); this README lines 41–48 owns the same. The edit is in that pull request.
- [ ] **Ownership.** HeightsRationalPointsAndObstructions (open, ece41e2) §3.8e owns the Picard group of a connected linear group over an algebraically closed field; 6.2 here (line 1207) owns the Picard groups over a field. The edit is in that pull request.

### [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) Pseudoline arrangements and oriented matroids

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523#issuecomment-6893491867).

- [ ] **Scope.** README 3.8 (b) and (c) (lines 823–851) now cite no source. Their only citation, deleted at 17f1025b, was Grothendieck's unpublished notes (Montpellier fonds, folder 80); I know of no refereed source stating them. They are not headlines of `Suggested.lean`.
- [ ] **Not tested.** No passage was compared with a source this round. BLSWZ (20 mentions) is paywalled, and no review has compared its wording.

### [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) PCurvature: p-curvature, Cartier descent and rank-one algebraic solutions

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747#issuecomment-6903632487).

- [ ] Licence: `TauCetiRoadmap/PCurvature/README.md` lines 741–747 name AxiomMath, *The Stacks Project in Lean* (Apache-2.0 `LICENSE` at the root) as material that may be adapted by agreement with its maintainers; the description says they have not been contacted.
- [ ] Licence: no declaration of `Suggested.lean` was compared with that repository; the file predates the citation and, by the previous review's file-name search, the repository has no file on its objects.
- [ ] Licence: Fürnsinn–Pannier is cited as *Math. Comp.* (2026), doi:10.1090/mcom/4258, with arXiv:2510.00892v3 for the theorem numbers (`TauCetiRoadmap/PCurvature/README.md` lines 803–806), in *Research context* only; the journal version was not read.
- [ ] Scope: the README (lines 725–727) states that Theorem 1.3 of Fürnsinn–Pannier fails for a free factor `c`, a correction that no published source makes; the witness is in the table of the review of 3fad9f2.

### [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) LocallyConvexDuality: barrelled, bornological and (DF)-spaces, Mackey duality and nuclear spaces

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782#issuecomment-6892032518).

- [ ] **Not tested.** Layer 4 rests on Grothendieck 1954 alone (5 locators, all "Part I", no page); its text was not read by any review (`grothendieck1954` is a landing page). The description asks for a functional analyst's review of this layer.

### [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926#issuecomment-6893486651).

- [ ] Not tested: Adámek–Rosický 1994 (paywalled, unread) carries 22 of 106 locator tokens, the second-largest share after Kelly's 40. Its theorem numbers in 1.1–1.5, 2.1, 3.2 and 3.5 rest on the author's citation, and the description asks a reader of the book to check them.

### [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) TotallyDistributiveTopoi: totally distributive topoi and the infinitary exactness of sets

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927#issuecomment-6893492585).

- [ ] Four targets have no literature locator and rest on the roadmap's own proofs: 2.3 (README 344), the first statement of 2.4 (369), 3.4 (494) and the general statement of 4.2 (595–597, "own argument"). The description's AI-assistance paragraph now says so of all four.
- [ ] The question the roadmap answers is cited to a 1973 lecture recording on YouTube (README 653–658, 688–690). No target rests on it, and its licence status was not checked.

### [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929#issuecomment-6903230458).

- [ ] Scope: no published source states `not_isEffectiveEquivalenceRelation_raicuArtin` or `raicuCocycle_not_mem_differenceIdeal`, and README Scope and 3.2–3.3 say so. The previous review recomputed the field-uniform rank argument (`52 > 51`) over `ℤ`.
- [ ] Priority: kollar2012 lines 143–144 call Venken 1971 and Philippe 1973 closely related. An earlier branch commit (c2992349) described a non-effective relation in Venken 1971, Corollaire 3.1; 7a81d5f3 dropped it as unchecked. Venken was not read.
- [ ] README Research context reports an unpublished exhaustive search and concludes that the smallest length is at least 5 over `𝔽₂` and `𝔽₃`. The previous review reproduced the search over `𝔽₂` and `𝔽₃` for lengths 3 and 4.
- [ ] Licence: README lines 831–855 map targets to AxiomMath, *The Stacks Project in Lean* (Apache 2.0 per `LICENSE` at c496df0; its `StacksFrontier` tier is AI-written per that repository's README line 14). The description says its maintainers have not been contacted. Nothing is adapted into `Suggested.lean`.

### [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) QuadraticFormsOverABase: quadratic forms over a base

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930#issuecomment-6903816278).

- [ ] **Licence:** the new section cites LeanPool, whose root `LICENSE` at `f8b9b72` is Apache-2.0. `HasseMinkowski` files carry Apache-2.0 headers. `RankCriteria.lean` and `HilbertSymbol/Existence.lean` say they are derived from mariainesdff/HassePrinciple (Apache-2.0). No `Suggested.lean` declaration shares a name or statement with them.
- [ ] **Licence:** the card `LeanPool/projects/composition-algebras-over-rings.yaml` (R01) records `license: Apache-2.0`, `provenance: AI` and the source repository skipgaribaldi/CompositionAlgebras-lean. Its names (`IsGPRNonsingular`, `baseChangeOfProjective`) differ from those in `Suggested.lean`.
- [ ] **Coordination:** the description says that LeanPool's maintainers have not been contacted. `README.md:1018` says adaptation is agreed with them first. Nothing is adapted.

### [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) ClassifyingTopoi: classifying topoi of geometric theories

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997#issuecomment-6903847139).

- [ ] **Not tested.** Elephant has the largest share of the locators (15 of 58) and Mac Lane–Moerdijk has 11. Neither text could be read, so the wording of 1.1–1.5, 2.1–2.3 and 3.2–3.4 and the page ranges were not compared with them.
- [ ] **Scope.** The route of 2.4 through the site of definable objects of a classifying site (`TauCetiRoadmap/ClassifyingTopoi/README.md` lines 772–793) is the roadmap's own argument. The cited sources prove definability only on the syntactic site.
- [ ] **Licence.** README 1406–1424 maps two AI-written Lean repositories: AxiomMath Stacks (Apache-2.0, its README) and LeanPool (Apache-2.0 in its file headers; README 1460–1462 states no licence). Nothing in `Suggested.lean` is adapted from either.

### [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) HomologicalStabilityOfGeneralLinearGroups: homological stability of general linear groups

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036#issuecomment-6897182462).

- [ ] README lines 724–731: the values `H₁`, `H₂` of `GL_n(ℤ/9)` for `n ≤ 3` have no published source; the README gives a method, and an earlier review recomputed its terms.
- [ ] Licence: Dempwolff 1973 was read from the publisher's site (Cambridge Core), which served the PDF without a login; the sources service does not classify that host.

### [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) CyclicHomologyLieHomologyAndQuasiFreeAlgebras: cyclic homology, Lie algebra homology of matrices and quasi-free algebras

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037#issuecomment-6903959798).

- [ ] SmoothRepresentationsOfLocalGroups on main (README lines 81–83) assigns left xst rings and the abelian category of their firm modules to this roadmap. This README's Out of scope (lines 112–116) excludes them. SmoothRepresentationsOfLocalGroups cites no section here.

### [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295#issuecomment-6903480265).

- [ ] **Licence.** Quillen1976 lines 22–27: the GDZ scan carries terms that restrict reproduction. The README and this report give only locators and restatements.
- [ ] **Licence.** README:812–832 and References cite AxiomMath/Stacks `c496df0` (Apache-2.0; its README says StacksFrontier is AI-written and not human-reviewed). `Suggested.lean:157` `monicSubmonoid` matches that repository's `StacksFrontier/RingTheory/Polynomial/MonicLocalization.lean` in name and statement (`CommRing` here, `CommSemiring` there).

### [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) PosetHomotopyAndSubgroupComplexes: homotopy of posets, finite spaces and subgroup complexes

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296#issuecomment-6896928120).

- [ ] **Not tested.** `quillen1978` has the largest share of locators (13 of 39); its text and table of contents remain unavailable, so wording and arrangement were not compared with it.
- [ ] **Licence.** `mccord1966` and `barmak2011` were read, in earlier reviews, on a third party's University of Edinburgh page rather than an author or publisher page; redistribution permission remains unverified.
- [ ] **Licence.** `diaz_ramos2023` (arXiv:2303.15613) is an unpublished preprint; `TauCetiRoadmap/PosetHomotopyAndSubgroupComplexes/README.md:940` labels it as such and no target rests on it.

### [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms

From the [review of 2026-11-15](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297#issuecomment-6896089250).

- [ ] **Not tested.** BGV1992 (18 locators) and Quillen1988 could not be read. So the BGV §9.1 locators at README.md:820–825 and the Quillen 1988 locators at README.md:1062 and 1113–1115 are not checked against the texts.
- [ ] **Licence.** The description lists Berline–Getzler–Vergne Ch. 9 under "Read in open copies", as "page images of the author's own printed copy of the 1992 edition". `packages/SuperconnectionsAndMathaiQuillenForms/sources.toml` records BGV1992 as uncertified (paywalled).
- [ ] **Licence.** README.md cites Knuth (arXiv:math/9503234; lines 615–620) and Harvey–Lawson (arXiv:math/9407216; lines 1199–1202). `packages/SuperconnectionsAndMathaiQuillenForms/sources.toml` has no entry for either.

### [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298) RationalHomotopyModels: Sullivan and Quillen models of rational homotopy types

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298#issuecomment-6903979342).

- [ ] **Not tested.** FHT2001 and DGMS1975 are uncertified, and Quillen 1969 and Bousfield–Gugenheim 1976 have no open text here. The comparisons for Layers 5–7 used only Hess2007, Morgan1978, Sullivan1977 and the Félix–Halperin survey.
- [ ] **Licence.** apellis/dg-lean's README states Apache-2.0. `DG/Algebra/Commutative.lean`, `DG/Positive/FreeFormality.lean` and `DG/Positive/Formality.lean` carry no per-file header. rootkiller6788/mini-algebraic-topology was not opened. The description says nothing in `Suggested.lean` comes from either repository.
- [ ] **Licence.** LeanPool's README (`f8b9b72`) states Apache-2.0 or MIT per project, and `LeanPool/WhiteheadTheorem/Basic.lean` has an Apache 2.0 header. The README section says it is not a dependency, and the description says its maintainers have not been contacted.

### [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346) StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems

From the [review of 2026-11-16](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346#issuecomment-6903974829).

- [ ] Scope: the main source is a survey (Roth 2008), and the headline results date from 1962–1982 (Amer. Math. Monthly, BIT, Math. Oper. Res.). `metadata.toml` gives `math.CO`, and `README.md:304` names no downstream consumer.
- [ ] Licence: `Roth2008` was read from the NBER working-paper PDF (licence class `institutional`; its first page carries the author's © 2007 notice) and from the revised copy on the author's Stanford page. `Roth1982` was read from the author's university page.
- [ ] Licence: lean-pool `Galvin/GaleShapley.lean` at `f8b9b72` is Apache-2.0, and its project card says `provenance: AI`. It declares `Galvin.IsStable` and `Galvin.exists_isStable`, the same short names as `Suggested.lean:70, 135`. The binders and statements differ (`E : M → W → Prop`, ranks `M → W → ℕ`).
- [ ] Licence: the Archive of Formal Proofs entry (`README.md:312, 334`) and the other GitHub Lean developments of Gale–Shapley were not opened, so `Suggested.lean` was not compared with them.

Reviews whose « For the human reviewers » section raises nothing: [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059), [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519), [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783), [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038), [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337), [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339).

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

For example, [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) has depth 31: its longest chain of unmerged dependencies runs through 32 PRs, from #1930 to [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212). The compact diagram shows only its first four levels.

<details><summary>The full chain</summary>

[#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) → [#1707](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707) → [#1474](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474) → [#2284](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2284) → [#1487](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1487) → [#1406](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1406) → [#1018](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018) → [#1020](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020) → [#1007](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007) → [#1006](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006) → [#1235](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235) → [#1230](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230) → [#1209](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209) → [#1205](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205) → [#1062](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062) → [#1002](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002) → [#1504](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504) → [#1040](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040) → [#931](https://github.com/TauCetiProject/TauCetiRoadmap/pull/931) → [#925](https://github.com/TauCetiProject/TauCetiRoadmap/pull/925) → [#924](https://github.com/TauCetiProject/TauCetiRoadmap/pull/924) → [#929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/929) → [#913](https://github.com/TauCetiProject/TauCetiRoadmap/pull/913) → [#1225](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225) → [#852](https://github.com/TauCetiProject/TauCetiRoadmap/pull/852) → [#879](https://github.com/TauCetiProject/TauCetiRoadmap/pull/879) → [#858](https://github.com/TauCetiProject/TauCetiRoadmap/pull/858) → [#856](https://github.com/TauCetiProject/TauCetiRoadmap/pull/856) → [#1312](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312) → [#1310](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310) → [#1307](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307) → [#1212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212)

</details>

| Page | PRs (depth) |
|---|---|
| [Part 1](Open-PR-Dependency-Graph-Part-1) | [#1058](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058) (depth 0), [#1060](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060) (depth 0), [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) (depth 0), [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) (depth 0), [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) (depth 0) |
| [Part 2](Open-PR-Dependency-Graph-Part-2) | [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) (depth 0), [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297) (depth 0), [#2298](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2298) (depth 0), [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346) (depth 0), [#1521](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521) (depth 1) |
| [Part 3](Open-PR-Dependency-Graph-Part-3) | [#1747](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747) (depth 1), [#2036](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036) (depth 2), [#1522](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522) (depth 8), [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339) (depth 8), [#1059](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059) (depth 10) |
| [Part 4](Open-PR-Dependency-Graph-Part-4) | [#1520](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520) (depth 11), [#1927](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927) (depth 12), [#1997](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997) (depth 12), [#1061](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061) (depth 13), [#2337](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2337) (depth 13) |
| [Part 5](Open-PR-Dependency-Graph-Part-5) | [#1782](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782) (depth 14), [#1519](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519) (depth 16), [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295) (depth 17), [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038) (depth 18), [#2296](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2296) (depth 21) |
| [Part 6](Open-PR-Dependency-Graph-Part-6) | [#2037](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037) (depth 27), [#1930](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930) (depth 31) |
