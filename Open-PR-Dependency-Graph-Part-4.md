# Open PR dependency graph — parts 16–18

[Main graph and terminal-review table](Open-PR-Dependency-Graph) · [Previous page](Open-PR-Dependency-Graph-Part-3) · [Back to review-first table](Open-PR-Dependency-Graph)

All 20 of your open PRs remain grouped at the far left of each part. Dashed arrows mark dependencies checked complete or already merged; click a PR node to open it. Status labels use **ai-approved** in preference to **awaiting-reviewer**.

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
These slices continue the complete closure of 227 PRs and 1,762 declared dependency edges.
