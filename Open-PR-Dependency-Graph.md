# Open PR dependency graph

This graph follows dependency declarations from the 20 PRs on the [My open pull requests](My-Open-Pull-Requests) page. It shows four dependency levels (four hops) from your PRs: your PRs are level 0, and their dependencies extend through level 4. All 20 of your PRs stay grouped at the far left. A **...** node marks a dependency path that continues beyond level 4. Dashed arrows mark dependencies checked complete in the description or already merged. Click a PR node to open it. Labels reflect GitHub state as of 2026-11-11; **ai-approved** takes precedence over **awaiting-reviewer**.

## Terminal PRs to review first

These **12 open terminal PRs** have no outstanding dependency arrows (their dependencies are complete or they have none). Review these before PRs that still depend on open suppliers.

| PR | Title | Status |
|---|---|---|
| [#617](https://github.com/TauCetiProject/TauCetiRoadmap/pull/617) | fix(LocalFieldsRamification): supply Hasse–Arf arithmetic and complete graded norms | awaiting-reviewer |
| [#1929](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929) | FiniteEquivalenceRelations: quotients by finite equivalence relations and their effectivity | awaiting-reviewer |
| [#820](https://github.com/TauCetiProject/TauCetiRoadmap/pull/820) | Diamonds and v-stacks | ai-approved |
| [#1167](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167) | AnalyticNumberTheoryPartII: special functions, multiple zeta functions and the Bost–Connes system | ai-approved |
| [#1227](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227) | Homotopy foundations for algebraic K-theory | ai-approved |
| [#1688](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688) | Roadmap: smooth representations of local groups (depends on #785) | ai-approved |
| [#1314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314) | Roadmap: Habiro cyclotomic completions | ai-approved · awaiting-author |
| [#717](https://github.com/TauCetiProject/TauCetiRoadmap/pull/717) | Add a roadmap for certified permutation-group computation | no status label |
| [#1523](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523) | Pseudoline arrangements and oriented matroids | no status label |
| [#1783](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783) | GrothendieckUniverses: roadmap | no status label |
| [#1901](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901) | HigherToposTheory: roadmap for HTT and HA chapter 1 (draft) | no status label |
| [#1926](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926) | LocallyPresentableCategories: locally presentable categories, Gabriel–Ulmer duality and algebraic theories | no status label |



## Dependency graph

The graph is split into pages and slices for GitHub rendering limits.

**More graph parts:** [Parts 6–10](Open-PR-Dependency-Graph-Part-2) · [Parts 11–15](Open-PR-Dependency-Graph-Part-3) · [Parts 16–17](Open-PR-Dependency-Graph-Part-4)

### Part 1 of 17 — dependency slice 1

```mermaid
flowchart LR
subgraph MY["My open PRs"]
direction TB
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFr…<br/>ai-approved"]
P2036["#2036 HomologicalStabilityOfGeneralLinear…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic …<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotien…<br/>awaiting-reviewer"]
P1927["#1927 TotallyDistributiveTopoi: topoi wit…<br/>ai-approved"]
P1926["#1926 LocallyPresentableCategories: local…<br/>no status label"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier de…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriente…<br/>no status label"]
P1522["#1522 GroupSchemesOverABase: multiplicati…<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic l…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck top…<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: st…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz stru…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grot…<br/>ai-approved"]
P1059["#1059 EllipticPeriods: elliptic functions…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profin…<br/>no status label"]
end
P192["#192<br/>merged"]
P219["#219<br/>merged"]
P223["#223<br/>merged"]
P245["#245<br/>merged"]
P248["#248<br/>merged"]
P286["#286<br/>merged"]
P446["#446<br/>merged"]
P447["#447<br/>merged"]
P599["#599<br/>merged"]
P717["#717<br/>no status label"]
P785["#785<br/>merged"]
P789["#789<br/>merged"]
P792["#792<br/>ai-approved"]
P793["#793<br/>merged"]
P813["#813<br/>merged"]
P814["#814<br/>merged"]
P815["#815<br/>merged"]
P816["#816<br/>ai-approved"]
P818["#818<br/>merged"]
P820["#820<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P938["#938<br/>merged"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1080["#1080<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1085["#1085<br/>ai-approved"]
P1087["#1087<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1332["#1332<br/>merged"]
P1334["#1334<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P248-.->P192
P248-.->P245
P248-.->P286
P446-->P717
P446-.->P219
P446-.->P447
P446-.->P599
P447-.->P1332
P447-.->P1334
P785-.->P446
P785-.->P447
P789-.->P785
P789-.->P793
P792-->P1167
P792-->P1688
P792-.->P785
P792-.->P1126
P793-->P792
P793-->P852
P793-->P856
P793-->P868
P793-->P871
P793-->P879
P793-->P923
P793-->P924
P793-->P925
P793-->P927
P793-->P931
P793-->P999
P793-.->P785
P793-.->P789
P813-->P816
P813-->P820
P813-->P852
P813-->P853
P813-->P854
P813-->P856
P813-->P857
P813-->P875
P813-->P913
P813-->P923
P813-->P964
P813-->P965
P813-->P1002
P813-->P1005
P813-->P1019
P813-->P1043
P813-->P1044
P813-->P1053
P813-->P1062
P813-->P1064
P813-->P1069
P813-->P1084
P813-->P1085
P813-->P1087
P813-->P1090
P813-.->P814
P813-.->P815
P813-.->P818
P813-.->P938
P814-->P816
P814-->P820
P814-->P850
P814-->P857
P814-->P875
P814-->P922
P814-->P927
P814-->P964
P814-->P1002
P814-->P1044
P814-->P1062
P814-->P1064
P814-->P1069
P814-->P1070
P814-->P1080
P814-->P1084
P814-->P1090
P814-.->P813
P814-.->P815
P814-.->P818
P815-->P816
P815-->P854
P815-->P857
P815-->P875
P815-->P1002
P815-->P1006
P815-->P1043
P815-->P1064
P815-->P1084
P815-->P1090
P815-.->P813
P815-.->P814
P815-.->P818
P816-->P820
P816-.->P813
P816-.->P814
P816-.->P815
P816-.->P818
P818-->P816
P818-->P820
MORE["..."]
P223-->MORE
P1018-->MORE
P1036-->MORE
P1048-->MORE
P1411-->MORE
P1498-->MORE
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P192
ANCHOR-->P219
ANCHOR-->P223
ANCHOR-->P245
ANCHOR-->P248
ANCHOR-->P286
ANCHOR-->P446
ANCHOR-->P447
ANCHOR-->P599
ANCHOR-->P717
ANCHOR-->P785
ANCHOR-->P789
ANCHOR-->P792
ANCHOR-->P793
ANCHOR-->P813
ANCHOR-->P814
ANCHOR-->P815
ANCHOR-->P816
ANCHOR-->P818
ANCHOR-->P820
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P868
ANCHOR-->P871
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P931
ANCHOR-->P938
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P999
ANCHOR-->P1002
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1018
ANCHOR-->P1019
ANCHOR-->P1036
ANCHOR-->P1043
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1053
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1069
ANCHOR-->P1070
ANCHOR-->P1080
ANCHOR-->P1084
ANCHOR-->P1085
ANCHOR-->P1087
ANCHOR-->P1090
ANCHOR-->P1126
ANCHOR-->P1167
ANCHOR-->P1332
ANCHOR-->P1334
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->MORE
click P192 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/192"
click P219 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/219"
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P245 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/245"
click P248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/248"
click P286 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/286"
click P446 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/446"
click P447 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/447"
click P599 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/599"
click P717 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/717"
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P789 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P793 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/793"
click P813 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
click P814 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
click P815 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/815"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P818 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/818"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1085 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1085"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1332 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1332"
click P1334 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1334"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef mine stroke:#0969da,stroke-width:3px
classDef anchor fill:transparent,stroke:transparent,color:transparent
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174 stroke:transparent,fill:transparent,opacity:0
```

### Part 2 of 17 — dependency slice 2

```mermaid
flowchart LR
subgraph MY["My open PRs"]
direction TB
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFr…<br/>ai-approved"]
P2036["#2036 HomologicalStabilityOfGeneralLinear…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic …<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotien…<br/>awaiting-reviewer"]
P1927["#1927 TotallyDistributiveTopoi: topoi wit…<br/>ai-approved"]
P1926["#1926 LocallyPresentableCategories: local…<br/>no status label"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier de…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriente…<br/>no status label"]
P1522["#1522 GroupSchemesOverABase: multiplicati…<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic l…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck top…<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: st…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz stru…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grot…<br/>ai-approved"]
P1059["#1059 EllipticPeriods: elliptic functions…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profin…<br/>no status label"]
end
P223["#223<br/>merged"]
P248["#248<br/>merged"]
P446["#446<br/>merged"]
P785["#785<br/>merged"]
P792["#792<br/>ai-approved"]
P813["#813<br/>merged"]
P814["#814<br/>merged"]
P815["#815<br/>merged"]
P816["#816<br/>ai-approved"]
P818["#818<br/>merged"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P908["#908<br/>merged"]
P922["#922<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P938["#938<br/>merged"]
P940["#940<br/>ai-approved"]
P942["#942<br/>merged"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1080["#1080<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1085["#1085<br/>ai-approved"]
P1087["#1087<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1142["#1142<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1212["#1212<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1410["#1410<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1421["#1421<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1685["#1685<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P818-->P857
P818-->P868
P818-->P875
P818-->P879
P818-->P922
P818-->P927
P818-->P940
P818-->P964
P818-->P965
P818-->P999
P818-->P1006
P818-->P1042
P818-->P1044
P818-->P1057
P818-->P1062
P818-->P1064
P818-->P1065
P818-->P1069
P818-->P1070
P818-->P1080
P818-->P1084
P818-->P1085
P818-->P1087
P818-->P1090
P818-.->P813
P818-.->P814
P818-.->P815
P818-.->P908
P818-.->P938
P820-.->P813
P820-.->P814
P820-.->P815
P820-.->P818
P820-.->P1199
P848-->P853
P848-->P857
P848-->P868
P848-.->P1199
P849-->P848
P849-->P853
P849-->P857
P849-.->P1685
P850-->P792
P850-->P848
P850-->P849
P850-->P853
P850-->P856
P850-->P858
P850-->P1495
P850-.->P1199
P851-->P792
P851-->P858
P851-->P1167
P851-->P1212
P851-->P1227
P851-->P1421
P851-->P1495
P851-.->P942
P851-.->P1126
P851-.->P1142
P852-->P848
P852-->P849
P852-->P850
P852-->P853
P852-->P856
P852-->P857
P852-->P879
P852-->P940
P852-->P1307
P852-->P1688
P853-->P857
P853-.->P1199
P854-->P857
P854-->P1310
P854-->P1312
P856-->P792
P856-->P816
P856-->P820
P856-->P848
P856-->P849
P856-->P853
P856-->P857
P856-->P868
P856-->P940
P856-->P1167
P856-->P1212
P856-->P1227
P856-->P1306
P856-->P1307
P856-->P1309
P856-->P1310
P856-->P1312
P856-->P1688
P856-->P1689
P856-.->P248
P856-.->P446
P856-.->P785
P856-.->P1126
P856-.->P1199
P856-.->P1410
MORE["..."]
P223-->MORE
P1018-->MORE
P1036-->MORE
P1048-->MORE
P1411-->MORE
P1498-->MORE
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P223
ANCHOR-->P248
ANCHOR-->P446
ANCHOR-->P785
ANCHOR-->P792
ANCHOR-->P813
ANCHOR-->P814
ANCHOR-->P815
ANCHOR-->P816
ANCHOR-->P818
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P908
ANCHOR-->P922
ANCHOR-->P927
ANCHOR-->P938
ANCHOR-->P940
ANCHOR-->P942
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P999
ANCHOR-->P1006
ANCHOR-->P1018
ANCHOR-->P1036
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1069
ANCHOR-->P1070
ANCHOR-->P1080
ANCHOR-->P1084
ANCHOR-->P1085
ANCHOR-->P1087
ANCHOR-->P1090
ANCHOR-->P1126
ANCHOR-->P1142
ANCHOR-->P1167
ANCHOR-->P1199
ANCHOR-->P1212
ANCHOR-->P1227
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1309
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1410
ANCHOR-->P1411
ANCHOR-->P1421
ANCHOR-->P1495
ANCHOR-->P1498
ANCHOR-->P1685
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/248"
click P446 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/446"
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P813 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
click P814 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
click P815 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/815"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P818 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/818"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P908 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/908"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1085 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1085"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1421 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1685 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1685"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef mine stroke:#0969da,stroke-width:3px
classDef anchor fill:transparent,stroke:transparent,color:transparent
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176 stroke:transparent,fill:transparent,opacity:0
```

### Part 3 of 17 — dependency slice 3

```mermaid
flowchart LR
subgraph MY["My open PRs"]
direction TB
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFr…<br/>ai-approved"]
P2036["#2036 HomologicalStabilityOfGeneralLinear…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic …<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotien…<br/>awaiting-reviewer"]
P1927["#1927 TotallyDistributiveTopoi: topoi wit…<br/>ai-approved"]
P1926["#1926 LocallyPresentableCategories: local…<br/>no status label"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier de…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriente…<br/>no status label"]
P1522["#1522 GroupSchemesOverABase: multiplicati…<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic l…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck top…<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: st…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz stru…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grot…<br/>ai-approved"]
P1059["#1059 EllipticPeriods: elliptic functions…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profin…<br/>no status label"]
end
P223["#223<br/>merged"]
P779["#779<br/>merged"]
P780["#780<br/>merged"]
P785["#785<br/>merged"]
P792["#792<br/>ai-approved"]
P813["#813<br/>merged"]
P814["#814<br/>merged"]
P815["#815<br/>merged"]
P816["#816<br/>ai-approved"]
P818["#818<br/>merged"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P860["#860<br/>merged"]
P861["#861<br/>merged"]
P866["#866<br/>merged"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P870["#870<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P872["#872<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P897["#897<br/>merged"]
P898["#898<br/>merged"]
P899["#899<br/>merged"]
P908["#908<br/>merged"]
P913["#913<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P938["#938<br/>merged"]
P940["#940<br/>ai-approved"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1102["#1102<br/>merged"]
P1103["#1103<br/>merged"]
P1104["#1104<br/>merged"]
P1142["#1142<br/>merged"]
P1199["#1199<br/>merged"]
P1260["#1260<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P857-->P820
P857-->P868
P857-->P940
P857-.->P813
P857-.->P814
P857-.->P815
P857-.->P818
P857-.->P908
P857-.->P1102
P857-.->P1103
P857-.->P1104
P858-->P792
P858-->P816
P858-->P849
P858-->P853
P858-->P856
P858-->P940
P858-->P1306
P858-->P1307
P858-->P1312
P861-.->P860
P866-.->P860
P866-.->P861
P866-.->P1142
P868-->P940
P869-->P816
P869-->P849
P869-->P852
P869-->P858
P869-->P879
P869-->P940
P869-->P1306
P869-->P1307
P869-->P1312
P870-->P848
P870-->P850
P870-->P852
P870-->P853
P871-->P792
P871-->P848
P871-->P1688
P871-->P1689
P872-->P858
P873-->P792
P873-->P848
P873-->P849
P873-->P850
P873-->P852
P873-->P853
P873-->P856
P873-->P857
P873-->P858
P873-->P1688
P875-->P820
P875-->P856
P875-->P857
P875-->P858
P875-->P873
P875-.->P779
P875-.->P780
P875-.->P813
P875-.->P814
P875-.->P815
P875-.->P818
P875-.->P908
P875-.->P938
P875-.->P1199
P879-->P849
P879-->P856
P879-->P857
P879-->P858
P879-->P868
P879-->P940
P879-->P1260
P879-->P1307
P879-->P1312
P879-->P1688
P879-.->P785
P879-.->P1102
P879-.->P1103
P899-.->P897
P899-.->P898
P908-->P848
P908-->P849
P908-->P850
P908-->P851
P908-->P853
P908-->P857
P908-->P858
P908-->P868
P908-->P873
P908-->P875
P908-->P913
P908-->P922
P908-->P927
P908-->P964
P908-->P965
P908-->P1001
P908-->P1002
P908-->P1006
MORE["..."]
P223-->MORE
P1018-->MORE
P1036-->MORE
P1048-->MORE
P1411-->MORE
P1498-->MORE
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P223
ANCHOR-->P779
ANCHOR-->P780
ANCHOR-->P785
ANCHOR-->P792
ANCHOR-->P813
ANCHOR-->P814
ANCHOR-->P815
ANCHOR-->P816
ANCHOR-->P818
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P860
ANCHOR-->P861
ANCHOR-->P866
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P870
ANCHOR-->P871
ANCHOR-->P872
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P897
ANCHOR-->P898
ANCHOR-->P899
ANCHOR-->P908
ANCHOR-->P913
ANCHOR-->P922
ANCHOR-->P927
ANCHOR-->P938
ANCHOR-->P940
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1006
ANCHOR-->P1018
ANCHOR-->P1036
ANCHOR-->P1048
ANCHOR-->P1102
ANCHOR-->P1103
ANCHOR-->P1104
ANCHOR-->P1142
ANCHOR-->P1199
ANCHOR-->P1260
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1312
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P779 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/779"
click P780 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/780"
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P813 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
click P814 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/814"
click P815 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/815"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P818 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/818"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P860 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P872 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/872"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P897 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/897"
click P898 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/898"
click P899 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/899"
click P908 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/908"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1102 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1102"
click P1103 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1103"
click P1104 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1104"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef mine stroke:#0969da,stroke-width:3px
classDef anchor fill:transparent,stroke:transparent,color:transparent
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168 stroke:transparent,fill:transparent,opacity:0
```

### Part 4 of 17 — dependency slice 4

```mermaid
flowchart LR
subgraph MY["My open PRs"]
direction TB
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFr…<br/>ai-approved"]
P2036["#2036 HomologicalStabilityOfGeneralLinear…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic …<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotien…<br/>awaiting-reviewer"]
P1927["#1927 TotallyDistributiveTopoi: topoi wit…<br/>ai-approved"]
P1926["#1926 LocallyPresentableCategories: local…<br/>no status label"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier de…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriente…<br/>no status label"]
P1522["#1522 GroupSchemesOverABase: multiplicati…<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic l…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck top…<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: st…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz stru…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grot…<br/>ai-approved"]
P1059["#1059 EllipticPeriods: elliptic functions…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profin…<br/>no status label"]
end
P223["#223<br/>merged"]
P785["#785<br/>merged"]
P792["#792<br/>ai-approved"]
P816["#816<br/>ai-approved"]
P818["#818<br/>merged"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P908["#908<br/>merged"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P938["#938<br/>merged"]
P1018["#1018<br/>ai-approved"]
P1027["#1027<br/>merged"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1080["#1080<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1180["#1180<br/>ai-approved"]
P1225["#1225<br/>ai-approved"]
P1260["#1260<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P908-->P1034
P908-->P1035
P908-->P1040
P908-->P1042
P908-->P1044
P908-->P1057
P908-->P1062
P908-->P1064
P908-->P1065
P908-->P1069
P908-->P1070
P908-->P1080
P908-->P1084
P908-->P1090
P908-->P1180
P908-.->P785
P908-.->P818
P908-.->P938
P913-->P792
P913-->P848
P913-->P849
P913-->P852
P913-->P853
P913-->P856
P913-->P871
P913-->P873
P913-->P1037
P913-->P1225
P913-->P1260
P913-->P1689
P920-->P856
P920-->P858
P920-->P869
P920-->P923
P920-->P1037
P920-->P1689
P922-->P820
P922-->P858
P922-->P875
P923-->P792
P923-->P853
P923-->P856
P923-->P858
P923-->P869
P923-->P879
P923-->P1034
P923-->P1310
P923-->P1312
P923-->P1688
P923-->P1689
P924-->P792
P924-->P850
P924-->P853
P924-->P856
P924-->P858
P924-->P871
P924-->P929
P924-->P1037
P924-->P1167
P924-->P1688
P924-->P1689
P924-.->P1126
P925-->P792
P925-->P856
P925-->P858
P925-->P871
P925-->P924
P925-->P1037
P925-->P1167
P925-->P1688
P925-.->P1027
P925-.->P1126
P927-->P816
P927-->P820
P927-->P875
P927-->P922
P927-->P1688
P928-->P848
P928-->P849
P928-->P856
P928-->P879
P928-->P913
P928-->P1037
P929-->P849
P929-->P850
P929-->P856
P929-->P858
P929-->P873
P929-->P913
P931-->P792
P931-->P848
P931-->P856
P931-->P871
P931-->P873
P931-->P875
P931-->P924
P931-->P925
P931-->P928
P931-->P1037
P931-->P1312
MORE["..."]
P223-->MORE
P1018-->MORE
P1036-->MORE
P1048-->MORE
P1411-->MORE
P1498-->MORE
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P223
ANCHOR-->P785
ANCHOR-->P792
ANCHOR-->P816
ANCHOR-->P818
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P856
ANCHOR-->P858
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P908
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P938
ANCHOR-->P1018
ANCHOR-->P1027
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1069
ANCHOR-->P1070
ANCHOR-->P1080
ANCHOR-->P1084
ANCHOR-->P1090
ANCHOR-->P1126
ANCHOR-->P1167
ANCHOR-->P1180
ANCHOR-->P1225
ANCHOR-->P1260
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P818 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/818"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P908 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/908"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef mine stroke:#0969da,stroke-width:3px
classDef anchor fill:transparent,stroke:transparent,color:transparent
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167 stroke:transparent,fill:transparent,opacity:0
```

### Part 5 of 17 — dependency slice 5

```mermaid
flowchart LR
subgraph MY["My open PRs"]
direction TB
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFr…<br/>ai-approved"]
P2036["#2036 HomologicalStabilityOfGeneralLinear…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic …<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotien…<br/>awaiting-reviewer"]
P1927["#1927 TotallyDistributiveTopoi: topoi wit…<br/>ai-approved"]
P1926["#1926 LocallyPresentableCategories: local…<br/>no status label"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier de…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriente…<br/>no status label"]
P1522["#1522 GroupSchemesOverABase: multiplicati…<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic l…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck top…<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: st…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz stru…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grot…<br/>ai-approved"]
P1059["#1059 EllipticPeriods: elliptic functions…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profin…<br/>no status label"]
end
P223["#223<br/>merged"]
P792["#792<br/>ai-approved"]
P813["#813<br/>merged"]
P816["#816<br/>ai-approved"]
P818["#818<br/>merged"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P870["#870<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P908["#908<br/>merged"]
P913["#913<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P938["#938<br/>merged"]
P940["#940<br/>ai-approved"]
P942["#942<br/>merged"]
P948["#948<br/>merged"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P968["#968<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1075["#1075<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1090["#1090<br/>ai-approved"]
P1142["#1142<br/>merged"]
P1180["#1180<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1287["#1287<br/>merged"]
P1410["#1410<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1652["#1652<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P931-->P1688
P933-->P792
P933-->P848
P933-->P849
P933-->P850
P933-->P852
P933-->P853
P933-->P856
P933-->P871
P933-->P913
P933-->P931
P936-->P1212
P936-.->P942
P936-.->P948
P936-.->P1077
P936-.->P1142
P936-.->P1287
P938-->P848
P938-->P849
P938-->P850
P938-->P852
P938-->P856
P938-->P858
P938-->P870
P938-->P871
P938-->P873
P938-->P875
P938-->P879
P938-->P913
P938-->P922
P938-->P924
P938-->P928
P938-->P929
P938-->P931
P938-->P940
P938-->P965
P938-->P966
P938-->P999
P938-->P1001
P938-->P1002
P938-->P1005
P938-->P1006
P938-->P1007
P938-->P1017
P938-->P1021
P938-->P1037
P938-->P1040
P938-->P1057
P938-->P1064
P938-->P1069
P938-->P1075
P938-->P1090
P938-->P1180
P938-.->P813
P938-.->P818
P938-.->P908
P940-->P816
P940-.->P1410
P942-.->P948
P942-.->P1077
P942-.->P1652
P948-.->P1077
P964-->P820
P964-->P922
P964-->P965
P965-->P820
P965-->P875
P965-->P922
P965-->P927
P966-->P792
P966-->P848
P966-->P849
P966-->P852
P966-->P853
P966-->P858
P966-->P879
P966-->P913
P966-->P933
P968-->P854
P968-->P856
P968-->P858
P968-->P869
P968-->P871
P968-->P879
P968-->P913
P968-->P923
P968-->P924
P968-->P928
P968-->P940
P968-->P1689
P970-->P849
P970-->P850
P970-->P852
P970-->P856
P970-->P879
P970-->P923
P970-->P928
P970-->P931
P970-->P933
P999-->P792
MORE["..."]
P223-->MORE
P1018-->MORE
P1036-->MORE
P1048-->MORE
P1411-->MORE
P1498-->MORE
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P223
ANCHOR-->P792
ANCHOR-->P813
ANCHOR-->P816
ANCHOR-->P818
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P858
ANCHOR-->P869
ANCHOR-->P870
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P908
ANCHOR-->P913
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P927
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P936
ANCHOR-->P938
ANCHOR-->P940
ANCHOR-->P942
ANCHOR-->P948
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P968
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1017
ANCHOR-->P1018
ANCHOR-->P1021
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1040
ANCHOR-->P1048
ANCHOR-->P1057
ANCHOR-->P1064
ANCHOR-->P1069
ANCHOR-->P1075
ANCHOR-->P1077
ANCHOR-->P1090
ANCHOR-->P1142
ANCHOR-->P1180
ANCHOR-->P1212
ANCHOR-->P1287
ANCHOR-->P1410
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1652
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P813 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P818 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/818"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P908 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/908"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P968 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/968"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1287 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1287"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1652 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1652"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef mine stroke:#0969da,stroke-width:3px
classDef anchor fill:transparent,stroke:transparent,color:transparent
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176 stroke:transparent,fill:transparent,opacity:0
```
The displayed graph contains 220 PRs through depth 4, with 1695 dependency edges. It omits 7 PRs beyond the displayed depth; **...** marks branches that continue.
