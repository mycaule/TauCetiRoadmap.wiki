# Compact PR dependency graphs — #2038, #2295, #2297, #2339, #2346

[Back to the review-first table](Open-PR-Dependency-Graph) · [#2038](#pr-2038) · [#2295](#pr-2295) · [#2297](#pr-2297) · [#2339](#pr-2339) · [#2346](#pr-2346)

Each diagram starts with one of your PRs and follows unmerged dependencies to the right for up to four levels. Merged PRs are excluded. Every PR node shows its full title, current status, and age in whole elapsed days. GitHub does not render Markdown links inside Mermaid labels, so each diagram has a compact `PR links:` line immediately after it; only PR numbers are linked. Colors show age as of 2026-11-18 UTC: green 0–7 days, yellow 8–14, orange 15–21, and red 22 days or older. To keep it readable, each PR node shows up to two next unmerged dependencies, prioritizing those awaiting review. `... (+N more)` marks additional unmerged dependencies; `... (more levels)` marks unmerged dependencies beyond level four. Dashed arrows indicate dependencies marked complete.

<a id="pr-2038"></a>
## #2038 — ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2038 ThetaInvariantsOfEuclideanLattices: theta invariants of Euclidean lattices<br/>ai-approved<br/>age: 8 days"]
class N1 ageRecent;
```

PR links: [#2038](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038)

<a id="pr-2295"></a>
## #2295 — ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2295 ProjectiveModulesOverPolynomialRings: Serre's problem and the Quillen–Suslin theorem<br/>ai-approved<br/>age: 4 days"]
class N1 ageFresh;
```

PR links: [#2295](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2295)

<a id="pr-2297"></a>
## #2297 — SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2297 SuperconnectionsAndMathaiQuillenForms: superconnections, Quillen's character forms and Mathai–Quillen forms<br/>ai-approved<br/>age: 4 days"]
class N1 ageFresh;
```

PR links: [#2297](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2297)

<a id="pr-2339"></a>
## #2339 — RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2339 RibbonKnots: ribbon discs, ribbon concordance (Gordon's lemma, Agol's theorem), Lisca's theorem<br/>ai-approved<br/>age: 3 days"]
class N1 ageFresh;
```

PR links: [#2339](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2339)

<a id="pr-2346"></a>
## #2346 — StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems (depth 0)

```mermaid
flowchart LR
classDef ageFresh fill:#d1fae5,stroke:#059669,color:#111827;
classDef ageRecent fill:#fef3c7,stroke:#d97706,color:#111827;
classDef ageAging fill:#fed7aa,stroke:#ea580c,color:#111827;
classDef ageOld fill:#fecaca,stroke:#dc2626,color:#111827;
classDef more fill:#f3f4f6,stroke:#9ca3af,color:#374151;
N1["#2346 StableMatching: Gale–Shapley, deferred acceptance, Conway's lattice, McVitie–Wilson, Roth's incentive theorems<br/>ai-approved<br/>age: 2 days"]
class N1 ageFresh;
```

PR links: [#2346](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2346)
