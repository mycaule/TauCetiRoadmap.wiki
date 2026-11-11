# Open PR dependency graph

The arrows point from a PR to the PR it depends on. Dependencies come from the PR descriptions,
including the explicit `depends-on` blocks and named prerequisite PRs. Labels reflect GitHub
labels checked on 2026-11-11: `awaiting-review` is displayed as **awaiting-reviewer**.
Dashed arrows indicate dependencies marked complete in the description or already merged.
Nodes with neither requested label are marked **no status label**.

```mermaid
flowchart LR
  P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
  P2037["#2037 CyclicHomologyLieHomologyAndQuasiFreeAlgebras<br/>ai-approved"]
  P2036["#2036 HomologicalStabilityOfGeneralLinearGroups<br/>ai-approved"]
  P1997["#1997 ClassifyingTopoi<br/>awaiting-reviewer"]
  P1930["#1930 QuadraticFormsOverABase<br/>ai-approved"]
  P1929["#1929 FiniteEquivalenceRelations<br/>awaiting-reviewer"]
  P1927["#1927 TotallyDistributiveTopoi<br/>ai-approved"]
  P1926["#1926 LocallyPresentableCategories<br/>no status label"]
  P1783["#1783 GrothendieckUniverses<br/>no status label"]
  P1782["#1782 LocallyConvexDuality<br/>ai-approved"]
  P1747["#1747 PCurvature<br/>ai-approved"]
  P1523["#1523 PseudolineArrangements<br/>no status label"]
  P1522["#1522 GroupSchemesOverABase<br/>ai-approved"]
  P1521["#1521 HomotopyTheoryOfCategories<br/>ai-approved"]
  P1520["#1520 GrothendieckTopoi<br/>ai-approved"]
  P1519["#1519 StratifiedSpacesAndTameTopology<br/>ai-approved"]
  P1061["#1061 LefschetzStructures<br/>ai-approved"]
  P1060["#1060 GrothendieckInfinityGroupoids<br/>ai-approved"]
  P1059["#1059 EllipticPeriods<br/>ai-approved"]
  P1058["#1058 GrothendieckTeichmuller<br/>no status label"]

  P1000["#1000 ArakelovGeometryAndAbelianHeights<br/>ai-approved · awaiting-reviewer"]
  P851["#851 GeometryOfNumbersAndQuadraticArithmetic<br/>ai-approved · awaiting-reviewer"]
  P1495["#1495 SieveMethodsAndPrimePatterns<br/>ai-approved · awaiting-reviewer"]
  P1212["#1212 GeneralAlgebraicKTheory<br/>ai-approved · awaiting-reviewer"]
  P1281["#1281 KTheoryFiniteLocalFields<br/>ai-approved · awaiting-reviewer"]
  P1493["#1493 RefinedTraceMethods<br/>ai-approved · awaiting-reviewer"]
  P1142["#1142 AlgebraicKTheory<br/>merged"]
  P1229["#1229 SchemeKTheoryOperations<br/>ai-approved · awaiting-reviewer"]
  P1227["#1227 StableHomotopyKTheory<br/>awaiting-reviewer"]
  P1691["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII<br/>ai-approved · awaiting-reviewer"]
  P1707["#1707 HyperellipticCurves<br/>ai-approved · awaiting-reviewer"]
  P873["#873 LefschetzPencilsAndVanishingCycles<br/>ai-approved · awaiting-reviewer"]
  P1222["#1222 OrthogonalTamagawaAndLatticeMass<br/>ai-approved · awaiting-reviewer"]
  P1834["#1834 QuadraticFormInvariantsPartII<br/>ai-approved · awaiting-reviewer"]
  P925["#925 AutomorphicSpectralTheory<br/>ai-approved · awaiting-reviewer"]
  P1158["#1158 SpectralManifolds<br/>ai-approved · awaiting-reviewer"]
  P857["#857 CrystallineCohomology<br/>ai-approved · awaiting-reviewer"]
  P868["#868 DerivedDeRhamCohomology<br/>ai-approved · awaiting-reviewer"]
  P1056["#1056 FormalConnectionsOpers<br/>ai-approved · awaiting-reviewer"]
  P849["#849 AbelianSchemesAndArithmeticModuli<br/>ai-approved · awaiting-reviewer"]
  P853["#853 AlgebraicModuliForArithmeticGeometry<br/>ai-approved · awaiting-reviewer"]
  P879["#879 FiniteFlatGroupsAndIntegralPadicHodgeTheory<br/>ai-approved · awaiting-reviewer"]
  P850["#850 InverseGaloisAndArithmeticFundamentalGroups<br/>ai-approved · awaiting-reviewer"]
  P852["#852 NeronModelsAndSemistableAbelianVarieties<br/>ai-approved · awaiting-reviewer"]
  P1685["#1685 EquivariantIntersectionTheory<br/>merged"]
  P1676["#1676 ReductiveGroups prerequisite named in #1522<br/>merged"]
  P1901["#1901 HigherToposTheory<br/>no status label"]
  P922["#922 DiamondEtaleCohomology<br/>ai-approved · awaiting-reviewer"]
  P1694["#1694 AlgebraicTopologyPartII<br/>ai-approved · awaiting-reviewer"]
  P933["#933 ShimuraVarieties<br/>ai-approved · awaiting-reviewer"]
  P929["#929 DeligneWeightsAndPurity<br/>ai-approved · awaiting-reviewer"]
  P1313["#1313 MotivesAndAlgebraicCycles<br/>ai-approved · awaiting-author"]
  P913["#913 ModularCurvesPartII<br/>ai-approved · awaiting-reviewer"]
  P1706["#1706 ModularForms<br/>merged"]

  P2038 --> P1000
  P2038 --> P851
  P2038 --> P1495
  P2037 --> P1212
  P2037 --> P1281
  P2037 --> P1493
  P2037 -.-> P1142
  P2036 --> P1212
  P2036 --> P1229
  P2036 --> P1227
  P2036 -.-> P1142
  P1997 --> P1520
  P1997 --> P1926
  P1930 --> P851
  P1930 --> P1691
  P1930 --> P1707
  P1930 --> P873
  P1930 --> P1222
  P1930 --> P1834
  P1927 --> P1520
  P1782 --> P925
  P1782 --> P1158
  P1747 --> P857
  P1747 --> P868
  P1747 --> P1056
  P1522 --> P849
  P1522 --> P853
  P1522 --> P879
  P1522 --> P850
  P1522 --> P852
  P1522 -.-> P1685
  P1522 -.-> P1676
  P1521 --> P1060
  P1521 --> P1901
  P1521 --> P1227
  P1520 --> P922
  P1519 --> P1694
  P1519 --> P933
  P1061 --> P929
  P1061 --> P1313
  P1060 --> P1227
  P1059 --> P913
  P1059 -.-> P1706

  classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
  classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
  classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
  classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P2038,P2037,P2036,P1930,P1927,P1782,P1747,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1313 approved
  class P1997,P1929,P1000,P851,P1495,P1212,P1281,P1493,P1229,P1227,P1691,P1707,P873,P1222,P1834,P925,P1158,P857,P868,P1056,P849,P853,P879,P850,P852,P922,P1694,P933,P929,P913 reviewer
  class P1142,P1685,P1676,P1706 merged
  class P1926,P1783,P1523,P1058,P1901 untagged
```

`#1522` names its ReductiveGroups prerequisite as `#1676` and notes that `#1797` and `#1808`
share its numbering; the graph uses the explicitly cited `#1676`.
