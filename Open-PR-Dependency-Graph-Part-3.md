# Open PR dependency graph — parts 11–15

[Previous page](Open-PR-Dependency-Graph-Part-2) · [Next page](Open-PR-Dependency-Graph-Part-4)

These diagrams continue the graph to four dependency levels from your PRs (level 0). All 20 of your PRs remain grouped at the far left. **...** marks dependencies beyond level 4. Dashed arrows mark dependencies checked complete or already merged; click a PR node to open it.

### Part 11 of 17 — dependency slice 11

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
P816["#816<br/>ai-approved"]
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
P920["#920<br/>ai-approved"]
P922["#922<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1066["#1066<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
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
P1312["#1312<br/>ai-approved"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P816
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
ANCHOR-->P920
ANCHOR-->P922
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P928
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1001
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1018
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1021
ANCHOR-->P1034
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1053
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1066
ANCHOR-->P1069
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
ANCHOR-->P1312
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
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
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1066 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1066"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176,177 stroke:transparent,fill:transparent,opacity:0
```

### Part 12 of 17 — dependency slice 12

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
P820["#820<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P852["#852<br/>ai-approved"]
P853["#853<br/>ai-approved"]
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
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P927["#927<br/>ai-approved"]
P929["#929<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1077["#1077<br/>merged"]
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
P1174["#1174<br/>ai-approved"]
P1175["#1175<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
P1209["#1209<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1235["#1235<br/>ai-approved"]
P1272["#1272<br/>ai-approved"]
P1320["#1320<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P820
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P852
ANCHOR-->P853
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
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P927
ANCHOR-->P929
ANCHOR-->P936
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P999
ANCHOR-->P1006
ANCHOR-->P1018
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1040
ANCHOR-->P1048
ANCHOR-->P1053
ANCHOR-->P1062
ANCHOR-->P1069
ANCHOR-->P1077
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
ANCHOR-->P1174
ANCHOR-->P1175
ANCHOR-->P1205
ANCHOR-->P1209
ANCHOR-->P1230
ANCHOR-->P1235
ANCHOR-->P1272
ANCHOR-->P1320
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P852 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/852"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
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
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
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
click P1174 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1174"
click P1175 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1175"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1272 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1272"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173 stroke:transparent,fill:transparent,opacity:0
```

### Part 13 of 17 — dependency slice 13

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
P820["#820<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P849["#849<br/>ai-approved"]
P850["#850<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P870["#870<br/>ai-approved"]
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
P1040["#1040<br/>ai-approved"]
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
P1142["#1142<br/>merged"]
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
P1208["#1208<br/>ai-approved"]
P1209["#1209<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1222["#1222<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1411["#1411<br/>awaiting-reviewer"]
P1472["#1472<br/>ai-approved"]
P1495["#1495<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P820
ANCHOR-->P848
ANCHOR-->P849
ANCHOR-->P850
ANCHOR-->P851
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P870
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
ANCHOR-->P1040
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
ANCHOR-->P1142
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
ANCHOR-->P1208
ANCHOR-->P1209
ANCHOR-->P1212
ANCHOR-->P1222
ANCHOR-->P1227
ANCHOR-->P1310
ANCHOR-->P1313
ANCHOR-->P1411
ANCHOR-->P1472
ANCHOR-->P1495
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P820 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/820"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
click P850 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/850"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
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
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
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
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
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
click P1208 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1222 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1472 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1472"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176,177,178,179,180,181,182,183,184,185 stroke:transparent,fill:transparent,opacity:0
```

### Part 14 of 17 — dependency slice 14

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
P816["#816<br/>ai-approved"]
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
P936["#936<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P942["#942<br/>merged"]
P948["#948<br/>merged"]
P965["#965<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1142["#1142<br/>merged"]
P1175["#1175<br/>ai-approved"]
P1202["#1202<br/>ai-approved"]
P1205["#1205<br/>ai-approved"]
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
P1307["#1307<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1652["#1652<br/>merged"]
P1663["#1663<br/>merged"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P816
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
ANCHOR-->P936
ANCHOR-->P940
ANCHOR-->P942
ANCHOR-->P948
ANCHOR-->P965
ANCHOR-->P999
ANCHOR-->P1018
ANCHOR-->P1036
ANCHOR-->P1040
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1062
ANCHOR-->P1077
ANCHOR-->P1142
ANCHOR-->P1175
ANCHOR-->P1202
ANCHOR-->P1205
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
ANCHOR-->P1307
ANCHOR-->P1309
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1652
ANCHOR-->P1663
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P816 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/816"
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
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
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
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
click P1652 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1652"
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
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172 stroke:transparent,fill:transparent,opacity:0
```

### Part 15 of 17 — dependency slice 15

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
P792["#792<br/>ai-approved"]
P848["#848<br/>ai-approved"]
P851["#851<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P869["#869<br/>ai-approved"]
P870["#870<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P873["#873<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P936["#936<br/>ai-approved"]
P948["#948<br/>merged"]
P999["#999<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1077["#1077<br/>merged"]
P1126["#1126<br/>merged"]
P1142["#1142<br/>merged"]
P1167["#1167<br/>ai-approved"]
P1172["#1172<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1212["#1212<br/>ai-approved"]
P1215["#1215<br/>merged"]
P1227["#1227<br/>ai-approved"]
P1229["#1229<br/>ai-approved"]
P1230["#1230<br/>ai-approved"]
P1248["#1248<br/>ai-approved"]
P1260["#1260<br/>ai-approved"]
P1266["#1266<br/>ai-approved"]
P1281["#1281<br/>ai-approved"]
P1285["#1285<br/>ai-approved"]
P1302["#1302<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1314["#1314<br/>ai-approved · awaiting-author"]
P1320["#1320<br/>merged"]
P1332["#1332<br/>merged"]
P1334["#1334<br/>merged"]
P1351["#1351<br/>ai-approved"]
P1375["#1375<br/>ai-approved"]
P1391["#1391<br/>ai-approved"]
P1410["#1410<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1418["#1418<br/>ai-approved"]
P1421["#1421<br/>ai-approved"]
P1425["#1425<br/>ai-approved"]
P1428["#1428<br/>ai-approved"]
P1430["#1430<br/>ai-approved"]
P1432["#1432<br/>ai-approved"]
P1458["#1458<br/>ai-approved"]
P1461["#1461<br/>ai-approved"]
P1469["#1469<br/>ai-approved"]
P1470["#1470<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
P1410-->P1411
P1410-.->P1215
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
ANCHOR-->P447
ANCHOR-->P792
ANCHOR-->P848
ANCHOR-->P851
ANCHOR-->P853
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P869
ANCHOR-->P870
ANCHOR-->P871
ANCHOR-->P873
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P936
ANCHOR-->P948
ANCHOR-->P999
ANCHOR-->P1018
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1042
ANCHOR-->P1043
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1057
ANCHOR-->P1063
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1077
ANCHOR-->P1126
ANCHOR-->P1142
ANCHOR-->P1167
ANCHOR-->P1172
ANCHOR-->P1199
ANCHOR-->P1212
ANCHOR-->P1215
ANCHOR-->P1227
ANCHOR-->P1229
ANCHOR-->P1230
ANCHOR-->P1248
ANCHOR-->P1260
ANCHOR-->P1266
ANCHOR-->P1281
ANCHOR-->P1285
ANCHOR-->P1302
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1314
ANCHOR-->P1320
ANCHOR-->P1332
ANCHOR-->P1334
ANCHOR-->P1351
ANCHOR-->P1375
ANCHOR-->P1391
ANCHOR-->P1410
ANCHOR-->P1411
ANCHOR-->P1418
ANCHOR-->P1421
ANCHOR-->P1425
ANCHOR-->P1428
ANCHOR-->P1430
ANCHOR-->P1432
ANCHOR-->P1458
ANCHOR-->P1461
ANCHOR-->P1469
ANCHOR-->P1470
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P447 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/447"
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1172 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1172"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1248 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1248"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1266 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1266"
click P1281 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1281"
click P1285 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1285"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1314 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1332 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1332"
click P1334 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1334"
click P1351 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1351"
click P1375 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1375"
click P1391 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1391"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1421 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421"
click P1425 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1425"
click P1428 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1428"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1432 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1432"
click P1458 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1458"
click P1461 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1461"
click P1469 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1469"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175,176,177,178,179,180 stroke:transparent,fill:transparent,opacity:0
```
These slices show the same four-level graph: 220 PRs and 1695 dependency edges, with 7 PRs beyond depth 4 omitted.
