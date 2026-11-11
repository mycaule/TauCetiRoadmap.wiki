# Open PR dependency graph — parts 6–10

[Main graph and terminal-review table](Open-PR-Dependency-Graph) · [Next page](Open-PR-Dependency-Graph-Part-3)

These diagrams continue the graph to four dependency levels from your PRs (level 0). All 20 of your PRs remain grouped at the far left. **...** marks dependencies beyond level 4. Dashed arrows mark dependencies checked complete or already merged; click a PR node to open it.

### Part 6 of 17 — dependency slice 6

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
P999["#999<br/>ai-approved"]
P1000["#1000<br/>ai-approved"]
P1001["#1001<br/>ai-approved"]
P1002["#1002<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1504["#1504<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P999
ANCHOR-->P1000
ANCHOR-->P1001
ANCHOR-->P1002
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1018
ANCHOR-->P1034
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1040
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1062
ANCHOR-->P1307
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1504
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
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
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1504 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161 stroke:transparent,fill:transparent,opacity:0
```

### Part 7 of 17 — dependency slice 7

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
P968["#968<br/>ai-approved"]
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
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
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
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
P1018-->P856
P1018-->P879
P1018-->P913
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
ANCHOR-->P968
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
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1034
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1040
ANCHOR-->P1048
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
ANCHOR-->P1411
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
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
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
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
click P968 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/968"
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
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170 stroke:transparent,fill:transparent,opacity:0
```

### Part 8 of 17 — dependency slice 8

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
P873["#873<br/>ai-approved"]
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
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1027["#1027<br/>merged"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1043["#1043<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1167["#1167<br/>ai-approved"]
P1199["#1199<br/>merged"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1309["#1309<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1411["#1411<br/>awaiting-reviewer"]
P1418["#1418<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
P1036-->P1006
P1036-->P1007
P1036-->P1018
P1036-->P1020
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
ANCHOR-->P873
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
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1021
ANCHOR-->P1027
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1039
ANCHOR-->P1040
ANCHOR-->P1043
ANCHOR-->P1048
ANCHOR-->P1062
ANCHOR-->P1167
ANCHOR-->P1199
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1309
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
ANCHOR-->P1411
ANCHOR-->P1418
ANCHOR-->P1498
ANCHOR-->P1688
ANCHOR-->P1689
ANCHOR-->MORE
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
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
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P872 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/872"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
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
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1048 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1048"
click P1058 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1058"
click P1059 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1059"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
click P1061 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1061"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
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
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174 stroke:transparent,fill:transparent,opacity:0
```

### Part 9 of 17 — dependency slice 9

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
P1005["#1005<br/>ai-approved"]
P1006["#1006<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1017["#1017<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1021["#1021<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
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
P1182["#1182<br/>ai-approved"]
P1212["#1212<br/>ai-approved"]
P1227["#1227<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1320["#1320<br/>merged"]
P1411["#1411<br/>awaiting-reviewer"]
P1418["#1418<br/>ai-approved"]
P1430["#1430<br/>ai-approved"]
P1470["#1470<br/>ai-approved"]
P1498["#1498<br/>ai-approved"]
P1706["#1706<br/>merged"]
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
ANCHOR-->P1005
ANCHOR-->P1006
ANCHOR-->P1007
ANCHOR-->P1017
ANCHOR-->P1018
ANCHOR-->P1021
ANCHOR-->P1034
ANCHOR-->P1036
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
ANCHOR-->P1182
ANCHOR-->P1212
ANCHOR-->P1227
ANCHOR-->P1313
ANCHOR-->P1320
ANCHOR-->P1411
ANCHOR-->P1418
ANCHOR-->P1430
ANCHOR-->P1470
ANCHOR-->P1498
ANCHOR-->P1706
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
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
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
click P1182 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1182"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1411 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1411"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1521 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1521"
click P1522 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1522"
click P1523 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1523"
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
classDef more fill:#fff4cc,stroke:#bf8700,stroke-width:2px
class P2038,P2037,P2036,P1997,P1930,P1929,P1927,P1926,P1783,P1782,P1747,P1523,P1522,P1521,P1520,P1519,P1061,P1060,P1059,P1058 mine
class ANCHOR anchor
class MORE more
linkStyle 106,107,108,109,110,111,112,113,114,115,116,117,118,119,120,121,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,137,138,139,140,141,142,143,144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159,160,161,162,163,164,165,166,167,168,169,170,171,172,173,174 stroke:transparent,fill:transparent,opacity:0
```

### Part 10 of 17 — dependency slice 10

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
P851["#851<br/>ai-approved"]
P853["#853<br/>ai-approved"]
P854["#854<br/>ai-approved"]
P856["#856<br/>ai-approved"]
P857["#857<br/>ai-approved"]
P858["#858<br/>ai-approved"]
P868["#868<br/>ai-approved"]
P871["#871<br/>ai-approved"]
P875["#875<br/>ai-approved"]
P879["#879<br/>ai-approved"]
P913["#913<br/>ai-approved"]
P920["#920<br/>ai-approved"]
P923["#923<br/>ai-approved"]
P924["#924<br/>ai-approved"]
P925["#925<br/>ai-approved"]
P928["#928<br/>ai-approved"]
P931["#931<br/>ai-approved"]
P933["#933<br/>ai-approved"]
P940["#940<br/>ai-approved"]
P965["#965<br/>ai-approved"]
P966["#966<br/>ai-approved"]
P970["#970<br/>ai-approved"]
P999["#999<br/>ai-approved"]
P1005["#1005<br/>ai-approved"]
P1007["#1007<br/>ai-approved"]
P1013["#1013<br/>ai-approved"]
P1018["#1018<br/>ai-approved"]
P1019["#1019<br/>ai-approved"]
P1020["#1020<br/>ai-approved"]
P1034["#1034<br/>ai-approved"]
P1035["#1035<br/>ai-approved"]
P1036["#1036<br/>ai-approved"]
P1037["#1037<br/>ai-approved"]
P1038["#1038<br/>ai-approved"]
P1039["#1039<br/>ai-approved"]
P1040["#1040<br/>ai-approved"]
P1042["#1042<br/>ai-approved"]
P1044["#1044<br/>ai-approved"]
P1048["#1048<br/>ai-approved"]
P1053["#1053<br/>ai-approved"]
P1057["#1057<br/>ai-approved"]
P1062["#1062<br/>ai-approved"]
P1063["#1063<br/>ai-approved"]
P1064["#1064<br/>ai-approved"]
P1065["#1065<br/>ai-approved"]
P1066["#1066<br/>ai-approved"]
P1069["#1069<br/>ai-approved"]
P1070["#1070<br/>ai-approved"]
P1071["#1071<br/>ai-approved"]
P1080["#1080<br/>ai-approved"]
P1306["#1306<br/>ai-approved"]
P1307["#1307<br/>ai-approved"]
P1310["#1310<br/>ai-approved"]
P1312["#1312<br/>ai-approved"]
P1313["#1313<br/>ai-approved · awaiting-author"]
P1411["#1411<br/>awaiting-reviewer"]
P1498["#1498<br/>ai-approved"]
P1688["#1688<br/>ai-approved"]
P1689["#1689<br/>ai-approved"]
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
ANCHOR-->P851
ANCHOR-->P853
ANCHOR-->P854
ANCHOR-->P856
ANCHOR-->P857
ANCHOR-->P858
ANCHOR-->P868
ANCHOR-->P871
ANCHOR-->P875
ANCHOR-->P879
ANCHOR-->P913
ANCHOR-->P920
ANCHOR-->P923
ANCHOR-->P924
ANCHOR-->P925
ANCHOR-->P928
ANCHOR-->P931
ANCHOR-->P933
ANCHOR-->P940
ANCHOR-->P965
ANCHOR-->P966
ANCHOR-->P970
ANCHOR-->P999
ANCHOR-->P1005
ANCHOR-->P1007
ANCHOR-->P1013
ANCHOR-->P1018
ANCHOR-->P1019
ANCHOR-->P1020
ANCHOR-->P1034
ANCHOR-->P1035
ANCHOR-->P1036
ANCHOR-->P1037
ANCHOR-->P1038
ANCHOR-->P1039
ANCHOR-->P1040
ANCHOR-->P1042
ANCHOR-->P1044
ANCHOR-->P1048
ANCHOR-->P1053
ANCHOR-->P1057
ANCHOR-->P1062
ANCHOR-->P1063
ANCHOR-->P1064
ANCHOR-->P1065
ANCHOR-->P1066
ANCHOR-->P1069
ANCHOR-->P1070
ANCHOR-->P1071
ANCHOR-->P1080
ANCHOR-->P1306
ANCHOR-->P1307
ANCHOR-->P1310
ANCHOR-->P1312
ANCHOR-->P1313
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
click P851 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/851"
click P853 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/853"
click P854 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/854"
click P856 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/856"
click P857 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/857"
click P858 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/858"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P920 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/920"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P928 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/928"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1018 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1018"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1020 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1020"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1036"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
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
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1066 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1066"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1071 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1071"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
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
These slices show the same four-level graph: 220 PRs and 1695 dependency edges, with 7 PRs beyond depth 4 omitted.
