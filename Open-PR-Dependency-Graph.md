# Open PR dependency graph

This graph traces the dependency declarations of the open PRs listed on the [My open pull requests](My-Open-Pull-Requests) page, recursively through every referenced PR until terminal PRs are reached. It includes merged and closed suppliers where they are named in a dependency declaration. All **20 of your PRs** are grouped at the far left; supplier PRs fan out to the right. To stay within GitHub's 500-edge diagram limit, the graph is divided into parts; each part keeps your PRs together on the left and shows a slice of the declared dependencies. Dashed arrows mark dependencies checked complete in the description or already merged. Click a PR node to open it. Labels reflect GitHub state as of 2026-11-11; **ai-approved** takes precedence over **awaiting-reviewer**.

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

### Part 1 of 18 — dependency slice 1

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
P617["#617<br/>awaiting-reviewer"]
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
P1019["#1019<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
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
P1124["#1124<br/>merged"]
P1126["#1126<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1215["#1215<br/>merged"]
P1332["#1332<br/>merged"]
P1334["#1334<br/>merged"]
P1688["#1688<br/>ai-approved"]
P223-.->P1124
P248-.->P192
P248-.->P245
P248-.->P286
P446-->P717
P446-.->P219
P446-.->P447
P446-.->P599
P447-.->P1332
P447-.->P1334
P617-.->P1215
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
ANCHOR-->P617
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
ANCHOR-->P1019
ANCHOR-->P1043
ANCHOR-->P1044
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
ANCHOR-->P1124
ANCHOR-->P1126
ANCHOR-->P1167
ANCHOR-->P1215
ANCHOR-->P1332
ANCHOR-->P1334
ANCHOR-->P1688
click P192 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/192"
click P219 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/219"
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P245 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/245"
click P248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/248"
click P286 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/286"
click P446 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/446"
click P447 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/447"
click P599 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/599"
click P617 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/617"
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
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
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
click P1124 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1124"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1332 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1332"
click P1334 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1334"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165 stroke:transparent,fill:transparent,opacity:0
```

### Part 2 of 18 — dependency slice 2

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
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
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
P1421["#1421<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1685["#1685<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P818-->P816
P818-->P820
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
ANCHOR["layout"]
P2038-->ANCHOR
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
ANCHOR-->P1042
ANCHOR-->P1044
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
ANCHOR-->P1421
ANCHOR-->P1495
ANCHOR-->P1685
ANCHOR-->P1688
ANCHOR-->P1689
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
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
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
click P1421 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162 stroke:transparent,fill:transparent,opacity:0
```

### Part 3 of 18 — dependency slice 3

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
P1102["#1102<br/>merged"]
P1103["#1103<br/>merged"]
P1104["#1104<br/>merged"]
P1142["#1142<br/>merged"]
P1199["#1199<br/>merged"]
P1260["#1260<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1410["#1410<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P856-.->P1199
P856-.->P1410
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
ANCHOR["layout"]
P2038-->ANCHOR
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
ANCHOR-->P1102
ANCHOR-->P1103
ANCHOR-->P1104
ANCHOR-->P1142
ANCHOR-->P1199
ANCHOR-->P1260
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1312
ANCHOR-->P1410
ANCHOR-->P1688
ANCHOR-->P1689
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
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154 stroke:transparent,fill:transparent,opacity:0
```

### Part 4 of 18 — dependency slice 4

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
P1002["#1002<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1027["#1027<br/>merged"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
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
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P908-->P1002
P908-->P1006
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
ANCHOR["layout"]
P2038-->ANCHOR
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
ANCHOR-->P1002
ANCHOR-->P1006
ANCHOR-->P1027
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1037
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1044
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
ANCHOR-->P1688
ANCHOR-->P1689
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
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156 stroke:transparent,fill:transparent,opacity:0
```

### Part 5 of 18 — dependency slice 5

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
P1021["#1021<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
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
P1312["#1312<br/>ai-approved"]
P1410["#1410<br/>merged"]
P1652["#1652<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P931-->P1037
P931-->P1312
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
ANCHOR["layout"]
P2038-->ANCHOR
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
ANCHOR-->P1021
ANCHOR-->P1037
ANCHOR-->P1040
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
ANCHOR-->P1312
ANCHOR-->P1410
ANCHOR-->P1652
ANCHOR-->P1688
ANCHOR-->P1689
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
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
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
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164 stroke:transparent,fill:transparent,opacity:0
```

### Part 6 of 18 — dependency slice 6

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
P792["#792<br/>ai-approved"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1000["#1000<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1004["#1004<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1225["#1225<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1405["#1405<br/>ai-approved"]
P1504["#1504<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P970-->P933
P999-->P792
P999-->P820
P999-->P849
P999-->P850
P999-->P853
P999-->P854
P999-->P856
P999-->P858
P999-->P871
P999-->P873
P999-->P875
P999-->P879
P999-->P924
P999-->P925
P999-->P927
P999-->P929
P999-->P931
P999-->P933
P999-->P965
P999-->P966
P999-->P1040
P999-->P1062
P999-->P1312
P999-->P1688
P1000-->P848
P1000-->P849
P1000-->P852
P1000-->P853
P1000-->P858
P1000-->P879
P1000-->P966
P1000-->P1002
P1001-->P849
P1001-->P850
P1001-->P852
P1001-->P856
P1001-->P857
P1001-->P868
P1001-->P873
P1001-->P879
P1001-->P913
P1001-->P928
P1001-->P929
P1001-->P931
P1001-->P940
P1001-->P1002
P1001-->P1044
P1001-->P1062
P1002-->P849
P1002-->P850
P1002-->P854
P1002-->P856
P1002-->P857
P1002-->P868
P1002-->P873
P1002-->P875
P1002-->P879
P1002-->P913
P1002-->P929
P1002-->P940
P1002-->P965
P1002-->P1307
P1002-->P1313
P1002-->P1504
P1004-->P792
P1004-->P848
P1004-->P849
P1004-->P852
P1004-->P853
P1004-->P856
P1004-->P858
P1004-->P879
P1004-->P929
P1004-->P933
P1004-->P940
P1004-->P966
P1004-->P1000
P1004-->P1001
P1004-->P1002
P1004-->P1225
P1004-->P1405
P1005-->P792
P1005-->P848
P1005-->P849
P1005-->P852
P1005-->P853
P1005-->P856
P1005-->P857
P1005-->P858
P1005-->P869
P1005-->P871
P1005-->P873
P1005-->P875
P1005-->P879
P1005-->P913
P1005-->P920
P1005-->P923
P1005-->P924
P1005-->P925
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1000
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1004
ANCHOR-->P1005
ANCHOR-->P1040
ANCHOR-->P1044
ANCHOR-->P1062
ANCHOR-->P1225
ANCHOR-->P1307
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1405
ANCHOR-->P1504
ANCHOR-->P1688
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1004 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1004"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1405 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1405"
click P1504 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147 stroke:transparent,fill:transparent,opacity:0
```

### Part 7 of 18 — dependency slice 7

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
P792["#792<br/>ai-approved"]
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
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P879["#879<br/>ai-approved"]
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
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1000["#1000<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1171["#1171<br/>ai-approved"]
P1173["#1173<br/>ai-approved"]
P1174["#1174<br/>ai-approved"]
P1202["#1202<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1235["#1235<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1005-->P928
P1005-->P929
P1005-->P931
P1005-->P933
P1005-->P966
P1005-->P1001
P1005-->P1034
P1005-->P1037
P1005-->P1038
P1005-->P1688
P1005-->P1689
P1006-->P820
P1006-->P852
P1006-->P854
P1006-->P856
P1006-->P857
P1006-->P858
P1006-->P871
P1006-->P873
P1006-->P879
P1006-->P922
P1006-->P923
P1006-->P925
P1006-->P927
P1006-->P928
P1006-->P929
P1006-->P931
P1006-->P933
P1006-->P940
P1006-->P964
P1006-->P965
P1006-->P966
P1006-->P970
P1006-->P999
P1006-->P1001
P1006-->P1002
P1006-->P1037
P1006-->P1040
P1006-->P1062
P1006-->P1202
P1006-->P1205
P1006-->P1230
P1006-->P1235
P1006-->P1310
P1006-->P1688
P1006-->P1689
P1007-->P854
P1007-->P856
P1007-->P857
P1007-->P873
P1007-->P879
P1007-->P913
P1007-->P920
P1007-->P923
P1007-->P924
P1007-->P928
P1007-->P929
P1007-->P931
P1007-->P933
P1007-->P940
P1007-->P966
P1007-->P970
P1007-->P999
P1007-->P1001
P1007-->P1005
P1007-->P1006
P1007-->P1013
P1007-->P1306
P1007-->P1310
P1007-->P1689
P1013-->P852
P1013-->P856
P1013-->P858
P1013-->P879
P1013-->P913
P1013-->P920
P1013-->P923
P1013-->P928
P1013-->P931
P1013-->P1005
P1013-->P1037
P1013-->P1306
P1013-->P1689
P1017-->P792
P1017-->P848
P1017-->P849
P1017-->P850
P1017-->P851
P1017-->P852
P1017-->P853
P1017-->P857
P1017-->P858
P1017-->P869
P1017-->P879
P1017-->P1000
P1017-->P1171
P1017-->P1173
P1017-->P1174
P1018-->P849
P1018-->P852
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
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
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P879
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
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1000
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1017
ANCHOR-->P1018
ANCHOR-->P1034
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1040
ANCHOR-->P1062
ANCHOR-->P1171
ANCHOR-->P1173
ANCHOR-->P1174
ANCHOR-->P1202
ANCHOR-->P1205
ANCHOR-->P1230
ANCHOR-->P1235
ANCHOR-->P1306
ANCHOR-->P1310
ANCHOR-->P1688
ANCHOR-->P1689
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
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
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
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
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1171 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171"
click P1173 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1173"
click P1174 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1174"
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158 stroke:transparent,fill:transparent,opacity:0
```

### Part 8 of 18 — dependency slice 8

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
P861["#861<br/>merged"]
P866["#866<br/>merged"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P872["#872<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P968["#968<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1000["#1000<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1004["#1004<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1027["#1027<br/>merged"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1418["#1418<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1018-->P856
P1018-->P879
P1018-->P913
P1018-->P1004
P1018-->P1007
P1018-->P1013
P1018-->P1020
P1019-->P854
P1019-->P858
P1019-->P869
P1019-->P879
P1019-->P913
P1019-->P920
P1019-->P928
P1019-->P931
P1019-->P968
P1019-->P1001
P1019-->P1005
P1019-->P1013
P1019-->P1034
P1019-->P1039
P1019-->P1306
P1019-->P1307
P1019-->P1310
P1019-->P1689
P1020-->P850
P1020-->P856
P1020-->P858
P1020-->P879
P1020-->P920
P1020-->P923
P1020-->P924
P1020-->P928
P1020-->P931
P1020-->P970
P1020-->P999
P1020-->P1005
P1020-->P1006
P1020-->P1007
P1020-->P1013
P1020-->P1034
P1020-->P1037
P1020-->P1062
P1020-->P1312
P1020-->P1689
P1021-->P848
P1021-->P849
P1021-->P850
P1021-->P851
P1021-->P852
P1021-->P853
P1021-->P857
P1021-->P858
P1021-->P869
P1021-->P879
P1021-->P924
P1021-->P929
P1021-->P940
P1021-->P966
P1021-->P1000
P1021-->P1001
P1021-->P1002
P1021-->P1017
P1021-->P1043
P1021-->P1062
P1021-->P1313
P1021-->P1418
P1021-.->P1199
P1027-.->P861
P1027-.->P866
P1034-->P858
P1034-->P872
P1034-->P1312
P1034-->P1689
P1035-->P848
P1035-->P854
P1035-->P858
P1035-->P871
P1035-->P913
P1035-->P933
P1035-->P1005
P1035-->P1034
P1035-->P1307
P1035-->P1312
P1035-->P1688
P1035-->P1689
P1036-->P849
P1036-->P852
P1036-->P856
P1036-->P879
P1036-->P913
P1036-->P928
P1036-->P931
P1036-->P966
P1036-->P970
P1036-->P1004
P1036-->P1006
P1036-->P1007
P1036-->P1018
P1036-->P1020
ANCHOR["layout"]
P2038-->ANCHOR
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
ANCHOR-->P861
ANCHOR-->P866
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P872
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P966
ANCHOR-->P968
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1000
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1004
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1017
ANCHOR-->P1018
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1021
ANCHOR-->P1027
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1039
ANCHOR-->P1043
ANCHOR-->P1062
ANCHOR-->P1199
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1418
ANCHOR-->P1688
ANCHOR-->P1689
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
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P872 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/872"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P968 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/968"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1004 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1004"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159 stroke:transparent,fill:transparent,opacity:0
```

### Part 9 of 18 — dependency slice 9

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
P792["#792<br/>ai-approved"]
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
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P942["#942<br/>merged"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P1000["#1000<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1004["#1004<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1046["#1046<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1056["#1056<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1075["#1075<br/>ai-approved"]
P1081["#1081<br/>ai-approved"]
P1167["#1167<br/>ai-approved"]
P1182["#1182<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1320["#1320<br/>merged"]
P1418["#1418<br/>ai-approved"]
P1430["#1430<br/>ai-approved"]
P1470["#1470<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1037-->P792
P1037-->P856
P1037-->P871
P1037-->P1167
P1037-->P1688
P1038-->P792
P1038-->P848
P1038-->P849
P1038-->P871
P1038-->P933
P1038-->P966
P1038-->P1037
P1039-->P854
P1039-->P924
P1039-->P1306
P1039-->P1309
P1040-->P848
P1040-->P849
P1040-->P850
P1040-->P856
P1040-->P873
P1040-->P875
P1040-->P924
P1040-->P929
P1040-->P931
P1040-->P965
P1042-->P857
P1042-->P868
P1043-->P792
P1043-->P851
P1043-->P854
P1043-->P1002
P1043-->P1039
P1043-->P1212
P1043-->P1418
P1043-->P1430
P1043-->P1470
P1043-.->P1320
P1044-->P857
P1044-->P858
P1044-->P868
P1044-->P875
P1044-->P879
P1044-->P940
P1044-->P1042
P1044-.->P942
P1046-->P849
P1046-->P851
P1046-->P852
P1046-->P879
P1046-->P913
P1046-->P929
P1046-->P1002
P1046-->P1017
P1046-->P1021
P1046-->P1043
P1048-->P848
P1048-->P849
P1048-->P850
P1048-->P852
P1048-->P856
P1048-->P871
P1048-->P873
P1048-->P879
P1048-->P913
P1048-->P920
P1048-->P923
P1048-->P931
P1048-->P933
P1048-->P970
P1048-->P1004
P1048-->P1006
P1048-->P1007
P1048-->P1034
P1048-->P1062
P1048-->P1075
P1048-->P1081
P1048-->P1182
P1053-->P792
P1053-->P848
P1053-->P849
P1053-->P852
P1053-->P853
P1053-->P858
P1053-->P879
P1053-->P913
P1053-->P933
P1053-->P966
P1053-->P1000
P1053-->P1002
P1053-->P1005
P1053-->P1038
P1056-->P848
P1056-->P857
P1057-->P857
P1057-->P868
P1057-->P1042
P1057-->P1044
P1058-->P850
P1059-->P913
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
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
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P942
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P1000
ANCHOR-->P1002
ANCHOR-->P1004
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1017
ANCHOR-->P1021
ANCHOR-->P1034
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1039
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1043
ANCHOR-->P1044
ANCHOR-->P1046
ANCHOR-->P1048
ANCHOR-->P1053
ANCHOR-->P1056
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1075
ANCHOR-->P1081
ANCHOR-->P1167
ANCHOR-->P1182
ANCHOR-->P1212
ANCHOR-->P1306
ANCHOR-->P1309
ANCHOR-->P1320
ANCHOR-->P1418
ANCHOR-->P1430
ANCHOR-->P1470
ANCHOR-->P1688
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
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
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1004 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1004"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1046 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1056 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1081 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1081"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1182 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1182"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162 stroke:transparent,fill:transparent,opacity:0
```

### Part 10 of 18 — dependency slice 10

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
P792["#792<br/>ai-approved"]
P816["#816<br/>ai-approved"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1066["#1066<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1080["#1080<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1706["#1706<br/>merged"]
P1059-.->P1706
P1060-->P1227
P1061-->P929
P1061-->P1313
P1062-->P816
P1062-->P820
P1062-->P849
P1062-->P852
P1062-->P856
P1062-->P857
P1062-->P858
P1062-->P868
P1062-->P869
P1062-->P875
P1062-->P879
P1062-->P923
P1062-->P940
P1062-->P966
P1062-->P1002
P1062-->P1042
P1062-->P1044
P1062-->P1057
P1062-->P1307
P1062-->P1310
P1062-->P1312
P1062-->P1313
P1063-->P792
P1063-->P851
P1063-->P856
P1063-->P924
P1063-->P925
P1063-->P931
P1063-->P999
P1063-->P1037
P1063-->P1688
P1064-->P849
P1064-->P853
P1064-->P854
P1064-->P857
P1064-->P868
P1064-->P875
P1064-->P879
P1064-->P913
P1064-->P940
P1064-->P966
P1064-->P1035
P1064-->P1040
P1064-->P1044
P1064-->P1057
P1064-->P1062
P1064-->P1065
P1064-->P1070
P1064-->P1080
P1065-->P857
P1065-->P868
P1065-->P1042
P1065-->P1044
P1065-->P1057
P1066-->P856
P1066-->P858
P1066-->P920
P1066-->P923
P1066-->P928
P1066-->P931
P1066-->P1005
P1066-->P1007
P1066-->P1013
P1066-->P1019
P1066-->P1020
P1066-->P1034
P1066-->P1039
P1066-->P1062
P1066-->P1306
P1066-->P1307
P1066-->P1689
P1069-->P792
P1069-->P816
P1069-->P848
P1069-->P849
P1069-->P853
P1069-->P868
P1069-->P871
P1069-->P875
P1069-->P879
P1069-->P928
P1069-->P933
P1069-->P940
P1069-->P965
P1069-->P966
P1069-->P1005
P1069-->P1038
P1069-->P1040
P1069-->P1053
P1069-->P1062
P1069-->P1064
P1069-->P1080
P1070-->P820
P1070-->P857
P1070-->P868
P1070-->P875
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P816
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P999
ANCHOR-->P1002
ANCHOR-->P1005
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1039
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1053
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1063
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1066
ANCHOR-->P1069
ANCHOR-->P1070
ANCHOR-->P1080
ANCHOR-->P1227
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->P1706
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1066 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1066"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1706 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1706"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163 stroke:transparent,fill:transparent,opacity:0
```

### Part 11 of 18 — dependency slice 11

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
P792["#792<br/>ai-approved"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P860["#860<br/>merged"]
P861["#861<br/>merged"]
P866["#866<br/>merged"]
P868["#868<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1066["#1066<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1071["#1071<br/>ai-approved"]
P1075["#1075<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1080["#1080<br/>ai-approved"]
P1081["#1081<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1085["#1085<br/>ai-approved"]
P1087["#1087<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1070-->P879
P1070-->P940
P1070-->P1042
P1070-->P1044
P1070-->P1057
P1070-->P1065
P1070-->P1310
P1071-->P856
P1071-->P858
P1071-->P879
P1071-->P913
P1071-->P920
P1071-->P923
P1071-->P928
P1071-->P931
P1071-->P970
P1071-->P1005
P1071-->P1007
P1071-->P1013
P1071-->P1020
P1071-->P1034
P1071-->P1062
P1071-->P1066
P1071-->P1306
P1071-->P1312
P1071-->P1689
P1075-->P792
P1075-->P848
P1075-->P849
P1075-->P850
P1075-->P852
P1075-->P853
P1075-->P856
P1075-->P858
P1075-->P879
P1075-->P920
P1075-->P923
P1075-->P928
P1075-->P931
P1075-->P933
P1075-->P970
P1075-->P999
P1075-->P1001
P1075-->P1005
P1075-->P1006
P1075-->P1007
P1075-->P1013
P1075-->P1019
P1075-->P1020
P1075-->P1034
P1075-->P1037
P1075-->P1062
P1075-->P1066
P1075-->P1071
P1075-->P1689
P1077-.->P860
P1077-.->P861
P1077-.->P866
P1080-->P820
P1080-->P857
P1080-->P868
P1080-->P875
P1080-->P922
P1080-->P1042
P1080-->P1044
P1080-->P1057
P1080-->P1062
P1080-->P1065
P1080-->P1070
P1081-->P854
P1081-->P856
P1081-->P871
P1081-->P879
P1081-->P920
P1081-->P923
P1081-->P924
P1081-->P925
P1081-->P931
P1081-->P966
P1081-->P999
P1081-->P1006
P1081-->P1007
P1081-->P1019
P1081-->P1021
P1081-->P1034
P1081-->P1038
P1081-->P1062
P1081-->P1075
P1081-->P1084
P1081-->P1085
P1081-->P1087
P1081-->P1090
P1081-->P1688
P1081-->P1689
P1084-->P820
P1084-->P849
P1084-->P852
P1084-->P853
P1084-->P857
P1084-->P875
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P860
ANCHOR-->P861
ANCHOR-->P866
ANCHOR-->P868
ANCHOR-->P871
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P928
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1001
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1021
ANCHOR-->P1034
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1065
ANCHOR-->P1066
ANCHOR-->P1070
ANCHOR-->P1071
ANCHOR-->P1075
ANCHOR-->P1077
ANCHOR-->P1080
ANCHOR-->P1081
ANCHOR-->P1084
ANCHOR-->P1085
ANCHOR-->P1087
ANCHOR-->P1090
ANCHOR-->P1306
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1688
ANCHOR-->P1689
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P860 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1066 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1066"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1071 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1071"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1081 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1081"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1085 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1085"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163 stroke:transparent,fill:transparent,opacity:0
```

### Part 12 of 18 — dependency slice 12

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
P792["#792<br/>ai-approved"]
P816["#816<br/>ai-approved"]
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P861["#861<br/>merged"]
P866["#866<br/>merged"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1080["#1080<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1085["#1085<br/>ai-approved"]
P1087["#1087<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1137["#1137<br/>merged"]
P1142["#1142<br/>merged"]
P1145["#1145<br/>ai-approved"]
P1149["#1149<br/>ai-approved"]
P1154["#1154<br/>ai-approved"]
P1155["#1155<br/>ai-approved"]
P1158["#1158<br/>ai-approved"]
P1167["#1167<br/>ai-approved"]
P1171["#1171<br/>ai-approved"]
P1172["#1172<br/>ai-approved"]
P1173["#1173<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
P1209["#1209<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1235["#1235<br/>ai-approved"]
P1272["#1272<br/>ai-approved"]
P1320["#1320<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1084-->P879
P1084-->P922
P1084-->P933
P1084-->P966
P1084-->P1005
P1084-->P1038
P1084-->P1053
P1084-->P1062
P1084-->P1064
P1084-->P1069
P1084-->P1080
P1085-->P792
P1085-->P816
P1085-->P820
P1085-->P848
P1085-->P933
P1085-->P966
P1085-->P1005
P1085-->P1038
P1085-->P1042
P1085-->P1053
P1085-->P1069
P1085-->P1084
P1087-->P871
P1087-->P913
P1087-->P925
P1087-->P929
P1087-->P999
P1087-->P1006
P1087-->P1035
P1087-->P1040
P1087-->P1053
P1087-->P1062
P1087-->P1069
P1087-->P1084
P1087-->P1085
P1087-->P1689
P1090-->P792
P1090-->P820
P1090-->P849
P1090-->P852
P1090-->P858
P1090-->P871
P1090-->P873
P1090-->P875
P1090-->P879
P1090-->P922
P1090-->P927
P1090-->P965
P1090-->P966
P1090-->P999
P1090-->P1006
P1090-->P1040
P1090-->P1053
P1090-->P1062
P1090-->P1084
P1090-->P1085
P1090-->P1087
P1090-->P1205
P1090-->P1209
P1090-->P1230
P1090-->P1235
P1090-->P1688
P1090-->P1689
P1142-.->P861
P1145-->P854
P1145-->P1037
P1149-->P1145
P1149-.->P861
P1149-.->P1137
P1154-->P850
P1155-->P1145
P1155-->P1149
P1155-.->P866
P1158-->P854
P1158-->P925
P1158-->P936
P1158-->P1155
P1158-.->P861
P1158-.->P866
P1158-.->P1077
P1167-.->P1126
P1167-.->P1320
P1171-->P792
P1171-->P849
P1171-->P850
P1171-->P851
P1171-->P852
P1171-->P858
P1171-->P869
P1171-->P879
P1171-->P929
P1171-->P1040
P1171-->P1167
P1171-->P1272
P1171-.->P1126
P1172-->P1167
P1172-->P1171
P1172-.->P1126
P1173-->P849
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P816
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P854
ANCHOR-->P858
ANCHOR-->P861
ANCHOR-->P866
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P922
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P929
ANCHOR-->P933
ANCHOR-->P936
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P999
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1035
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1053
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1069
ANCHOR-->P1077
ANCHOR-->P1080
ANCHOR-->P1084
ANCHOR-->P1085
ANCHOR-->P1087
ANCHOR-->P1090
ANCHOR-->P1126
ANCHOR-->P1137
ANCHOR-->P1142
ANCHOR-->P1145
ANCHOR-->P1149
ANCHOR-->P1154
ANCHOR-->P1155
ANCHOR-->P1158
ANCHOR-->P1167
ANCHOR-->P1171
ANCHOR-->P1172
ANCHOR-->P1173
ANCHOR-->P1205
ANCHOR-->P1209
ANCHOR-->P1230
ANCHOR-->P1235
ANCHOR-->P1272
ANCHOR-->P1320
ANCHOR-->P1688
ANCHOR-->P1689
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1085 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1085"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1137 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1137"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1145 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1145"
click P1149 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1149"
click P1154 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1154"
click P1155 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1155"
click P1158 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1171 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171"
click P1172 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172"
click P1173 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1173"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1272 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1272"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164 stroke:transparent,fill:transparent,opacity:0
```

### Part 13 of 18 — dependency slice 13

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
P792["#792<br/>ai-approved"]
P820["#820<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P899["#899<br/>merged"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P964["#964<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1046["#1046<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1056["#1056<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1071["#1071<br/>ai-approved"]
P1075["#1075<br/>ai-approved"]
P1081["#1081<br/>ai-approved"]
P1084["#1084<br/>ai-approved"]
P1087["#1087<br/>ai-approved"]
P1090["#1090<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1154["#1154<br/>ai-approved"]
P1167["#1167<br/>ai-approved"]
P1171["#1171<br/>ai-approved"]
P1172["#1172<br/>ai-approved"]
P1173["#1173<br/>ai-approved"]
P1174["#1174<br/>ai-approved"]
P1175["#1175<br/>ai-approved"]
P1180["#1180<br/>ai-approved"]
P1182["#1182<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1202["#1202<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1472["#1472<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1173-->P851
P1173-->P852
P1173-->P853
P1173-->P858
P1173-->P869
P1173-->P1167
P1173-->P1171
P1174-->P792
P1174-->P849
P1174-->P850
P1174-->P851
P1174-->P858
P1174-->P869
P1174-->P924
P1174-->P929
P1174-->P1167
P1174-->P1171
P1174-->P1173
P1174-.->P1126
P1175-->P792
P1175-->P850
P1175-->P851
P1175-->P1154
P1175-->P1167
P1175-->P1171
P1175-->P1172
P1175-->P1173
P1175-->P1174
P1175-->P1472
P1175-->P1495
P1175-.->P1126
P1180-->P792
P1180-->P854
P1180-->P856
P1180-->P857
P1180-->P858
P1180-->P871
P1180-->P879
P1180-->P913
P1180-->P923
P1180-->P924
P1180-->P925
P1180-->P931
P1180-->P964
P1180-->P999
P1180-->P1006
P1180-->P1007
P1180-->P1018
P1180-->P1019
P1180-->P1020
P1180-->P1034
P1180-->P1036
P1180-->P1037
P1180-->P1046
P1180-->P1048
P1180-->P1062
P1180-->P1063
P1180-->P1071
P1180-->P1075
P1180-->P1081
P1180-->P1084
P1180-->P1171
P1180-->P1182
P1180-->P1202
P1180-->P1310
P1180-->P1688
P1180-->P1689
P1180-.->P1126
P1182-->P856
P1182-->P871
P1182-->P920
P1182-->P923
P1182-->P1006
P1182-->P1019
P1182-->P1034
P1182-->P1035
P1182-->P1062
P1182-->P1075
P1182-->P1081
P1182-->P1087
P1182-->P1090
P1182-->P1688
P1182-->P1689
P1199-.->P899
P1202-->P856
P1202-->P1034
P1202-->P1056
P1202-->P1688
P1202-->P1689
P1205-->P820
P1205-->P857
P1205-->P879
P1205-->P922
P1205-->P927
P1205-->P940
P1205-->P964
P1205-->P1002
P1205-->P1044
P1205-->P1062
P1205-->P1070
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P820
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P879
ANCHOR-->P899
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P940
ANCHOR-->P964
ANCHOR-->P999
ANCHOR-->P1002
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1018
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1044
ANCHOR-->P1046
ANCHOR-->P1048
ANCHOR-->P1056
ANCHOR-->P1062
ANCHOR-->P1063
ANCHOR-->P1070
ANCHOR-->P1071
ANCHOR-->P1075
ANCHOR-->P1081
ANCHOR-->P1084
ANCHOR-->P1087
ANCHOR-->P1090
ANCHOR-->P1126
ANCHOR-->P1154
ANCHOR-->P1167
ANCHOR-->P1171
ANCHOR-->P1172
ANCHOR-->P1173
ANCHOR-->P1174
ANCHOR-->P1175
ANCHOR-->P1180
ANCHOR-->P1182
ANCHOR-->P1199
ANCHOR-->P1202
ANCHOR-->P1205
ANCHOR-->P1310
ANCHOR-->P1472
ANCHOR-->P1495
ANCHOR-->P1688
ANCHOR-->P1689
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P899 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/899"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1046 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1056 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1071 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1071"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1081 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1081"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1154 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1154"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1171 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171"
click P1172 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172"
click P1173 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1173"
click P1174 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1174"
click P1175 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175"
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1182 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1182"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1472 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1472"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168 stroke:transparent,fill:transparent,opacity:0
```

### Part 14 of 18 — dependency slice 14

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
P792["#792<br/>ai-approved"]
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
P869["#869<br/>ai-approved"]
P870["#870<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P942["#942<br/>merged"]
P948["#948<br/>merged"]
P964["#964<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1142["#1142<br/>merged"]
P1175["#1175<br/>ai-approved"]
P1202["#1202<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
P1208["#1208<br/>ai-approved"]
P1209["#1209<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1222["#1222<br/>ai-approved"]
P1225["#1225<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1232["#1232<br/>ai-approved"]
P1235["#1235<br/>ai-approved"]
P1248["#1248<br/>ai-approved"]
P1260["#1260<br/>ai-approved"]
P1266["#1266<br/>ai-approved"]
P1272["#1272<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1285["#1285<br/>ai-approved"]
P1287["#1287<br/>merged"]
P1302["#1302<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1652["#1652<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1205-->P1310
P1208-->P848
P1208-->P849
P1208-->P850
P1208-->P856
P1208-->P870
P1208-->P929
P1208-->P1002
P1208-->P1040
P1208-->P1062
P1208-->P1313
P1209-->P820
P1209-->P940
P1209-->P964
P1209-->P1034
P1209-->P1044
P1209-->P1062
P1209-->P1205
P1212-->P1227
P1212-.->P1142
P1222-->P792
P1222-->P851
P1222-->P999
P1222-->P1175
P1225-->P848
P1225-->P849
P1225-->P852
P1225-->P853
P1227-.->P942
P1227-.->P1142
P1229-->P853
P1229-->P1212
P1229-->P1227
P1229-.->P1142
P1230-->P820
P1230-->P875
P1230-->P922
P1230-->P927
P1230-->P965
P1230-->P1062
P1230-->P1205
P1230-->P1209
P1230-->P1227
P1230-->P1688
P1232-->P848
P1232-->P849
P1232-->P852
P1232-->P853
P1232-->P879
P1232-->P1225
P1235-->P820
P1235-->P850
P1235-->P857
P1235-->P879
P1235-->P927
P1235-->P965
P1235-->P1040
P1235-->P1062
P1235-->P1202
P1235-->P1205
P1235-->P1209
P1235-->P1230
P1235-->P1313
P1235-->P1688
P1248-->P792
P1248-->P1212
P1248-->P1227
P1248-->P1229
P1248-.->P1142
P1260-->P940
P1260-->P1306
P1260-->P1689
P1266-->P851
P1266-->P1212
P1272-->P856
P1272-->P858
P1272-->P869
P1272-->P1306
P1281-->P851
P1281-->P857
P1281-->P858
P1281-->P1044
P1281-->P1212
P1281-->P1227
P1281-->P1229
P1281-->P1248
P1281-->P1266
P1281-->P1302
P1281-.->P1142
P1285-->P848
P1285-->P852
P1285-->P853
P1285-->P870
P1285-->P936
P1285-->P1747
P1285-.->P1077
P1287-.->P942
P1287-.->P948
P1287-.->P1077
P1287-.->P1652
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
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
ANCHOR-->P869
ANCHOR-->P870
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P922
ANCHOR-->P927
ANCHOR-->P929
ANCHOR-->P936
ANCHOR-->P940
ANCHOR-->P942
ANCHOR-->P948
ANCHOR-->P964
ANCHOR-->P965
ANCHOR-->P999
ANCHOR-->P1002
ANCHOR-->P1034
ANCHOR-->P1040
ANCHOR-->P1044
ANCHOR-->P1062
ANCHOR-->P1077
ANCHOR-->P1142
ANCHOR-->P1175
ANCHOR-->P1202
ANCHOR-->P1205
ANCHOR-->P1208
ANCHOR-->P1209
ANCHOR-->P1212
ANCHOR-->P1222
ANCHOR-->P1225
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1230
ANCHOR-->P1232
ANCHOR-->P1235
ANCHOR-->P1248
ANCHOR-->P1260
ANCHOR-->P1266
ANCHOR-->P1272
ANCHOR-->P1281
ANCHOR-->P1285
ANCHOR-->P1287
ANCHOR-->P1302
ANCHOR-->P1306
ANCHOR-->P1310
ANCHOR-->P1313
ANCHOR-->P1652
ANCHOR-->P1688
ANCHOR-->P1689
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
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
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1175 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175"
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1208 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1222 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1232 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1232"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1248"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1266 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266"
click P1272 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1272"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1285 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1285"
click P1287 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1287"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159 stroke:transparent,fill:transparent,opacity:0
```

### Part 15 of 18 — dependency slice 15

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
P447["#447<br/>merged"]
P617["#617<br/>awaiting-reviewer"]
P792["#792<br/>ai-approved"]
P816["#816<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P870["#870<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1126["#1126<br/>merged"]
P1142["#1142<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1171["#1171<br/>ai-approved"]
P1172["#1172<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1212["#1212<br/>ai-approved"]
P1215["#1215<br/>merged"]
P1225["#1225<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1248["#1248<br/>ai-approved"]
P1260["#1260<br/>ai-approved"]
P1266["#1266<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1285["#1285<br/>ai-approved"]
P1287["#1287<br/>merged"]
P1302["#1302<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1314["#1314<br/>ai-approved · awaiting-author"]
P1332["#1332<br/>merged"]
P1334["#1334<br/>merged"]
P1351["#1351<br/>ai-approved"]
P1360["#1360<br/>ai-approved"]
P1364["#1364<br/>ai-approved"]
P1375["#1375<br/>ai-approved"]
P1391["#1391<br/>ai-approved"]
P1405["#1405<br/>ai-approved"]
P1410["#1410<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1418["#1418<br/>ai-approved"]
P1421["#1421<br/>ai-approved"]
P1424["#1424<br/>ai-approved"]
P1663["#1663<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1287-.->P1663
P1302-->P1212
P1302-->P1227
P1302-->P1229
P1302-->P1248
P1302-.->P1142
P1306-->P1689
P1307-->P940
P1307-->P1212
P1307-->P1306
P1307-->P1688
P1307-->P1689
P1307-.->P1142
P1309-->P1306
P1310-->P816
P1310-->P857
P1310-->P940
P1310-->P1306
P1310-->P1307
P1310-->P1309
P1312-->P940
P1312-->P1307
P1312-->P1310
P1312-->P1688
P1312-->P1689
P1313-->P848
P1313-->P1229
P1313-->P1281
P1313-.->P1199
P1334-.->P447
P1334-.->P1332
P1351-->P857
P1351-->P868
P1351-->P1044
P1351-->P1057
P1351-->P1065
P1351-->P1229
P1351-->P1281
P1351-->P1314
P1360-->P940
P1360-->P1002
P1360-->P1021
P1360-->P1043
P1360-.->P1199
P1364-->P857
P1364-->P940
P1364-->P1002
P1364-->P1043
P1364-->P1044
P1364-->P1062
P1364-->P1064
P1375-->P848
P1375-->P853
P1375-->P857
P1375-->P870
P1375-->P1285
P1375-->P1307
P1375-.->P223
P1375-.->P1077
P1391-->P851
P1391-->P925
P1391-->P1063
P1391-->P1172
P1391-->P1314
P1405-->P792
P1405-->P848
P1405-->P849
P1405-->P850
P1405-->P851
P1405-->P853
P1405-->P879
P1405-->P929
P1405-->P933
P1405-->P966
P1405-->P1017
P1405-->P1171
P1405-->P1225
P1410-->P1411
P1410-.->P1215
P1411-->P617
P1418-->P792
P1418-->P851
P1418-->P858
P1418-->P869
P1418-->P871
P1418-->P924
P1418-->P1212
P1418-->P1227
P1418-->P1229
P1418-->P1248
P1418-->P1260
P1418-->P1266
P1418-->P1281
P1418-->P1302
P1418-->P1306
P1421-->P1167
P1421-.->P1126
P1424-->P848
P1424-->P853
P1424-->P999
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P223
ANCHOR-->P447
ANCHOR-->P617
ANCHOR-->P792
ANCHOR-->P816
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P853
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P870
ANCHOR-->P871
ANCHOR-->P879
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P929
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P966
ANCHOR-->P999
ANCHOR-->P1002
ANCHOR-->P1017
ANCHOR-->P1021
ANCHOR-->P1043
ANCHOR-->P1044
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1063
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1077
ANCHOR-->P1126
ANCHOR-->P1142
ANCHOR-->P1167
ANCHOR-->P1171
ANCHOR-->P1172
ANCHOR-->P1199
ANCHOR-->P1212
ANCHOR-->P1215
ANCHOR-->P1225
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1248
ANCHOR-->P1260
ANCHOR-->P1266
ANCHOR-->P1281
ANCHOR-->P1285
ANCHOR-->P1287
ANCHOR-->P1302
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1309
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1314
ANCHOR-->P1332
ANCHOR-->P1334
ANCHOR-->P1351
ANCHOR-->P1360
ANCHOR-->P1364
ANCHOR-->P1375
ANCHOR-->P1391
ANCHOR-->P1405
ANCHOR-->P1410
ANCHOR-->P1411
ANCHOR-->P1418
ANCHOR-->P1421
ANCHOR-->P1424
ANCHOR-->P1663
ANCHOR-->P1688
ANCHOR-->P1689
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P447 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/447"
click P617 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/617"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1171 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171"
click P1172 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1248"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1266 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1285 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1285"
click P1287 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1287"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1314 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314"
click P1332 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1332"
click P1334 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1334"
click P1351 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1351"
click P1360 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1360"
click P1364 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1364"
click P1375 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1375"
click P1391 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1391"
click P1405 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1405"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1421 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421"
click P1424 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1424"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1663 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1663"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176 stroke:transparent,fill:transparent,opacity:0
```

### Part 16 of 18 — dependency slice 16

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
P792["#792<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P948["#948<br/>merged"]
P999["#999<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1142["#1142<br/>merged"]
P1172["#1172<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1208["#1208<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1232["#1232<br/>ai-approved"]
P1248["#1248<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1302["#1302<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1314["#1314<br/>ai-approved · awaiting-author"]
P1320["#1320<br/>merged"]
P1351["#1351<br/>ai-approved"]
P1391["#1391<br/>ai-approved"]
P1418["#1418<br/>ai-approved"]
P1424["#1424<br/>ai-approved"]
P1425["#1425<br/>ai-approved"]
P1428["#1428<br/>ai-approved"]
P1430["#1430<br/>ai-approved"]
P1432["#1432<br/>ai-approved"]
P1458["#1458<br/>ai-approved"]
P1461["#1461<br/>ai-approved"]
P1469["#1469<br/>ai-approved"]
P1470["#1470<br/>ai-approved"]
P1472["#1472<br/>ai-approved"]
P1474["#1474<br/>ai-approved"]
P1493["#1493<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1424-->P1043
P1424-->P1212
P1424-->P1227
P1424-->P1229
P1424-->P1281
P1424-->P1302
P1424-->P1306
P1424-->P1313
P1424-->P1418
P1424-->P1430
P1424-->P1461
P1424-->P1470
P1424-.->P1320
P1425-->P1172
P1425-->P1230
P1425-->P1314
P1425-->P1351
P1425-->P1391
P1425-->P1428
P1425-->P1458
P1425-->P1469
P1428-->P857
P1428-->P868
P1428-->P1042
P1428-->P1044
P1428-->P1057
P1428-->P1064
P1428-->P1065
P1428-->P1314
P1428-->P1351
P1430-->P936
P1430-->P1212
P1430-->P1227
P1430-->P1229
P1430-->P1281
P1430-->P1302
P1430-->P1418
P1430-.->P948
P1430-.->P1142
P1430-.->P1320
P1432-->P858
P1432-->P869
P1432-->P873
P1432-->P1212
P1432-->P1248
P1432-->P1281
P1432-->P1302
P1432-->P1418
P1432-.->P1142
P1458-->P1227
P1458-->P1230
P1461-->P792
P1461-->P858
P1461-->P871
P1461-->P999
P1461-->P1037
P1461-->P1043
P1461-->P1212
P1461-->P1227
P1461-->P1229
P1461-->P1306
P1461-->P1418
P1461-->P1470
P1469-->P1043
P1469-->P1212
P1469-->P1227
P1469-->P1281
P1469-->P1314
P1469-->P1351
P1469-->P1391
P1469-->P1418
P1469-->P1430
P1469-->P1432
P1469-->P1498
P1469-.->P1320
P1470-->P848
P1470-->P1212
P1470-->P1229
P1470-->P1281
P1470-->P1313
P1470-.->P1199
P1472-->P853
P1474-->P792
P1474-->P851
P1474-->P856
P1474-->P858
P1474-->P924
P1474-->P925
P1474-->P929
P1474-->P1063
P1474-->P1208
P1474-->P1232
P1474-->P1688
P1493-->P857
P1493-->P868
P1493-->P1044
P1493-->P1057
P1493-->P1064
P1493-->P1065
P1493-->P1070
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P792
ANCHOR-->P848
ANCHOR-->P851
ANCHOR-->P853
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P929
ANCHOR-->P936
ANCHOR-->P948
ANCHOR-->P999
ANCHOR-->P1037
ANCHOR-->P1042
ANCHOR-->P1043
ANCHOR-->P1044
ANCHOR-->P1057
ANCHOR-->P1063
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1070
ANCHOR-->P1142
ANCHOR-->P1172
ANCHOR-->P1199
ANCHOR-->P1208
ANCHOR-->P1212
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1230
ANCHOR-->P1232
ANCHOR-->P1248
ANCHOR-->P1281
ANCHOR-->P1302
ANCHOR-->P1306
ANCHOR-->P1313
ANCHOR-->P1314
ANCHOR-->P1320
ANCHOR-->P1351
ANCHOR-->P1391
ANCHOR-->P1418
ANCHOR-->P1424
ANCHOR-->P1425
ANCHOR-->P1428
ANCHOR-->P1430
ANCHOR-->P1432
ANCHOR-->P1458
ANCHOR-->P1461
ANCHOR-->P1469
ANCHOR-->P1470
ANCHOR-->P1472
ANCHOR-->P1474
ANCHOR-->P1493
ANCHOR-->P1498
ANCHOR-->P1688
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1172 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1208 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1232 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1232"
click P1248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1248"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1314 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1351 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1351"
click P1391 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1391"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1424 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1424"
click P1425 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1425"
click P1428 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1428"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1432 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1432"
click P1458 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1458"
click P1461 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1461"
click P1469 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1469"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
click P1472 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1472"
click P1474 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474"
click P1493 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159 stroke:transparent,fill:transparent,opacity:0
```

### Part 17 of 18 — dependency slice 17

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
P785["#785<br/>merged"]
P789["#789<br/>merged"]
P792["#792<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P968["#968<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1027["#1027<br/>merged"]
P1037["#1037<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1075["#1075<br/>ai-approved"]
P1126["#1126<br/>merged"]
P1142["#1142<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1208["#1208<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1248["#1248<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1285["#1285<br/>ai-approved"]
P1302["#1302<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1320["#1320<br/>merged"]
P1351["#1351<br/>ai-approved"]
P1360["#1360<br/>ai-approved"]
P1364["#1364<br/>ai-approved"]
P1375["#1375<br/>ai-approved"]
P1418["#1418<br/>ai-approved"]
P1424["#1424<br/>ai-approved"]
P1425["#1425<br/>ai-approved"]
P1428["#1428<br/>ai-approved"]
P1430["#1430<br/>ai-approved"]
P1458["#1458<br/>ai-approved"]
P1461["#1461<br/>ai-approved"]
P1470["#1470<br/>ai-approved"]
P1493["#1493<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1496["#1496<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1504["#1504<br/>ai-approved"]
P1652["#1652<br/>merged"]
P1663["#1663<br/>merged"]
P1676["#1676<br/>merged"]
P1685["#1685<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1694["#1694<br/>ai-approved"]
P1901["#1901<br/>no status label"]
P1493-->P1212
P1493-->P1227
P1493-->P1229
P1493-->P1248
P1493-->P1281
P1493-->P1302
P1493-->P1351
P1493-->P1425
P1493-->P1428
P1493-->P1458
P1495-->P792
P1495-->P1167
P1495-.->P1126
P1496-->P848
P1496-->P852
P1496-->P856
P1496-->P857
P1496-->P858
P1496-->P869
P1496-->P879
P1496-->P913
P1496-->P924
P1496-->P928
P1496-->P968
P1496-->P970
P1496-->P1001
P1496-->P1002
P1496-->P1006
P1496-->P1021
P1496-->P1039
P1496-->P1040
P1496-->P1043
P1496-->P1075
P1496-->P1208
P1496-->P1212
P1496-->P1285
P1496-->P1306
P1496-->P1307
P1496-->P1313
P1496-->P1375
P1496-->P1418
P1496-->P1461
P1496-->P1470
P1496-->P1688
P1496-->P1689
P1496-.->P1142
P1496-.->P1320
P1498-->P849
P1498-->P852
P1498-->P854
P1498-->P858
P1498-->P869
P1498-->P879
P1498-->P940
P1498-->P1043
P1498-->P1062
P1498-->P1064
P1498-->P1229
P1498-->P1281
P1498-->P1302
P1498-->P1306
P1498-->P1307
P1498-->P1309
P1498-->P1310
P1498-->P1360
P1498-->P1364
P1498-->P1418
P1498-->P1424
P1498-->P1430
P1498-->P1461
P1498-.->P1320
P1504-->P792
P1504-->P856
P1504-->P871
P1504-->P873
P1504-->P924
P1504-->P925
P1504-->P929
P1504-->P931
P1504-->P1037
P1504-->P1040
P1504-->P1688
P1504-.->P1027
P1504-.->P1126
P1519-->P933
P1519-->P1694
P1520-->P922
P1521-->P1060
P1521-->P1227
P1521-->P1901
P1522-->P849
P1522-->P850
P1522-->P852
P1522-->P853
P1522-->P879
P1522-.->P1676
P1522-.->P1685
P1663-.->P1652
P1688-.->P785
P1688-.->P789
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P785
ANCHOR-->P789
ANCHOR-->P792
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P869
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P922
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P928
ANCHOR-->P929
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P968
ANCHOR-->P970
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1006
ANCHOR-->P1021
ANCHOR-->P1027
ANCHOR-->P1037
ANCHOR-->P1039
ANCHOR-->P1040
ANCHOR-->P1043
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1075
ANCHOR-->P1126
ANCHOR-->P1142
ANCHOR-->P1167
ANCHOR-->P1208
ANCHOR-->P1212
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1248
ANCHOR-->P1281
ANCHOR-->P1285
ANCHOR-->P1302
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1309
ANCHOR-->P1310
ANCHOR-->P1313
ANCHOR-->P1320
ANCHOR-->P1351
ANCHOR-->P1360
ANCHOR-->P1364
ANCHOR-->P1375
ANCHOR-->P1418
ANCHOR-->P1424
ANCHOR-->P1425
ANCHOR-->P1428
ANCHOR-->P1430
ANCHOR-->P1458
ANCHOR-->P1461
ANCHOR-->P1470
ANCHOR-->P1493
ANCHOR-->P1495
ANCHOR-->P1496
ANCHOR-->P1498
ANCHOR-->P1504
ANCHOR-->P1652
ANCHOR-->P1663
ANCHOR-->P1676
ANCHOR-->P1685
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->P1694
ANCHOR-->P1901
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P789 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P968 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/968"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1208 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1248"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1285 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1285"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1351 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1351"
click P1360 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1360"
click P1364 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1364"
click P1375 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1375"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1424 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1424"
click P1425 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1425"
click P1428 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1428"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1458 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1458"
click P1461 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1461"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
click P1493 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1496 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1496"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1504 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1652 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1652"
click P1663 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1663"
click P1676 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1676"
click P1685 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1685"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1694 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1901 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 100,101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176,177,178,179,180,181 stroke:transparent,fill:transparent,opacity:0
```

### Part 18 of 18 — dependency slice 18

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
P848["#848<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P942["#942<br/>merged"]
P1000["#1000<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1046["#1046<br/>ai-approved"]
P1056["#1056<br/>ai-approved"]
P1142["#1142<br/>merged"]
P1158["#1158<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1212["#1212<br/>ai-approved"]
P1222["#1222<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1232["#1232<br/>ai-approved"]
P1266["#1266<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1302["#1302<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1418["#1418<br/>ai-approved"]
P1474["#1474<br/>ai-approved"]
P1493["#1493<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1496["#1496<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
P1691["#1691<br/>ai-approved"]
P1694["#1694<br/>ai-approved"]
P1707["#1707<br/>ai-approved"]
P1754["#1754<br/>ai-approved"]
P1796["#1796<br/>ai-approved"]
P1834["#1834<br/>ai-approved"]
P1689-->P1688
P1691-->P851
P1691-->P1212
P1691-->P1266
P1691-->P1281
P1691-->P1418
P1694-->P848
P1694-->P850
P1694-->P1040
P1694-->P1227
P1694-->P1313
P1694-.->P942
P1707-->P852
P1707-->P856
P1707-->P924
P1707-->P1017
P1707-->P1046
P1707-->P1232
P1707-->P1474
P1707-->P1496
P1747-->P857
P1747-->P868
P1747-->P1056
P1754-->P848
P1754-->P853
P1754-.->P1199
P1782-->P925
P1782-->P1158
P1796-->P857
P1796-->P873
P1796-->P875
P1796-->P1754
P1796-.->P1199
P1834-->P851
P1834-->P858
P1834-->P875
P1834-->P929
P1834-->P1266
P1834-->P1281
P1834-->P1302
P1834-->P1313
P1834-->P1796
P1927-->P1520
P1930-->P851
P1930-->P873
P1930-->P1222
P1930-->P1691
P1930-->P1707
P1930-->P1834
P1997-->P1520
P1997-->P1926
P2036-->P1212
P2036-->P1227
P2036-->P1229
P2036-.->P1142
P2037-->P1212
P2037-->P1281
P2037-->P1493
P2037-.->P1142
P2038-->P851
P2038-->P1000
P2038-->P1495
ANCHOR["layout"]
P2038-->ANCHOR
ANCHOR-->P848
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P873
ANCHOR-->P875
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P929
ANCHOR-->P942
ANCHOR-->P1000
ANCHOR-->P1017
ANCHOR-->P1040
ANCHOR-->P1046
ANCHOR-->P1056
ANCHOR-->P1142
ANCHOR-->P1158
ANCHOR-->P1199
ANCHOR-->P1212
ANCHOR-->P1222
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1232
ANCHOR-->P1266
ANCHOR-->P1281
ANCHOR-->P1302
ANCHOR-->P1313
ANCHOR-->P1418
ANCHOR-->P1474
ANCHOR-->P1493
ANCHOR-->P1495
ANCHOR-->P1496
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->P1691
ANCHOR-->P1694
ANCHOR-->P1707
ANCHOR-->P1754
ANCHOR-->P1796
ANCHOR-->P1834
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1046 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046"
click P1056 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1158 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1158"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1222 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1232 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1232"
click P1266 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1474 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1474"
click P1493 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1493"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1496 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1496"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1691 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691"
click P1694 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
click P1707 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1754 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1754"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1796 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1796"
click P1834 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1834"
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
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
linkStyle 62,63,64,65,66,67,68,69,70,71,72,73,74,75,76,77,78,79,80,81,82,83,84,85,86,87,88,89,90,91,92,93,94,95,96,97,98,99,100,101,102,103,104,105,106,107 stroke:transparent,fill:transparent,opacity:0
```
The recursive closure contains 227 PRs and 1762 declared dependency edges. Each part uses invisible layout links to keep the root group left of the dependency nodes; only solid and dashed arrows represent declared dependencies.
