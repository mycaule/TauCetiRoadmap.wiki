# Open PR dependency graph

The arrows point from a PR to the PR it depends on. Dependencies come from the PR descriptions,
including the explicit `depends-on` blocks and named prerequisite PRs. Labels reflect GitHub
labels checked on 2026-11-11: `awaiting-review` is displayed as **awaiting-reviewer**.
When a PR has both labels, **ai-approved** takes precedence.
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

  P1000["#1000 ArakelovGeometryAndAbelianHeights<br/>ai-approved"]
  P851["#851 GeometryOfNumbersAndQuadraticArithmetic<br/>ai-approved"]
  P1495["#1495 SieveMethodsAndPrimePatterns<br/>ai-approved"]
  P1212["#1212 GeneralAlgebraicKTheory<br/>ai-approved"]
  P1281["#1281 KTheoryFiniteLocalFields<br/>ai-approved"]
  P1493["#1493 RefinedTraceMethods<br/>ai-approved"]
  P1142["#1142 AlgebraicKTheory<br/>merged"]
  P1229["#1229 SchemeKTheoryOperations<br/>ai-approved"]
  P1227["#1227 StableHomotopyKTheory<br/>awaiting-reviewer"]
  P1691["#1691 GeometryOfNumbersAndQuadraticArithmeticPartII<br/>ai-approved"]
  P1707["#1707 HyperellipticCurves<br/>ai-approved"]
  P873["#873 LefschetzPencilsAndVanishingCycles<br/>ai-approved"]
  P1222["#1222 OrthogonalTamagawaAndLatticeMass<br/>ai-approved"]
  P1834["#1834 QuadraticFormInvariantsPartII<br/>ai-approved"]
  P925["#925 AutomorphicSpectralTheory<br/>ai-approved"]
  P1158["#1158 SpectralManifolds<br/>ai-approved"]
  P857["#857 CrystallineCohomology<br/>ai-approved"]
  P868["#868 DerivedDeRhamCohomology<br/>ai-approved"]
  P1056["#1056 FormalConnectionsOpers<br/>ai-approved"]
  P849["#849 AbelianSchemesAndArithmeticModuli<br/>ai-approved"]
  P853["#853 AlgebraicModuliForArithmeticGeometry<br/>ai-approved"]
  P879["#879 FiniteFlatGroupsAndIntegralPadicHodgeTheory<br/>ai-approved"]
  P850["#850 InverseGaloisAndArithmeticFundamentalGroups<br/>ai-approved"]
  P852["#852 NeronModelsAndSemistableAbelianVarieties<br/>ai-approved"]
  P1685["#1685 EquivariantIntersectionTheory<br/>merged"]
  P1676["#1676 ReductiveGroups prerequisite named in #1522<br/>merged"]
  P1901["#1901 HigherToposTheory<br/>no status label"]
  P922["#922 DiamondEtaleCohomology<br/>ai-approved"]
  P1694["#1694 AlgebraicTopologyPartII<br/>ai-approved"]
  P933["#933 ShimuraVarieties<br/>ai-approved"]
  P929["#929 DeligneWeightsAndPurity<br/>ai-approved"]
  P1313["#1313 MotivesAndAlgebraicCycles<br/>ai-approved · awaiting-author"]
  P913["#913 ModularCurvesPartII<br/>ai-approved"]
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

  click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038" "Open PR #2038"
  click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037" "Open PR #2037"
  click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036" "Open PR #2036"
  click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997" "Open PR #1997"
  click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930" "Open PR #1930"
  click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929" "Open PR #1929"
  click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927" "Open PR #1927"
  click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926" "Open PR #1926"
  click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783" "Open PR #1783"
  click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782" "Open PR #1782"
  click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747" "Open PR #1747"
  click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523" "Open PR #1523"
  click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522" "Open PR #1522"
  click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521" "Open PR #1521"
  click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520" "Open PR #1520"
  click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519" "Open PR #1519"
  click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061" "Open PR #1061"
  click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060" "Open PR #1060"
  click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059" "Open PR #1059"
  click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058" "Open PR #1058"
  click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000" "Open PR #1000"
  click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851" "Open PR #851"
  click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495" "Open PR #1495"
  click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212" "Open PR #1212"
  click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281" "Open PR #1281"
  click P1493 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493" "Open PR #1493"
  click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142" "Open PR #1142"
  click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229" "Open PR #1229"
  click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227" "Open PR #1227"
  click P1691 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691" "Open PR #1691"
  click P1707 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707" "Open PR #1707"
  click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873" "Open PR #873"
  click P1222 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222" "Open PR #1222"
  click P1834 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1834" "Open PR #1834"
  click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925" "Open PR #925"
  click P1158 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158" "Open PR #1158"
  click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857" "Open PR #857"
  click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868" "Open PR #868"
  click P1056 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056" "Open PR #1056"
  click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849" "Open PR #849"
  click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853" "Open PR #853"
  click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879" "Open PR #879"
  click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850" "Open PR #850"
  click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852" "Open PR #852"
  click P1685 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1685" "Open PR #1685"
  click P1676 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1676" "Open PR #1676"
  click P1901 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901" "Open PR #1901"
  click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922" "Open PR #922"
  click P1694 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694" "Open PR #1694"
  click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933" "Open PR #933"
  click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929" "Open PR #929"
  click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313" "Open PR #1313"
  click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913" "Open PR #913"
  click P1706 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1706" "Open PR #1706"

  classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
  classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
  classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
  classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P2038,P2037,P2036,P1930,P1927,P1782,P1747,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1313,P1000,P851,P1495,P1212,P1281,P1493,P1229,P1691,P1707,P873,P1222,P1834,P925,P1158,P857,P868,P1056,P849,P853,P879,P850,P852,P922,P1694,P933,P929,P913 approved
  class P1997,P1929,P1227 reviewer
  class P1142,P1685,P1676,P1706 merged
  class P1926,P1783,P1523,P1058,P1901 untagged
```

`#1522` names its ReductiveGroups prerequisite as `#1676` and notes that `#1797` and `#1808`
share its numbering; the graph uses the explicitly cited `#1676`.
