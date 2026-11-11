# Open PR dependency graph

This graph traces the dependency declarations of the open PRs listed on the [My open pull requests](My-Open-Pull-Requests) page, recursively through every referenced PR until terminal PRs are reached. It includes merged and closed suppliers where they are named in a dependency declaration. Arrows point from a PR to its dependency; dashed arrows mark dependencies checked complete in the description or already merged. Every node links to its PR. Labels reflect GitHub state as of 2026-11-11; **ai-approved** takes precedence over **awaiting-reviewer**. The graph is split into compact Mermaid parts; dependencies crossing parts appear in both diagrams. An open PR is terminal for review when it has no outstanding dependency arrows.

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

### Part 1 of 9 — dependency arrows from PRs #192–#860

```mermaid
flowchart LR
P192["#192 Arithmetic Dirichlet series and Tauberi…<br/>merged"]
P219["#219 Niemeier glue and explicit Leech constr…<br/>merged"]
P223["#223 Finite subgroups and McKay corresponden…<br/>merged"]
P245["#245 Global number fields, ray classes, adel…<br/>merged"]
P248["#248 L-functions: completions and functional…<br/>merged"]
P286["#286 roadmap for theta series of lattice<br/>merged"]
P446["#446 CFSG list properties, recognition and M…<br/>merged"]
P447["#447 ChevalleyGroups: consume the integral c…<br/>merged"]
P599["#599 SporadicOrders: orders of the sporadic …<br/>merged"]
P617["#617 fix(LocalFieldsRamification): supply Ha…<br/>awaiting-reviewer"]
P717["#717 Add a roadmap for certified permutation…<br/>no status label"]
P779["#779 scheme, stack, cohomology and intersect…<br/>merged"]
P780["#780 p-adic measures, completed group algebr…<br/>merged"]
P785["#785 reductive groups, part II<br/>merged"]
P789["#789 integral Hecke algebras and Galois dete…<br/>merged"]
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P793["#793 smooth representations of local groups …<br/>merged"]
P813["#813 Foundations of adic spaces, part III — …<br/>merged"]
P814["#814 Analytic adic geometry for diamonds<br/>merged"]
P815["#815 Foundations of adic spaces, part IV — é…<br/>merged"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P818["#818 Perfectoid rings and spaces<br/>merged"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P860["#860 C-algebras, operator spaces and approxi…<br/>merged"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P908["#908 Enhanced derived categories of sheaves<br/>merged"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P938["#938 EtaleCohomologyFoundations: scheme étal…<br/>merged"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P964["#964 FarguesFontaineDiamonds: the Fargues–Fo…<br/>ai-approved"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1005["#1005 Hilbert modular varieties and quaternio…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1019["#1019 Hida and Coleman families, periods, and…<br/>ai-approved"]
P1042["#1042 Perfectoid quotients and their prismati…<br/>ai-approved"]
P1043["#1043 Coleman integration and noncritical Dir…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1053["#1053 Toroidal compactifications and boundary…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1065["#1065 Prismatic cohomology, Part II: Nygaard …<br/>ai-approved"]
P1069["#1069 Automorphic bundles and classical autom…<br/>ai-approved"]
P1070["#1070 Prismatic cohomology, Part III: étale a…<br/>ai-approved"]
P1080["#1080 Prismatic cohomology, Part IV: logarith…<br/>ai-approved"]
P1084["#1084 Hodge–Tate theory, canonical subgroups …<br/>ai-approved"]
P1085["#1085 Shimura towers and perfectoid represent…<br/>ai-approved"]
P1087["#1087 Reusable infrastructure for torsion in …<br/>ai-approved"]
P1090["#1090 Igusa varieties, compactified period fi…<br/>ai-approved"]
P1102["#1102 finite étale covers of punctured spectr…<br/>merged"]
P1103["#1103 purity of the branch locus<br/>merged"]
P1104["#1104 Abhyankar&#x27;s lemma for a regular di…<br/>merged"]
P1124["#1124 Kac–Moody algebras, integrable modules …<br/>merged"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1215["#1215 ClassFieldTheory: correct hypotheses, c…<br/>merged"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1309["#1309 Coleman power series<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1332["#1332 ReductiveGroups: integral Chevalley–Dem…<br/>merged"]
P1334["#1334 CFSGStatement: share Chevalley ambient …<br/>merged"]
P1410["#1410 ramification of complete discretely val…<br/>merged"]
P1421["#1421 ProbabilisticAndMetricNumberTheory: roa…<br/>ai-approved"]
P1495["#1495 SieveMethodsAndPrimePatterns: roadmap<br/>ai-approved"]
P1685["#1685 Equivariant intersection theory and Pic…<br/>merged"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
  P223 -.-> P1124
  P248 -.-> P192
  P248 -.-> P245
  P248 -.-> P286
  P446 -.-> P219
  P446 -.-> P447
  P446 -.-> P599
  P446 --> P717
  P447 -.-> P1332
  P447 -.-> P1334
  P617 -.-> P1215
  P785 -.-> P446
  P785 -.-> P447
  P789 -.-> P785
  P789 -.-> P793
  P792 -.-> P785
  P792 -.-> P1126
  P792 --> P1167
  P792 --> P1688
  P793 -.-> P785
  P793 -.-> P789
  P793 --> P792
  P793 --> P852
  P793 --> P856
  P793 --> P868
  P793 --> P871
  P793 --> P879
  P793 --> P923
  P793 --> P924
  P793 --> P925
  P793 --> P927
  P793 --> P931
  P793 --> P999
  P813 -.-> P814
  P813 -.-> P815
  P813 --> P816
  P813 -.-> P818
  P813 --> P820
  P813 --> P852
  P813 --> P853
  P813 --> P854
  P813 --> P856
  P813 --> P857
  P813 --> P875
  P813 --> P913
  P813 --> P923
  P813 -.-> P938
  P813 --> P964
  P813 --> P965
  P813 --> P1002
  P813 --> P1005
  P813 --> P1019
  P813 --> P1043
  P813 --> P1044
  P813 --> P1053
  P813 --> P1062
  P813 --> P1064
  P813 --> P1069
  P813 --> P1084
  P813 --> P1085
  P813 --> P1087
  P813 --> P1090
  P814 -.-> P813
  P814 -.-> P815
  P814 --> P816
  P814 -.-> P818
  P814 --> P820
  P814 --> P850
  P814 --> P857
  P814 --> P875
  P814 --> P922
  P814 --> P927
  P814 --> P964
  P814 --> P1002
  P814 --> P1044
  P814 --> P1062
  P814 --> P1064
  P814 --> P1069
  P814 --> P1070
  P814 --> P1080
  P814 --> P1084
  P814 --> P1090
  P815 -.-> P813
  P815 -.-> P814
  P815 --> P816
  P815 -.-> P818
  P815 --> P854
  P815 --> P857
  P815 --> P875
  P815 --> P1002
  P815 --> P1006
  P815 --> P1043
  P815 --> P1064
  P815 --> P1084
  P815 --> P1090
  P816 -.-> P813
  P816 -.-> P814
  P816 -.-> P815
  P816 -.-> P818
  P816 --> P820
  P818 -.-> P813
  P818 -.-> P814
  P818 -.-> P815
  P818 --> P816
  P818 --> P820
  P818 --> P857
  P818 --> P868
  P818 --> P875
  P818 --> P879
  P818 -.-> P908
  P818 --> P922
  P818 --> P927
  P818 -.-> P938
  P818 --> P940
  P818 --> P964
  P818 --> P965
  P818 --> P999
  P818 --> P1006
  P818 --> P1042
  P818 --> P1044
  P818 --> P1057
  P818 --> P1062
  P818 --> P1064
  P818 --> P1065
  P818 --> P1069
  P818 --> P1070
  P818 --> P1080
  P818 --> P1084
  P818 --> P1085
  P818 --> P1087
  P818 --> P1090
  P820 -.-> P813
  P820 -.-> P814
  P820 -.-> P815
  P820 -.-> P818
  P820 -.-> P1199
  P848 --> P853
  P848 --> P857
  P848 --> P868
  P848 -.-> P1199
  P849 --> P848
  P849 --> P853
  P849 --> P857
  P849 -.-> P1685
  P850 --> P792
  P850 --> P848
  P850 --> P849
  P850 --> P853
  P850 --> P856
  P850 --> P858
  P850 -.-> P1199
  P850 --> P1495
  P851 --> P792
  P851 --> P858
  P851 -.-> P942
  P851 -.-> P1126
  P851 -.-> P1142
  P851 --> P1167
  P851 --> P1212
  P851 --> P1227
  P851 --> P1421
  P851 --> P1495
  P852 --> P848
  P852 --> P849
  P852 --> P850
  P852 --> P853
  P852 --> P856
  P852 --> P857
  P852 --> P879
  P852 --> P940
  P852 --> P1307
  P852 --> P1688
  P853 --> P857
  P853 -.-> P1199
  P854 --> P857
  P854 --> P1310
  P854 --> P1312
  P856 -.-> P248
  P856 -.-> P446
  P856 -.-> P785
  P856 --> P792
  P856 --> P816
  P856 --> P820
  P856 --> P848
  P856 --> P849
  P856 --> P853
  P856 --> P857
  P856 --> P868
  P856 --> P940
  P856 -.-> P1126
  P856 --> P1167
  P856 -.-> P1199
  P856 --> P1212
  P856 --> P1227
  P856 --> P1306
  P856 --> P1307
  P856 --> P1309
  P856 --> P1310
  P856 --> P1312
  P856 -.-> P1410
  P856 --> P1688
  P856 --> P1689
  P857 -.-> P813
  P857 -.-> P814
  P857 -.-> P815
  P857 -.-> P818
  P857 --> P820
  P857 --> P868
  P857 -.-> P908
  P857 --> P940
  P857 -.-> P1102
  P857 -.-> P1103
  P857 -.-> P1104
  P858 --> P792
  P858 --> P816
  P858 --> P849
  P858 --> P853
  P858 --> P856
  P858 --> P940
  P858 --> P1306
  P858 --> P1307
  P858 --> P1312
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
click P779 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/779"
click P780 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/780"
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
click P860 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P908 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/908"
click P913 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/913"
click P922 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/922"
click P923 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/923"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P931 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/931"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1019 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1019"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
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
click P1102 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1102"
click P1103 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1103"
click P1104 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1104"
click P1124 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1124"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1332 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1332"
click P1334 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1334"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1421 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1421"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1685 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1685"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P854,P856,P857,P858,P868,P871,P875,P879,P913,P922,P923,P924,P925,P927,P931,P940,P964,P965,P999,P1002,P1005 approved
  class P1006,P1019,P1042,P1043,P1044,P1053,P1057,P1062,P1064,P1065,P1069,P1070,P1080,P1084,P1085,P1087,P1090,P1167,P1212,P1227,P1306,P1307,P1309,P1310,P1312,P1421,P1495,P1688,P1689 approved
  class P192,P219,P223,P245,P248,P286,P446,P447,P599,P779,P780,P785,P789,P793,P813,P814,P815,P818,P860,P908,P938,P942,P1102,P1103,P1104,P1124,P1126,P1142,P1199,P1215 merged
  class P1332,P1334,P1410,P1685 merged
  class P617 reviewer
  class P717 untagged
```

### Part 2 of 9 — dependency arrows from PRs #861–#936

```mermaid
flowchart LR
P779["#779 scheme, stack, cohomology and intersect…<br/>merged"]
P780["#780 p-adic measures, completed group algebr…<br/>merged"]
P785["#785 reductive groups, part II<br/>merged"]
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P813["#813 Foundations of adic spaces, part III — …<br/>merged"]
P814["#814 Analytic adic geometry for diamonds<br/>merged"]
P815["#815 Foundations of adic spaces, part IV — é…<br/>merged"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P818["#818 Perfectoid rings and spaces<br/>merged"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P860["#860 C-algebras, operator spaces and approxi…<br/>merged"]
P861["#861 Hilbert C-modules, Morita theory and re…<br/>merged"]
P866["#866 Operator K-theory, extensions, KK and E…<br/>merged"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P870["#870 Néron models and semistable abelian var…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P872["#872 Commutative algebra for deformation the…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P897["#897 Specify the affine graded-ring interfac…<br/>merged"]
P898["#898 Use the shared graded quasicoherent alg…<br/>merged"]
P899["#899 GroebnerGeometry: graded projective fam…<br/>merged"]
P908["#908 Enhanced derived categories of sheaves<br/>merged"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P920["#920 global Galois deformation rings<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P928["#928 algebraic modular forms and Serre weights<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P936["#936 Four-manifold topology, controlled surg…<br/>ai-approved"]
P938["#938 EtaleCohomologyFoundations: scheme étal…<br/>merged"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P948["#948 String structures, differential refinem…<br/>merged"]
P964["#964 FarguesFontaineDiamonds: the Fargues–Fo…<br/>ai-approved"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P1001["#1001 weights and purity in étale cohomology<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1027["#1027 Add unbounded-operator spectral, extens…<br/>merged"]
P1034["#1034 Commutative algebra for deformation the…<br/>ai-approved"]
P1035["#1035 Completed cohomology, homology and arit…<br/>ai-approved"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1042["#1042 Perfectoid quotients and their prismati…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1065["#1065 Prismatic cohomology, Part II: Nygaard …<br/>ai-approved"]
P1069["#1069 Automorphic bundles and classical autom…<br/>ai-approved"]
P1070["#1070 Prismatic cohomology, Part III: étale a…<br/>ai-approved"]
P1077["#1077 Analytic and topological elliptic index…<br/>merged"]
P1080["#1080 Prismatic cohomology, Part IV: logarith…<br/>ai-approved"]
P1084["#1084 Hodge–Tate theory, canonical subgroups …<br/>ai-approved"]
P1090["#1090 Igusa varieties, compactified period fi…<br/>ai-approved"]
P1102["#1102 finite étale covers of punctured spectr…<br/>merged"]
P1103["#1103 purity of the branch locus<br/>merged"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1180["#1180 ModularityAndLanglandsExtensions: modul…<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1225["#1225 Jacobian challenge, Part II: relative J…<br/>ai-approved"]
P1260["#1260 cyclotomic class groups, Stickelberger …<br/>ai-approved"]
P1287["#1287 HomotopySpheres: smooth recognition and…<br/>merged"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
  P861 -.-> P860
  P866 -.-> P860
  P866 -.-> P861
  P866 -.-> P1142
  P868 --> P940
  P869 --> P816
  P869 --> P849
  P869 --> P852
  P869 --> P858
  P869 --> P879
  P869 --> P940
  P869 --> P1306
  P869 --> P1307
  P869 --> P1312
  P870 --> P848
  P870 --> P850
  P870 --> P852
  P870 --> P853
  P871 --> P792
  P871 --> P848
  P871 --> P1688
  P871 --> P1689
  P872 --> P858
  P873 --> P792
  P873 --> P848
  P873 --> P849
  P873 --> P850
  P873 --> P852
  P873 --> P853
  P873 --> P856
  P873 --> P857
  P873 --> P858
  P873 --> P1688
  P875 -.-> P779
  P875 -.-> P780
  P875 -.-> P813
  P875 -.-> P814
  P875 -.-> P815
  P875 -.-> P818
  P875 --> P820
  P875 --> P856
  P875 --> P857
  P875 --> P858
  P875 --> P873
  P875 -.-> P908
  P875 -.-> P938
  P875 -.-> P1199
  P879 -.-> P785
  P879 --> P849
  P879 --> P856
  P879 --> P857
  P879 --> P858
  P879 --> P868
  P879 --> P940
  P879 -.-> P1102
  P879 -.-> P1103
  P879 --> P1260
  P879 --> P1307
  P879 --> P1312
  P879 --> P1688
  P899 -.-> P897
  P899 -.-> P898
  P908 -.-> P785
  P908 -.-> P818
  P908 --> P848
  P908 --> P849
  P908 --> P850
  P908 --> P851
  P908 --> P853
  P908 --> P857
  P908 --> P858
  P908 --> P868
  P908 --> P873
  P908 --> P875
  P908 --> P913
  P908 --> P922
  P908 --> P927
  P908 -.-> P938
  P908 --> P964
  P908 --> P965
  P908 --> P1001
  P908 --> P1002
  P908 --> P1006
  P908 --> P1034
  P908 --> P1035
  P908 --> P1040
  P908 --> P1042
  P908 --> P1044
  P908 --> P1057
  P908 --> P1062
  P908 --> P1064
  P908 --> P1065
  P908 --> P1069
  P908 --> P1070
  P908 --> P1080
  P908 --> P1084
  P908 --> P1090
  P908 --> P1180
  P913 --> P792
  P913 --> P848
  P913 --> P849
  P913 --> P852
  P913 --> P853
  P913 --> P856
  P913 --> P871
  P913 --> P873
  P913 --> P1037
  P913 --> P1225
  P913 --> P1260
  P913 --> P1689
  P920 --> P856
  P920 --> P858
  P920 --> P869
  P920 --> P923
  P920 --> P1037
  P920 --> P1689
  P922 --> P820
  P922 --> P858
  P922 --> P875
  P923 --> P792
  P923 --> P853
  P923 --> P856
  P923 --> P858
  P923 --> P869
  P923 --> P879
  P923 --> P1034
  P923 --> P1310
  P923 --> P1312
  P923 --> P1688
  P923 --> P1689
  P924 --> P792
  P924 --> P850
  P924 --> P853
  P924 --> P856
  P924 --> P858
  P924 --> P871
  P924 --> P929
  P924 --> P1037
  P924 -.-> P1126
  P924 --> P1167
  P924 --> P1688
  P924 --> P1689
  P925 --> P792
  P925 --> P856
  P925 --> P858
  P925 --> P871
  P925 --> P924
  P925 -.-> P1027
  P925 --> P1037
  P925 -.-> P1126
  P925 --> P1167
  P925 --> P1688
  P927 --> P816
  P927 --> P820
  P927 --> P875
  P927 --> P922
  P927 --> P1688
  P928 --> P848
  P928 --> P849
  P928 --> P856
  P928 --> P879
  P928 --> P913
  P928 --> P1037
  P929 --> P849
  P929 --> P850
  P929 --> P856
  P929 --> P858
  P929 --> P873
  P929 --> P913
  P931 --> P792
  P931 --> P848
  P931 --> P856
  P931 --> P871
  P931 --> P873
  P931 --> P875
  P931 --> P924
  P931 --> P925
  P931 --> P928
  P931 --> P1037
  P931 --> P1312
  P931 --> P1688
  P933 --> P792
  P933 --> P848
  P933 --> P849
  P933 --> P850
  P933 --> P852
  P933 --> P853
  P933 --> P856
  P933 --> P871
  P933 --> P913
  P933 --> P931
  P936 -.-> P942
  P936 -.-> P948
  P936 -.-> P1077
  P936 -.-> P1142
  P936 --> P1212
  P936 -.-> P1287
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
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P938 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/938"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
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
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1080 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1080"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1102 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1102"
click P1103 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1103"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1260 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1260"
click P1287 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1287"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P856,P857,P858,P868,P869,P870,P871,P872,P873,P875,P879,P913,P920,P922,P923,P924,P925,P927,P928,P929,P931 approved
  class P933,P936,P940,P964,P965,P1001,P1002,P1006,P1034,P1035,P1037,P1040,P1042,P1044,P1057,P1062,P1064,P1065,P1069,P1070,P1080,P1084,P1090,P1167,P1180,P1212,P1225,P1260,P1306,P1307 approved
  class P1310,P1312,P1688,P1689 approved
  class P779,P780,P785,P813,P814,P815,P818,P860,P861,P866,P897,P898,P899,P908,P938,P942,P948,P1027,P1077,P1102,P1103,P1126,P1142,P1199,P1287 merged
```

### Part 3 of 9 — dependency arrows from PRs #938–#1017

```mermaid
flowchart LR
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P813["#813 Foundations of adic spaces, part III — …<br/>merged"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P818["#818 Perfectoid rings and spaces<br/>merged"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P870["#870 Néron models and semistable abelian var…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P908["#908 Enhanced derived categories of sheaves<br/>merged"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P920["#920 global Galois deformation rings<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P928["#928 algebraic modular forms and Serre weights<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P938["#938 EtaleCohomologyFoundations: scheme étal…<br/>merged"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P948["#948 String structures, differential refinem…<br/>merged"]
P964["#964 FarguesFontaineDiamonds: the Fargues–Fo…<br/>ai-approved"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P966["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved"]
P968["#968 ModularSymbolsPadicLFunctions: modular …<br/>ai-approved"]
P970["#970 small ramification and abelian-variety …<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1000["#1000 Arakelov geometry and heights of abelia…<br/>ai-approved"]
P1001["#1001 weights and purity in étale cohomology<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1004["#1004 Faltings finiteness and isogeny theorems<br/>ai-approved"]
P1005["#1005 Hilbert modular varieties and quaternio…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1007["#1007 Galois representations attached to modu…<br/>ai-approved"]
P1013["#1013 Weight and level optimisation of residu…<br/>ai-approved"]
P1017["#1017 Heights, rational points and obstructions<br/>ai-approved"]
P1021["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-approved"]
P1034["#1034 Commutative algebra for deformation the…<br/>ai-approved"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1038["#1038 Shimura data, Hermitian domains and ade…<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1069["#1069 Automorphic bundles and classical autom…<br/>ai-approved"]
P1075["#1075 Potential modularity and compatible sys…<br/>ai-approved"]
P1077["#1077 Analytic and topological elliptic index…<br/>merged"]
P1090["#1090 Igusa varieties, compactified period fi…<br/>ai-approved"]
P1171["#1171 ArithmeticStatisticsPartI: families, he…<br/>ai-approved"]
P1173["#1173 ArithmeticStatisticsPartII: integral or…<br/>ai-approved"]
P1174["#1174 ArithmeticStatisticsPartIII: uniform or…<br/>ai-approved"]
P1180["#1180 ModularityAndLanglandsExtensions: modul…<br/>ai-approved"]
P1202["#1202 LanglandsParameterStacks: parameter sta…<br/>ai-approved"]
P1205["#1205 VectorBundlesAndIsocrystals: isocrystal…<br/>ai-approved"]
P1225["#1225 Jacobian challenge, Part II: relative J…<br/>ai-approved"]
P1230["#1230 Artin v-stacks, solid and lisse coeffic…<br/>ai-approved"]
P1235["#1235 geometric Satake and fusion<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1405["#1405 AbelianSchemesAndArithmeticModuliPartII…<br/>ai-approved"]
P1410["#1410 ramification of complete discretely val…<br/>merged"]
P1504["#1504 CongruenceSpectralGap: roadmap<br/>ai-approved"]
P1652["#1652 AlgebraicTopology: Layer form at the cu…<br/>merged"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
  P938 -.-> P813
  P938 -.-> P818
  P938 --> P848
  P938 --> P849
  P938 --> P850
  P938 --> P852
  P938 --> P856
  P938 --> P858
  P938 --> P870
  P938 --> P871
  P938 --> P873
  P938 --> P875
  P938 --> P879
  P938 -.-> P908
  P938 --> P913
  P938 --> P922
  P938 --> P924
  P938 --> P928
  P938 --> P929
  P938 --> P931
  P938 --> P940
  P938 --> P965
  P938 --> P966
  P938 --> P999
  P938 --> P1001
  P938 --> P1002
  P938 --> P1005
  P938 --> P1006
  P938 --> P1007
  P938 --> P1017
  P938 --> P1021
  P938 --> P1037
  P938 --> P1040
  P938 --> P1057
  P938 --> P1064
  P938 --> P1069
  P938 --> P1075
  P938 --> P1090
  P938 --> P1180
  P940 --> P816
  P940 -.-> P1410
  P942 -.-> P948
  P942 -.-> P1077
  P942 -.-> P1652
  P948 -.-> P1077
  P964 --> P820
  P964 --> P922
  P964 --> P965
  P965 --> P820
  P965 --> P875
  P965 --> P922
  P965 --> P927
  P966 --> P792
  P966 --> P848
  P966 --> P849
  P966 --> P852
  P966 --> P853
  P966 --> P858
  P966 --> P879
  P966 --> P913
  P966 --> P933
  P968 --> P854
  P968 --> P856
  P968 --> P858
  P968 --> P869
  P968 --> P871
  P968 --> P879
  P968 --> P913
  P968 --> P923
  P968 --> P924
  P968 --> P928
  P968 --> P940
  P968 --> P1689
  P970 --> P849
  P970 --> P850
  P970 --> P852
  P970 --> P856
  P970 --> P879
  P970 --> P923
  P970 --> P928
  P970 --> P931
  P970 --> P933
  P999 --> P792
  P999 --> P820
  P999 --> P849
  P999 --> P850
  P999 --> P853
  P999 --> P854
  P999 --> P856
  P999 --> P858
  P999 --> P871
  P999 --> P873
  P999 --> P875
  P999 --> P879
  P999 --> P924
  P999 --> P925
  P999 --> P927
  P999 --> P929
  P999 --> P931
  P999 --> P933
  P999 --> P965
  P999 --> P966
  P999 --> P1040
  P999 --> P1062
  P999 --> P1312
  P999 --> P1688
  P1000 --> P848
  P1000 --> P849
  P1000 --> P852
  P1000 --> P853
  P1000 --> P858
  P1000 --> P879
  P1000 --> P966
  P1000 --> P1002
  P1001 --> P849
  P1001 --> P850
  P1001 --> P852
  P1001 --> P856
  P1001 --> P857
  P1001 --> P868
  P1001 --> P873
  P1001 --> P879
  P1001 --> P913
  P1001 --> P928
  P1001 --> P929
  P1001 --> P931
  P1001 --> P940
  P1001 --> P1002
  P1001 --> P1044
  P1001 --> P1062
  P1002 --> P849
  P1002 --> P850
  P1002 --> P854
  P1002 --> P856
  P1002 --> P857
  P1002 --> P868
  P1002 --> P873
  P1002 --> P875
  P1002 --> P879
  P1002 --> P913
  P1002 --> P929
  P1002 --> P940
  P1002 --> P965
  P1002 --> P1307
  P1002 --> P1313
  P1002 --> P1504
  P1004 --> P792
  P1004 --> P848
  P1004 --> P849
  P1004 --> P852
  P1004 --> P853
  P1004 --> P856
  P1004 --> P858
  P1004 --> P879
  P1004 --> P929
  P1004 --> P933
  P1004 --> P940
  P1004 --> P966
  P1004 --> P1000
  P1004 --> P1001
  P1004 --> P1002
  P1004 --> P1225
  P1004 --> P1405
  P1005 --> P792
  P1005 --> P848
  P1005 --> P849
  P1005 --> P852
  P1005 --> P853
  P1005 --> P856
  P1005 --> P857
  P1005 --> P858
  P1005 --> P869
  P1005 --> P871
  P1005 --> P873
  P1005 --> P875
  P1005 --> P879
  P1005 --> P913
  P1005 --> P920
  P1005 --> P923
  P1005 --> P924
  P1005 --> P925
  P1005 --> P928
  P1005 --> P929
  P1005 --> P931
  P1005 --> P933
  P1005 --> P966
  P1005 --> P1001
  P1005 --> P1034
  P1005 --> P1037
  P1005 --> P1038
  P1005 --> P1688
  P1005 --> P1689
  P1006 --> P820
  P1006 --> P852
  P1006 --> P854
  P1006 --> P856
  P1006 --> P857
  P1006 --> P858
  P1006 --> P871
  P1006 --> P873
  P1006 --> P879
  P1006 --> P922
  P1006 --> P923
  P1006 --> P925
  P1006 --> P927
  P1006 --> P928
  P1006 --> P929
  P1006 --> P931
  P1006 --> P933
  P1006 --> P940
  P1006 --> P964
  P1006 --> P965
  P1006 --> P966
  P1006 --> P970
  P1006 --> P999
  P1006 --> P1001
  P1006 --> P1002
  P1006 --> P1037
  P1006 --> P1040
  P1006 --> P1062
  P1006 --> P1202
  P1006 --> P1205
  P1006 --> P1230
  P1006 --> P1235
  P1006 --> P1310
  P1006 --> P1688
  P1006 --> P1689
  P1007 --> P854
  P1007 --> P856
  P1007 --> P857
  P1007 --> P873
  P1007 --> P879
  P1007 --> P913
  P1007 --> P920
  P1007 --> P923
  P1007 --> P924
  P1007 --> P928
  P1007 --> P929
  P1007 --> P931
  P1007 --> P933
  P1007 --> P940
  P1007 --> P966
  P1007 --> P970
  P1007 --> P999
  P1007 --> P1001
  P1007 --> P1005
  P1007 --> P1006
  P1007 --> P1013
  P1007 --> P1306
  P1007 --> P1310
  P1007 --> P1689
  P1013 --> P852
  P1013 --> P856
  P1013 --> P858
  P1013 --> P879
  P1013 --> P913
  P1013 --> P920
  P1013 --> P923
  P1013 --> P928
  P1013 --> P931
  P1013 --> P1005
  P1013 --> P1037
  P1013 --> P1306
  P1013 --> P1689
  P1017 --> P792
  P1017 --> P848
  P1017 --> P849
  P1017 --> P850
  P1017 --> P851
  P1017 --> P852
  P1017 --> P853
  P1017 --> P857
  P1017 --> P858
  P1017 --> P869
  P1017 --> P879
  P1017 --> P1000
  P1017 --> P1171
  P1017 --> P1173
  P1017 --> P1174
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
click P813 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/813"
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
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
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
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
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
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1004 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1004"
click P1005 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1005"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1007 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1007"
click P1013 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1013"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1034 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1034"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1069 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1069"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1171 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1171"
click P1173 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1173"
click P1174 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1174"
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1405 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1405"
click P1410 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1410"
click P1504 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504"
click P1652 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1652"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P854,P856,P857,P858,P868,P869,P870,P871,P873,P875,P879,P913,P920,P922,P923,P924,P925,P927,P928,P929,P931 approved
  class P933,P940,P964,P965,P966,P968,P970,P999,P1000,P1001,P1002,P1004,P1005,P1006,P1007,P1013,P1017,P1021,P1034,P1037,P1038,P1040,P1044,P1057,P1062,P1064,P1069,P1075,P1090,P1171 approved
  class P1173,P1174,P1180,P1202,P1205,P1225,P1230,P1235,P1306,P1307,P1310,P1312,P1313,P1405,P1504,P1688,P1689 approved
  class P813,P818,P908,P938,P942,P948,P1077,P1410,P1652 merged
```

### Part 4 of 9 — dependency arrows from PRs #1018–#1062

```mermaid
flowchart LR
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P861["#861 Hilbert C-modules, Morita theory and re…<br/>merged"]
P866["#866 Operator K-theory, extensions, KK and E…<br/>merged"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P872["#872 Commutative algebra for deformation the…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P920["#920 global Galois deformation rings<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P928["#928 algebraic modular forms and Serre weights<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P966["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved"]
P968["#968 ModularSymbolsPadicLFunctions: modular …<br/>ai-approved"]
P970["#970 small ramification and abelian-variety …<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1000["#1000 Arakelov geometry and heights of abelia…<br/>ai-approved"]
P1001["#1001 weights and purity in étale cohomology<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1004["#1004 Faltings finiteness and isogeny theorems<br/>ai-approved"]
P1005["#1005 Hilbert modular varieties and quaternio…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1007["#1007 Galois representations attached to modu…<br/>ai-approved"]
P1013["#1013 Weight and level optimisation of residu…<br/>ai-approved"]
P1017["#1017 Heights, rational points and obstructions<br/>ai-approved"]
P1018["#1018 Modularity and modular parametrisations…<br/>ai-approved"]
P1019["#1019 Hida and Coleman families, periods, and…<br/>ai-approved"]
P1020["#1020 Classical Serre modularity over ℚ<br/>ai-approved"]
P1021["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-approved"]
P1027["#1027 Add unbounded-operator spectral, extens…<br/>merged"]
P1034["#1034 Commutative algebra for deformation the…<br/>ai-approved"]
P1035["#1035 Completed cohomology, homology and arit…<br/>ai-approved"]
P1036["#1036 Abelian varieties of GL₂-type and modul…<br/>ai-approved"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1038["#1038 Shimura data, Hermitian domains and ade…<br/>ai-approved"]
P1039["#1039 Dirichlet p-adic L-functions, special v…<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1042["#1042 Perfectoid quotients and their prismati…<br/>ai-approved"]
P1043["#1043 Coleman integration and noncritical Dir…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1046["#1046 Effective Diophantine methods and exact…<br/>ai-approved"]
P1048["#1048 Modularity of elliptic curves over imag…<br/>ai-approved"]
P1053["#1053 Toroidal compactifications and boundary…<br/>ai-approved"]
P1056["#1056 Formal connections, opers and Drinfeld–…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1058["#1058 GrothendieckTeichmuller: the profinite …<br/>no status label"]
P1059["#1059 EllipticPeriods: elliptic functions, pe…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grothend…<br/>ai-approved"]
P1061["#1061 LefschetzStructures: Lefschetz structur…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1075["#1075 Potential modularity and compatible sys…<br/>ai-approved"]
P1081["#1081 Potential automorphy infrastructure<br/>ai-approved"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1182["#1182 CrystallineLocalGlobalCompatibilityCM: …<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1309["#1309 Coleman power series<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1320["#1320 polylogarithm functions<br/>merged"]
P1418["#1418 ArithmeticKTheory: roadmap<br/>ai-approved"]
P1430["#1430 K3BlochGroups: roadmap<br/>ai-approved"]
P1470["#1470 MotivicEtaleKTheory: roadmap<br/>ai-approved"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
P1706["#1706 separate newform orbits by trace vector…<br/>merged"]
  P1018 --> P849
  P1018 --> P852
  P1018 --> P856
  P1018 --> P879
  P1018 --> P913
  P1018 --> P1004
  P1018 --> P1007
  P1018 --> P1013
  P1018 --> P1020
  P1019 --> P854
  P1019 --> P858
  P1019 --> P869
  P1019 --> P879
  P1019 --> P913
  P1019 --> P920
  P1019 --> P928
  P1019 --> P931
  P1019 --> P968
  P1019 --> P1001
  P1019 --> P1005
  P1019 --> P1013
  P1019 --> P1034
  P1019 --> P1039
  P1019 --> P1306
  P1019 --> P1307
  P1019 --> P1310
  P1019 --> P1689
  P1020 --> P850
  P1020 --> P856
  P1020 --> P858
  P1020 --> P879
  P1020 --> P920
  P1020 --> P923
  P1020 --> P924
  P1020 --> P928
  P1020 --> P931
  P1020 --> P970
  P1020 --> P999
  P1020 --> P1005
  P1020 --> P1006
  P1020 --> P1007
  P1020 --> P1013
  P1020 --> P1034
  P1020 --> P1037
  P1020 --> P1062
  P1020 --> P1312
  P1020 --> P1689
  P1021 --> P848
  P1021 --> P849
  P1021 --> P850
  P1021 --> P851
  P1021 --> P852
  P1021 --> P853
  P1021 --> P857
  P1021 --> P858
  P1021 --> P869
  P1021 --> P879
  P1021 --> P924
  P1021 --> P929
  P1021 --> P940
  P1021 --> P966
  P1021 --> P1000
  P1021 --> P1001
  P1021 --> P1002
  P1021 --> P1017
  P1021 --> P1043
  P1021 --> P1062
  P1021 -.-> P1199
  P1021 --> P1313
  P1021 --> P1418
  P1027 -.-> P861
  P1027 -.-> P866
  P1034 --> P858
  P1034 --> P872
  P1034 --> P1312
  P1034 --> P1689
  P1035 --> P848
  P1035 --> P854
  P1035 --> P858
  P1035 --> P871
  P1035 --> P913
  P1035 --> P933
  P1035 --> P1005
  P1035 --> P1034
  P1035 --> P1307
  P1035 --> P1312
  P1035 --> P1688
  P1035 --> P1689
  P1036 --> P849
  P1036 --> P852
  P1036 --> P856
  P1036 --> P879
  P1036 --> P913
  P1036 --> P928
  P1036 --> P931
  P1036 --> P966
  P1036 --> P970
  P1036 --> P1004
  P1036 --> P1006
  P1036 --> P1007
  P1036 --> P1018
  P1036 --> P1020
  P1037 --> P792
  P1037 --> P856
  P1037 --> P871
  P1037 --> P1167
  P1037 --> P1688
  P1038 --> P792
  P1038 --> P848
  P1038 --> P849
  P1038 --> P871
  P1038 --> P933
  P1038 --> P966
  P1038 --> P1037
  P1039 --> P854
  P1039 --> P924
  P1039 --> P1306
  P1039 --> P1309
  P1040 --> P848
  P1040 --> P849
  P1040 --> P850
  P1040 --> P856
  P1040 --> P873
  P1040 --> P875
  P1040 --> P924
  P1040 --> P929
  P1040 --> P931
  P1040 --> P965
  P1042 --> P857
  P1042 --> P868
  P1043 --> P792
  P1043 --> P851
  P1043 --> P854
  P1043 --> P1002
  P1043 --> P1039
  P1043 --> P1212
  P1043 -.-> P1320
  P1043 --> P1418
  P1043 --> P1430
  P1043 --> P1470
  P1044 --> P857
  P1044 --> P858
  P1044 --> P868
  P1044 --> P875
  P1044 --> P879
  P1044 --> P940
  P1044 -.-> P942
  P1044 --> P1042
  P1046 --> P849
  P1046 --> P851
  P1046 --> P852
  P1046 --> P879
  P1046 --> P913
  P1046 --> P929
  P1046 --> P1002
  P1046 --> P1017
  P1046 --> P1021
  P1046 --> P1043
  P1048 --> P848
  P1048 --> P849
  P1048 --> P850
  P1048 --> P852
  P1048 --> P856
  P1048 --> P871
  P1048 --> P873
  P1048 --> P879
  P1048 --> P913
  P1048 --> P920
  P1048 --> P923
  P1048 --> P931
  P1048 --> P933
  P1048 --> P970
  P1048 --> P1004
  P1048 --> P1006
  P1048 --> P1007
  P1048 --> P1034
  P1048 --> P1062
  P1048 --> P1075
  P1048 --> P1081
  P1048 --> P1182
  P1053 --> P792
  P1053 --> P848
  P1053 --> P849
  P1053 --> P852
  P1053 --> P853
  P1053 --> P858
  P1053 --> P879
  P1053 --> P913
  P1053 --> P933
  P1053 --> P966
  P1053 --> P1000
  P1053 --> P1002
  P1053 --> P1005
  P1053 --> P1038
  P1056 --> P848
  P1056 --> P857
  P1057 --> P857
  P1057 --> P868
  P1057 --> P1042
  P1057 --> P1044
  P1058 --> P850
  P1059 --> P913
  P1059 -.-> P1706
  P1060 --> P1227
  P1061 --> P929
  P1061 --> P1313
  P1062 --> P816
  P1062 --> P820
  P1062 --> P849
  P1062 --> P852
  P1062 --> P856
  P1062 --> P857
  P1062 --> P858
  P1062 --> P868
  P1062 --> P869
  P1062 --> P875
  P1062 --> P879
  P1062 --> P923
  P1062 --> P940
  P1062 --> P966
  P1062 --> P1002
  P1062 --> P1042
  P1062 --> P1044
  P1062 --> P1057
  P1062 --> P1307
  P1062 --> P1310
  P1062 --> P1312
  P1062 --> P1313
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
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P872 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/872"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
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
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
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
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1418 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1418"
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1706 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1706"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P854,P856,P857,P858,P868,P869,P871,P872,P873,P875,P879,P913,P920,P923,P924,P928,P929,P931,P933,P940,P965 approved
  class P966,P968,P970,P999,P1000,P1001,P1002,P1004,P1005,P1006,P1007,P1013,P1017,P1018,P1019,P1020,P1021,P1034,P1035,P1036,P1037,P1038,P1039,P1040,P1042,P1043,P1044,P1046,P1048,P1053 approved
  class P1056,P1057,P1059,P1060,P1061,P1062,P1075,P1081,P1167,P1182,P1212,P1227,P1306,P1307,P1309,P1310,P1312,P1313,P1418,P1430,P1470,P1688,P1689 approved
  class P861,P866,P942,P1027,P1199,P1320,P1706 merged
  class P1058 untagged
```

### Part 5 of 9 — dependency arrows from PRs #1063–#1149

```mermaid
flowchart LR
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P860["#860 C-algebras, operator spaces and approxi…<br/>merged"]
P861["#861 Hilbert C-modules, Morita theory and re…<br/>merged"]
P866["#866 Operator K-theory, extensions, KK and E…<br/>merged"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P920["#920 global Galois deformation rings<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P928["#928 algebraic modular forms and Serre weights<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P966["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved"]
P970["#970 small ramification and abelian-variety …<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1001["#1001 weights and purity in étale cohomology<br/>ai-approved"]
P1005["#1005 Hilbert modular varieties and quaternio…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1007["#1007 Galois representations attached to modu…<br/>ai-approved"]
P1013["#1013 Weight and level optimisation of residu…<br/>ai-approved"]
P1019["#1019 Hida and Coleman families, periods, and…<br/>ai-approved"]
P1020["#1020 Classical Serre modularity over ℚ<br/>ai-approved"]
P1021["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-approved"]
P1034["#1034 Commutative algebra for deformation the…<br/>ai-approved"]
P1035["#1035 Completed cohomology, homology and arit…<br/>ai-approved"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1038["#1038 Shimura data, Hermitian domains and ade…<br/>ai-approved"]
P1039["#1039 Dirichlet p-adic L-functions, special v…<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1042["#1042 Perfectoid quotients and their prismati…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1053["#1053 Toroidal compactifications and boundary…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1063["#1063 Metaplectic groups, Weil representation…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1065["#1065 Prismatic cohomology, Part II: Nygaard …<br/>ai-approved"]
P1066["#1066 Ordinary automorphic forms and ordinary…<br/>ai-approved"]
P1069["#1069 Automorphic bundles and classical autom…<br/>ai-approved"]
P1070["#1070 Prismatic cohomology, Part III: étale a…<br/>ai-approved"]
P1071["#1071 GL₂ modularity lifting<br/>ai-approved"]
P1075["#1075 Potential modularity and compatible sys…<br/>ai-approved"]
P1077["#1077 Analytic and topological elliptic index…<br/>merged"]
P1080["#1080 Prismatic cohomology, Part IV: logarith…<br/>ai-approved"]
P1081["#1081 Potential automorphy infrastructure<br/>ai-approved"]
P1084["#1084 Hodge–Tate theory, canonical subgroups …<br/>ai-approved"]
P1085["#1085 Shimura towers and perfectoid represent…<br/>ai-approved"]
P1087["#1087 Reusable infrastructure for torsion in …<br/>ai-approved"]
P1090["#1090 Igusa varieties, compactified period fi…<br/>ai-approved"]
P1102["#1102 finite étale covers of punctured spectr…<br/>merged"]
P1103["#1103 purity of the branch locus<br/>merged"]
P1104["#1104 Abhyankar&#x27;s lemma for a regular di…<br/>merged"]
P1124["#1124 Kac–Moody algebras, integrable modules …<br/>merged"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1137["#1137 Specify central twisted crossed product…<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1145["#1145 Share real/complex smooth tensors and c…<br/>ai-approved"]
P1149["#1149 Specify Heisenberg imprimitivity for ph…<br/>ai-approved"]
P1205["#1205 VectorBundlesAndIsocrystals: isocrystal…<br/>ai-approved"]
P1209["#1209 RelativeFarguesFontaine: relative Fargu…<br/>ai-approved"]
P1230["#1230 Artin v-stacks, solid and lisse coeffic…<br/>ai-approved"]
P1235["#1235 geometric Satake and fusion<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
  P1063 --> P792
  P1063 --> P851
  P1063 --> P856
  P1063 --> P924
  P1063 --> P925
  P1063 --> P931
  P1063 --> P999
  P1063 --> P1037
  P1063 --> P1688
  P1064 --> P849
  P1064 --> P853
  P1064 --> P854
  P1064 --> P857
  P1064 --> P868
  P1064 --> P875
  P1064 --> P879
  P1064 --> P913
  P1064 --> P940
  P1064 --> P966
  P1064 --> P1035
  P1064 --> P1040
  P1064 --> P1044
  P1064 --> P1057
  P1064 --> P1062
  P1064 --> P1065
  P1064 --> P1070
  P1064 --> P1080
  P1065 --> P857
  P1065 --> P868
  P1065 --> P1042
  P1065 --> P1044
  P1065 --> P1057
  P1066 --> P856
  P1066 --> P858
  P1066 --> P920
  P1066 --> P923
  P1066 --> P928
  P1066 --> P931
  P1066 --> P1005
  P1066 --> P1007
  P1066 --> P1013
  P1066 --> P1019
  P1066 --> P1020
  P1066 --> P1034
  P1066 --> P1039
  P1066 --> P1062
  P1066 --> P1306
  P1066 --> P1307
  P1066 --> P1689
  P1069 --> P792
  P1069 --> P816
  P1069 --> P848
  P1069 --> P849
  P1069 --> P853
  P1069 --> P868
  P1069 --> P871
  P1069 --> P875
  P1069 --> P879
  P1069 --> P928
  P1069 --> P933
  P1069 --> P940
  P1069 --> P965
  P1069 --> P966
  P1069 --> P1005
  P1069 --> P1038
  P1069 --> P1040
  P1069 --> P1053
  P1069 --> P1062
  P1069 --> P1064
  P1069 --> P1080
  P1070 --> P820
  P1070 --> P857
  P1070 --> P868
  P1070 --> P875
  P1070 --> P879
  P1070 --> P940
  P1070 --> P1042
  P1070 --> P1044
  P1070 --> P1057
  P1070 --> P1065
  P1070 --> P1310
  P1071 --> P856
  P1071 --> P858
  P1071 --> P879
  P1071 --> P913
  P1071 --> P920
  P1071 --> P923
  P1071 --> P928
  P1071 --> P931
  P1071 --> P970
  P1071 --> P1005
  P1071 --> P1007
  P1071 --> P1013
  P1071 --> P1020
  P1071 --> P1034
  P1071 --> P1062
  P1071 --> P1066
  P1071 --> P1306
  P1071 --> P1312
  P1071 --> P1689
  P1075 --> P792
  P1075 --> P848
  P1075 --> P849
  P1075 --> P850
  P1075 --> P852
  P1075 --> P853
  P1075 --> P856
  P1075 --> P858
  P1075 --> P879
  P1075 --> P920
  P1075 --> P923
  P1075 --> P928
  P1075 --> P931
  P1075 --> P933
  P1075 --> P970
  P1075 --> P999
  P1075 --> P1001
  P1075 --> P1005
  P1075 --> P1006
  P1075 --> P1007
  P1075 --> P1013
  P1075 --> P1019
  P1075 --> P1020
  P1075 --> P1034
  P1075 --> P1037
  P1075 --> P1062
  P1075 --> P1066
  P1075 --> P1071
  P1075 --> P1689
  P1077 -.-> P860
  P1077 -.-> P861
  P1077 -.-> P866
  P1080 --> P820
  P1080 --> P857
  P1080 --> P868
  P1080 --> P875
  P1080 --> P922
  P1080 --> P1042
  P1080 --> P1044
  P1080 --> P1057
  P1080 --> P1062
  P1080 --> P1065
  P1080 --> P1070
  P1081 --> P854
  P1081 --> P856
  P1081 --> P871
  P1081 --> P879
  P1081 --> P920
  P1081 --> P923
  P1081 --> P924
  P1081 --> P925
  P1081 --> P931
  P1081 --> P966
  P1081 --> P999
  P1081 --> P1006
  P1081 --> P1007
  P1081 --> P1019
  P1081 --> P1021
  P1081 --> P1034
  P1081 --> P1038
  P1081 --> P1062
  P1081 --> P1075
  P1081 --> P1084
  P1081 --> P1085
  P1081 --> P1087
  P1081 --> P1090
  P1081 --> P1688
  P1081 --> P1689
  P1084 --> P820
  P1084 --> P849
  P1084 --> P852
  P1084 --> P853
  P1084 --> P857
  P1084 --> P875
  P1084 --> P879
  P1084 --> P922
  P1084 --> P933
  P1084 --> P966
  P1084 --> P1005
  P1084 --> P1038
  P1084 --> P1053
  P1084 --> P1062
  P1084 --> P1064
  P1084 --> P1069
  P1084 --> P1080
  P1085 --> P792
  P1085 --> P816
  P1085 --> P820
  P1085 --> P848
  P1085 --> P933
  P1085 --> P966
  P1085 --> P1005
  P1085 --> P1038
  P1085 --> P1042
  P1085 --> P1053
  P1085 --> P1069
  P1085 --> P1084
  P1087 --> P871
  P1087 --> P913
  P1087 --> P925
  P1087 --> P929
  P1087 --> P999
  P1087 --> P1006
  P1087 --> P1035
  P1087 --> P1040
  P1087 --> P1053
  P1087 --> P1062
  P1087 --> P1069
  P1087 --> P1084
  P1087 --> P1085
  P1087 --> P1689
  P1090 --> P792
  P1090 --> P820
  P1090 --> P849
  P1090 --> P852
  P1090 --> P858
  P1090 --> P871
  P1090 --> P873
  P1090 --> P875
  P1090 --> P879
  P1090 --> P922
  P1090 --> P927
  P1090 --> P965
  P1090 --> P966
  P1090 --> P999
  P1090 --> P1006
  P1090 --> P1040
  P1090 --> P1053
  P1090 --> P1062
  P1090 --> P1084
  P1090 --> P1085
  P1090 --> P1087
  P1090 --> P1205
  P1090 --> P1209
  P1090 --> P1230
  P1090 --> P1235
  P1090 --> P1688
  P1090 --> P1689
  P1142 -.-> P861
  P1145 --> P854
  P1145 --> P1037
  P1149 -.-> P861
  P1149 -.-> P1137
  P1149 --> P1145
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
click P860 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/860"
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P873 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/873"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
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
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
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
click P1035 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1035"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1038"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1053 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1053"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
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
click P1102 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1102"
click P1103 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1103"
click P1104 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1104"
click P1124 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1124"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1137 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1137"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1145 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1145"
click P1149 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1149"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1235 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1235"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1312 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1312"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P854,P856,P857,P858,P868,P871,P873,P875,P879,P913,P920,P922,P923,P924,P925,P927,P928,P929,P931,P933,P940 approved
  class P965,P966,P970,P999,P1001,P1005,P1006,P1007,P1013,P1019,P1020,P1021,P1034,P1035,P1037,P1038,P1039,P1040,P1042,P1044,P1053,P1057,P1062,P1063,P1064,P1065,P1066,P1069,P1070,P1071 approved
  class P1075,P1080,P1081,P1084,P1085,P1087,P1090,P1145,P1149,P1205,P1209,P1230,P1235,P1306,P1307,P1310,P1312,P1688,P1689 approved
  class P860,P861,P866,P1077,P1102,P1103,P1104,P1124,P1126,P1137,P1142 merged
```

### Part 6 of 9 — dependency arrows from PRs #1154–#1232

```mermaid
flowchart LR
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P861["#861 Hilbert C-modules, Morita theory and re…<br/>merged"]
P866["#866 Operator K-theory, extensions, KK and E…<br/>merged"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P870["#870 Néron models and semistable abelian var…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P899["#899 GroebnerGeometry: graded projective fam…<br/>merged"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P920["#920 global Galois deformation rings<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P923["#923 local Galois deformation rings and thei…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P936["#936 Four-manifold topology, controlled surg…<br/>ai-approved"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P964["#964 FarguesFontaineDiamonds: the Fargues–Fo…<br/>ai-approved"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1007["#1007 Galois representations attached to modu…<br/>ai-approved"]
P1018["#1018 Modularity and modular parametrisations…<br/>ai-approved"]
P1019["#1019 Hida and Coleman families, periods, and…<br/>ai-approved"]
P1020["#1020 Classical Serre modularity over ℚ<br/>ai-approved"]
P1034["#1034 Commutative algebra for deformation the…<br/>ai-approved"]
P1035["#1035 Completed cohomology, homology and arit…<br/>ai-approved"]
P1036["#1036 Abelian varieties of GL₂-type and modul…<br/>ai-approved"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1046["#1046 Effective Diophantine methods and exact…<br/>ai-approved"]
P1048["#1048 Modularity of elliptic curves over imag…<br/>ai-approved"]
P1056["#1056 Formal connections, opers and Drinfeld–…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1063["#1063 Metaplectic groups, Weil representation…<br/>ai-approved"]
P1070["#1070 Prismatic cohomology, Part III: étale a…<br/>ai-approved"]
P1071["#1071 GL₂ modularity lifting<br/>ai-approved"]
P1075["#1075 Potential modularity and compatible sys…<br/>ai-approved"]
P1077["#1077 Analytic and topological elliptic index…<br/>merged"]
P1081["#1081 Potential automorphy infrastructure<br/>ai-approved"]
P1084["#1084 Hodge–Tate theory, canonical subgroups …<br/>ai-approved"]
P1087["#1087 Reusable infrastructure for torsion in …<br/>ai-approved"]
P1090["#1090 Igusa varieties, compactified period fi…<br/>ai-approved"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1145["#1145 Share real/complex smooth tensors and c…<br/>ai-approved"]
P1149["#1149 Specify Heisenberg imprimitivity for ph…<br/>ai-approved"]
P1154["#1154 InductionRestrictionPartII: fixed fiber…<br/>ai-approved"]
P1155["#1155 Specify compact quantum metric spaces a…<br/>ai-approved"]
P1158["#1158 Spectral manifolds: reconstruction, rea…<br/>ai-approved"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1171["#1171 ArithmeticStatisticsPartI: families, he…<br/>ai-approved"]
P1172["#1172 ArithmeticStatisticsPartIV: finite grou…<br/>ai-approved"]
P1173["#1173 ArithmeticStatisticsPartII: integral or…<br/>ai-approved"]
P1174["#1174 ArithmeticStatisticsPartIII: uniform or…<br/>ai-approved"]
P1175["#1175 ArithmeticStatisticsPartV: fields and c…<br/>ai-approved"]
P1180["#1180 ModularityAndLanglandsExtensions: modul…<br/>ai-approved"]
P1182["#1182 CrystallineLocalGlobalCompatibilityCM: …<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1202["#1202 LanglandsParameterStacks: parameter sta…<br/>ai-approved"]
P1205["#1205 VectorBundlesAndIsocrystals: isocrystal…<br/>ai-approved"]
P1208["#1208 WeilConjectures: Weil conjectures and c…<br/>ai-approved"]
P1209["#1209 RelativeFarguesFontaine: relative Fargu…<br/>ai-approved"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1215["#1215 ClassFieldTheory: correct hypotheses, c…<br/>merged"]
P1222["#1222 OrthogonalTamagawaAndLatticeMass: compa…<br/>ai-approved"]
P1225["#1225 Jacobian challenge, Part II: relative J…<br/>ai-approved"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1229["#1229 K-theory of schemes, localisation and o…<br/>ai-approved"]
P1230["#1230 Artin v-stacks, solid and lisse coeffic…<br/>ai-approved"]
P1232["#1232 Relative Jacobians and integral models …<br/>ai-approved"]
P1272["#1272 Euler systems, Kolyvagin systems and hi…<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1320["#1320 polylogarithm functions<br/>merged"]
P1472["#1472 GenericDoublePointInterpolation: roadmap<br/>ai-approved"]
P1495["#1495 SieveMethodsAndPrimePatterns: roadmap<br/>ai-approved"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
  P1154 --> P850
  P1155 -.-> P866
  P1155 --> P1145
  P1155 --> P1149
  P1158 --> P854
  P1158 -.-> P861
  P1158 -.-> P866
  P1158 --> P925
  P1158 --> P936
  P1158 -.-> P1077
  P1158 --> P1155
  P1167 -.-> P1126
  P1167 -.-> P1320
  P1171 --> P792
  P1171 --> P849
  P1171 --> P850
  P1171 --> P851
  P1171 --> P852
  P1171 --> P858
  P1171 --> P869
  P1171 --> P879
  P1171 --> P929
  P1171 --> P1040
  P1171 -.-> P1126
  P1171 --> P1167
  P1171 --> P1272
  P1172 -.-> P1126
  P1172 --> P1167
  P1172 --> P1171
  P1173 --> P849
  P1173 --> P851
  P1173 --> P852
  P1173 --> P853
  P1173 --> P858
  P1173 --> P869
  P1173 --> P1167
  P1173 --> P1171
  P1174 --> P792
  P1174 --> P849
  P1174 --> P850
  P1174 --> P851
  P1174 --> P858
  P1174 --> P869
  P1174 --> P924
  P1174 --> P929
  P1174 -.-> P1126
  P1174 --> P1167
  P1174 --> P1171
  P1174 --> P1173
  P1175 --> P792
  P1175 --> P850
  P1175 --> P851
  P1175 -.-> P1126
  P1175 --> P1154
  P1175 --> P1167
  P1175 --> P1171
  P1175 --> P1172
  P1175 --> P1173
  P1175 --> P1174
  P1175 --> P1472
  P1175 --> P1495
  P1180 --> P792
  P1180 --> P854
  P1180 --> P856
  P1180 --> P857
  P1180 --> P858
  P1180 --> P871
  P1180 --> P879
  P1180 --> P913
  P1180 --> P923
  P1180 --> P924
  P1180 --> P925
  P1180 --> P931
  P1180 --> P964
  P1180 --> P999
  P1180 --> P1006
  P1180 --> P1007
  P1180 --> P1018
  P1180 --> P1019
  P1180 --> P1020
  P1180 --> P1034
  P1180 --> P1036
  P1180 --> P1037
  P1180 --> P1046
  P1180 --> P1048
  P1180 --> P1062
  P1180 --> P1063
  P1180 --> P1071
  P1180 --> P1075
  P1180 --> P1081
  P1180 --> P1084
  P1180 -.-> P1126
  P1180 --> P1171
  P1180 --> P1182
  P1180 --> P1202
  P1180 --> P1310
  P1180 --> P1688
  P1180 --> P1689
  P1182 --> P856
  P1182 --> P871
  P1182 --> P920
  P1182 --> P923
  P1182 --> P1006
  P1182 --> P1019
  P1182 --> P1034
  P1182 --> P1035
  P1182 --> P1062
  P1182 --> P1075
  P1182 --> P1081
  P1182 --> P1087
  P1182 --> P1090
  P1182 --> P1688
  P1182 --> P1689
  P1199 -.-> P899
  P1202 --> P856
  P1202 --> P1034
  P1202 --> P1056
  P1202 --> P1688
  P1202 --> P1689
  P1205 --> P820
  P1205 --> P857
  P1205 --> P879
  P1205 --> P922
  P1205 --> P927
  P1205 --> P940
  P1205 --> P964
  P1205 --> P1002
  P1205 --> P1044
  P1205 --> P1062
  P1205 --> P1070
  P1205 --> P1310
  P1208 --> P848
  P1208 --> P849
  P1208 --> P850
  P1208 --> P856
  P1208 --> P870
  P1208 --> P929
  P1208 --> P1002
  P1208 --> P1040
  P1208 --> P1062
  P1208 --> P1313
  P1209 --> P820
  P1209 --> P940
  P1209 --> P964
  P1209 --> P1034
  P1209 --> P1044
  P1209 --> P1062
  P1209 --> P1205
  P1212 -.-> P1142
  P1212 --> P1227
  P1222 --> P792
  P1222 --> P851
  P1222 --> P999
  P1222 --> P1175
  P1225 --> P848
  P1225 --> P849
  P1225 --> P852
  P1225 --> P853
  P1227 -.-> P942
  P1227 -.-> P1142
  P1229 --> P853
  P1229 -.-> P1142
  P1229 --> P1212
  P1229 --> P1227
  P1230 --> P820
  P1230 --> P875
  P1230 --> P922
  P1230 --> P927
  P1230 --> P965
  P1230 --> P1062
  P1230 --> P1205
  P1230 --> P1209
  P1230 --> P1227
  P1230 --> P1688
  P1232 --> P848
  P1232 --> P849
  P1232 --> P852
  P1232 --> P853
  P1232 --> P879
  P1232 --> P1225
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
click P861 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/861"
click P866 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/866"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P875 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/875"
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
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P964 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/964"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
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
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1071 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1071"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1077 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1077"
click P1081 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1081"
click P1084 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1084"
click P1087 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1087"
click P1090 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1090"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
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
click P1180 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1180"
click P1182 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1182"
click P1199 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1199"
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1208 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1208"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1222 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1222"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
click P1232 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1232"
click P1272 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1272"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1472 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1472"
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P820,P848,P849,P850,P851,P852,P853,P854,P856,P857,P858,P869,P870,P871,P875,P879,P913,P920,P922,P923,P924,P925,P927,P929,P931,P936,P940,P964,P965 approved
  class P999,P1002,P1006,P1007,P1018,P1019,P1020,P1034,P1035,P1036,P1037,P1040,P1044,P1046,P1048,P1056,P1062,P1063,P1070,P1071,P1075,P1081,P1084,P1087,P1090,P1145,P1149,P1154,P1155,P1158 approved
  class P1167,P1171,P1172,P1173,P1174,P1175,P1180,P1182,P1202,P1205,P1208,P1209,P1212,P1222,P1225,P1227,P1229,P1230,P1232,P1272,P1310,P1313,P1472,P1495,P1688,P1689 approved
  class P861,P866,P899,P942,P1077,P1126,P1142,P1199,P1215,P1320 merged
```

### Part 7 of 9 — dependency arrows from PRs #1235–#1424

```mermaid
flowchart LR
P223["#223 Finite subgroups and McKay corresponden…<br/>merged"]
P447["#447 ChevalleyGroups: consume the integral c…<br/>merged"]
P617["#617 fix(LocalFieldsRamification): supply Ha…<br/>awaiting-reviewer"]
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P816["#816 Perfectoid towers: finite quotients, cl…<br/>ai-approved"]
P820["#820 Diamonds and v-stacks<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P870["#870 Néron models and semistable abelian var…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P927["#927 six operations and duality for diamonds<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P936["#936 Four-manifold topology, controlled surg…<br/>ai-approved"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P948["#948 String structures, differential refinem…<br/>merged"]
P965["#965 AdicCoefficientsAndComparisons: adic co…<br/>ai-approved"]
P966["#966 PELModuli: Siegel and PEL moduli problems<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1017["#1017 Heights, rational points and obstructions<br/>ai-approved"]
P1021["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1043["#1043 Coleman integration and noncritical Dir…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1063["#1063 Metaplectic groups, Weil representation…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1065["#1065 Prismatic cohomology, Part II: Nygaard …<br/>ai-approved"]
P1077["#1077 Analytic and topological elliptic index…<br/>merged"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1171["#1171 ArithmeticStatisticsPartI: families, he…<br/>ai-approved"]
P1172["#1172 ArithmeticStatisticsPartIV: finite grou…<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1202["#1202 LanglandsParameterStacks: parameter sta…<br/>ai-approved"]
P1205["#1205 VectorBundlesAndIsocrystals: isocrystal…<br/>ai-approved"]
P1209["#1209 RelativeFarguesFontaine: relative Fargu…<br/>ai-approved"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1215["#1215 ClassFieldTheory: correct hypotheses, c…<br/>merged"]
P1225["#1225 Jacobian challenge, Part II: relative J…<br/>ai-approved"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1229["#1229 K-theory of schemes, localisation and o…<br/>ai-approved"]
P1230["#1230 Artin v-stacks, solid and lisse coeffic…<br/>ai-approved"]
P1235["#1235 geometric Satake and fusion<br/>ai-approved"]
P1248["#1248 Grothendieck groups, Cartan maps and Eu…<br/>ai-approved"]
P1260["#1260 cyclotomic class groups, Stickelberger …<br/>ai-approved"]
P1266["#1266 hermitian K-theory of Poincaré categories<br/>ai-approved"]
P1272["#1272 Euler systems, Kolyvagin systems and hi…<br/>ai-approved"]
P1281["#1281 K-theory of finite and local fields<br/>ai-approved"]
P1285["#1285 Specify K3 surfaces, periods, cones and…<br/>ai-approved"]
P1287["#1287 HomotopySpheres: smooth recognition and…<br/>merged"]
P1302["#1302 K₂ symbols and Brauer groups<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1309["#1309 Coleman power series<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1312["#1312 p-adic local Langlands for GL₂(ℚₚ)<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1314["#1314 Habiro cyclotomic completions<br/>ai-approved · awaiting-author"]
P1320["#1320 polylogarithm functions<br/>merged"]
P1332["#1332 ReductiveGroups: integral Chevalley–Dem…<br/>merged"]
P1334["#1334 CFSGStatement: share Chevalley ambient …<br/>merged"]
P1351["#1351 QWittVectors: roadmap<br/>ai-approved"]
P1360["#1360 ColemanIntegrationPartII: roadmap<br/>ai-approved"]
P1364["#1364 CohomologyComparisonsPartII: roadmap<br/>ai-approved"]
P1375["#1375 K3SurfacesAndSymplecticBoundedness: roa…<br/>ai-approved"]
P1391["#1391 QSeriesPartitionsAndMockModularForms: r…<br/>ai-approved"]
P1405["#1405 AbelianSchemesAndArithmeticModuliPartII…<br/>ai-approved"]
P1410["#1410 ramification of complete discretely val…<br/>merged"]
P1411["#1411 IntegralLattices: dyadic classification…<br/>awaiting-reviewer"]
P1418["#1418 ArithmeticKTheory: roadmap<br/>ai-approved"]
P1421["#1421 ProbabilisticAndMetricNumberTheory: roa…<br/>ai-approved"]
P1424["#1424 Polylogarithms: roadmap<br/>ai-approved"]
P1430["#1430 K3BlochGroups: roadmap<br/>ai-approved"]
P1461["#1461 BorelRegulators: roadmap<br/>ai-approved"]
P1470["#1470 MotivicEtaleKTheory: roadmap<br/>ai-approved"]
P1652["#1652 AlgebraicTopology: Layer form at the cu…<br/>merged"]
P1663["#1663 Specify intersections, representatives …<br/>merged"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier descen…<br/>ai-approved"]
  P1235 --> P820
  P1235 --> P850
  P1235 --> P857
  P1235 --> P879
  P1235 --> P927
  P1235 --> P965
  P1235 --> P1040
  P1235 --> P1062
  P1235 --> P1202
  P1235 --> P1205
  P1235 --> P1209
  P1235 --> P1230
  P1235 --> P1313
  P1235 --> P1688
  P1248 --> P792
  P1248 -.-> P1142
  P1248 --> P1212
  P1248 --> P1227
  P1248 --> P1229
  P1260 --> P940
  P1260 --> P1306
  P1260 --> P1689
  P1266 --> P851
  P1266 --> P1212
  P1272 --> P856
  P1272 --> P858
  P1272 --> P869
  P1272 --> P1306
  P1281 --> P851
  P1281 --> P857
  P1281 --> P858
  P1281 --> P1044
  P1281 -.-> P1142
  P1281 --> P1212
  P1281 --> P1227
  P1281 --> P1229
  P1281 --> P1248
  P1281 --> P1266
  P1281 --> P1302
  P1285 --> P848
  P1285 --> P852
  P1285 --> P853
  P1285 --> P870
  P1285 --> P936
  P1285 -.-> P1077
  P1285 --> P1747
  P1287 -.-> P942
  P1287 -.-> P948
  P1287 -.-> P1077
  P1287 -.-> P1652
  P1287 -.-> P1663
  P1302 -.-> P1142
  P1302 --> P1212
  P1302 --> P1227
  P1302 --> P1229
  P1302 --> P1248
  P1306 --> P1689
  P1307 --> P940
  P1307 -.-> P1142
  P1307 --> P1212
  P1307 --> P1306
  P1307 --> P1688
  P1307 --> P1689
  P1309 --> P1306
  P1310 --> P816
  P1310 --> P857
  P1310 --> P940
  P1310 --> P1306
  P1310 --> P1307
  P1310 --> P1309
  P1312 --> P940
  P1312 --> P1307
  P1312 --> P1310
  P1312 --> P1688
  P1312 --> P1689
  P1313 --> P848
  P1313 -.-> P1199
  P1313 --> P1229
  P1313 --> P1281
  P1334 -.-> P447
  P1334 -.-> P1332
  P1351 --> P857
  P1351 --> P868
  P1351 --> P1044
  P1351 --> P1057
  P1351 --> P1065
  P1351 --> P1229
  P1351 --> P1281
  P1351 --> P1314
  P1360 --> P940
  P1360 --> P1002
  P1360 --> P1021
  P1360 --> P1043
  P1360 -.-> P1199
  P1364 --> P857
  P1364 --> P940
  P1364 --> P1002
  P1364 --> P1043
  P1364 --> P1044
  P1364 --> P1062
  P1364 --> P1064
  P1375 -.-> P223
  P1375 --> P848
  P1375 --> P853
  P1375 --> P857
  P1375 --> P870
  P1375 -.-> P1077
  P1375 --> P1285
  P1375 --> P1307
  P1391 --> P851
  P1391 --> P925
  P1391 --> P1063
  P1391 --> P1172
  P1391 --> P1314
  P1405 --> P792
  P1405 --> P848
  P1405 --> P849
  P1405 --> P850
  P1405 --> P851
  P1405 --> P853
  P1405 --> P879
  P1405 --> P929
  P1405 --> P933
  P1405 --> P966
  P1405 --> P1017
  P1405 --> P1171
  P1405 --> P1225
  P1410 -.-> P1215
  P1410 --> P1411
  P1411 --> P617
  P1418 --> P792
  P1418 --> P851
  P1418 --> P858
  P1418 --> P869
  P1418 --> P871
  P1418 --> P924
  P1418 --> P1212
  P1418 --> P1227
  P1418 --> P1229
  P1418 --> P1248
  P1418 --> P1260
  P1418 --> P1266
  P1418 --> P1281
  P1418 --> P1302
  P1418 --> P1306
  P1421 -.-> P1126
  P1421 --> P1167
  P1424 --> P848
  P1424 --> P853
  P1424 --> P999
  P1424 --> P1043
  P1424 --> P1212
  P1424 --> P1227
  P1424 --> P1229
  P1424 --> P1281
  P1424 --> P1302
  P1424 --> P1306
  P1424 --> P1313
  P1424 -.-> P1320
  P1424 --> P1418
  P1424 --> P1430
  P1424 --> P1461
  P1424 --> P1470
click P223 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/223"
click P447 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/447"
click P617 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/617"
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
click P868 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/868"
click P869 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/869"
click P870 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/870"
click P871 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/871"
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/927"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P933 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/933"
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P965 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/965"
click P966 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/966"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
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
click P1202 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1202"
click P1205 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1205"
click P1209 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1209"
click P1212 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1212"
click P1215 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1215"
click P1225 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1225"
click P1227 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1227"
click P1229 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1229"
click P1230 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1230"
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
click P1314 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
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
click P1430 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1430"
click P1461 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1461"
click P1470 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1470"
click P1652 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1652"
click P1663 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1663"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P816,P820,P848,P849,P850,P851,P852,P853,P856,P857,P858,P868,P869,P870,P871,P879,P924,P925,P927,P929,P933,P936,P940,P965,P966,P999,P1002,P1017,P1021 approved
  class P1040,P1043,P1044,P1057,P1062,P1063,P1064,P1065,P1167,P1171,P1172,P1202,P1205,P1209,P1212,P1225,P1227,P1229,P1230,P1235,P1248,P1260,P1266,P1272,P1281,P1285,P1302,P1306,P1307,P1309 approved
  class P1310,P1312,P1313,P1314,P1351,P1360,P1364,P1375,P1391,P1405,P1418,P1421,P1424,P1430,P1461,P1470,P1688,P1689,P1747 approved
  class P223,P447,P942,P948,P1077,P1126,P1142,P1199,P1215,P1287,P1320,P1332,P1334,P1410,P1652,P1663 merged
  class P617,P1411 reviewer
```

### Part 8 of 9 — dependency arrows from PRs #1425–#1520

```mermaid
flowchart LR
P792["#792 adelic algebraic groups (depends on #785)<br/>ai-approved"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P854["#854 Locally analytic distributions, growth …<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P869["#869 Selmer groups, Selmer complexes and Iwa…<br/>ai-approved"]
P871["#871 Arithmetic locally symmetric spaces and…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P913["#913 modular curves, part II — uniformizatio…<br/>ai-approved"]
P922["#922 étale cohomology of diamonds and its fo…<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P928["#928 algebraic modular forms and Serre weights<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P931["#931 GL₂ automorphic representations and tra…<br/>ai-approved"]
P933["#933 complex Shimura varieties and canonical…<br/>ai-approved"]
P936["#936 Four-manifold topology, controlled surg…<br/>ai-approved"]
P940["#940 PadicPeriodRings: p-adic period rings f…<br/>ai-approved"]
P948["#948 String structures, differential refinem…<br/>merged"]
P968["#968 ModularSymbolsPadicLFunctions: modular …<br/>ai-approved"]
P970["#970 small ramification and abelian-variety …<br/>ai-approved"]
P999["#999 endoscopic transfer and unitary trace c…<br/>ai-approved"]
P1001["#1001 weights and purity in étale cohomology<br/>ai-approved"]
P1002["#1002 p-adic differential equations, rigid co…<br/>ai-approved"]
P1006["#1006 regular algebraic automorphic Galois re…<br/>ai-approved"]
P1021["#1021 Anabelian geometry and nonabelian Chabauty<br/>ai-approved"]
P1027["#1027 Add unbounded-operator spectral, extens…<br/>merged"]
P1037["#1037 Automorphic forms on reductive groups<br/>ai-approved"]
P1039["#1039 Dirichlet p-adic L-functions, special v…<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1042["#1042 Perfectoid quotients and their prismati…<br/>ai-approved"]
P1043["#1043 Coleman integration and noncritical Dir…<br/>ai-approved"]
P1044["#1044 Integral Ainf cohomology and Breuil–Kis…<br/>ai-approved"]
P1057["#1057 Prismatic cohomology, Part I: delta rin…<br/>ai-approved"]
P1062["#1062 p-adic Hodge theory and geometric compa…<br/>ai-approved"]
P1063["#1063 Metaplectic groups, Weil representation…<br/>ai-approved"]
P1064["#1064 p-adic cohomology comparisons<br/>ai-approved"]
P1065["#1065 Prismatic cohomology, Part II: Nygaard …<br/>ai-approved"]
P1070["#1070 Prismatic cohomology, Part III: étale a…<br/>ai-approved"]
P1075["#1075 Potential modularity and compatible sys…<br/>ai-approved"]
P1126["#1126 Analytic number theory, Part I<br/>merged"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1167["#1167 AnalyticNumberTheoryPartII: special fun…<br/>ai-approved"]
P1172["#1172 ArithmeticStatisticsPartIV: finite grou…<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1208["#1208 WeilConjectures: Weil conjectures and c…<br/>ai-approved"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1229["#1229 K-theory of schemes, localisation and o…<br/>ai-approved"]
P1230["#1230 Artin v-stacks, solid and lisse coeffic…<br/>ai-approved"]
P1232["#1232 Relative Jacobians and integral models …<br/>ai-approved"]
P1248["#1248 Grothendieck groups, Cartan maps and Eu…<br/>ai-approved"]
P1281["#1281 K-theory of finite and local fields<br/>ai-approved"]
P1285["#1285 Specify K3 surfaces, periods, cones and…<br/>ai-approved"]
P1302["#1302 K₂ symbols and Brauer groups<br/>ai-approved"]
P1306["#1306 integral Iwasawa theory<br/>ai-approved"]
P1307["#1307 noncommutative and equivariant Iwasawa …<br/>ai-approved"]
P1309["#1309 Coleman power series<br/>ai-approved"]
P1310["#1310 (φ,Γ)-modules and Iwasawa cohomology<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1314["#1314 Habiro cyclotomic completions<br/>ai-approved · awaiting-author"]
P1320["#1320 polylogarithm functions<br/>merged"]
P1351["#1351 QWittVectors: roadmap<br/>ai-approved"]
P1360["#1360 ColemanIntegrationPartII: roadmap<br/>ai-approved"]
P1364["#1364 CohomologyComparisonsPartII: roadmap<br/>ai-approved"]
P1375["#1375 K3SurfacesAndSymplecticBoundedness: roa…<br/>ai-approved"]
P1391["#1391 QSeriesPartitionsAndMockModularForms: r…<br/>ai-approved"]
P1418["#1418 ArithmeticKTheory: roadmap<br/>ai-approved"]
P1424["#1424 Polylogarithms: roadmap<br/>ai-approved"]
P1425["#1425 HabiroRings: roadmap<br/>ai-approved"]
P1428["#1428 HabiroCohomologyFoundations: roadmap<br/>ai-approved"]
P1430["#1430 K3BlochGroups: roadmap<br/>ai-approved"]
P1432["#1432 K2SymbolsBrauerPartII: roadmap<br/>ai-approved"]
P1458["#1458 SolidAnalyticRings: roadmap<br/>ai-approved"]
P1461["#1461 BorelRegulators: roadmap<br/>ai-approved"]
P1469["#1469 HabiroNumberFields: roadmap<br/>ai-approved"]
P1470["#1470 MotivicEtaleKTheory: roadmap<br/>ai-approved"]
P1472["#1472 GenericDoublePointInterpolation: roadmap<br/>ai-approved"]
P1474["#1474 FunctionFieldArithmetic: roadmap<br/>ai-approved"]
P1493["#1493 RefinedTraceMethods: roadmap<br/>ai-approved"]
P1495["#1495 SieveMethodsAndPrimePatterns: roadmap<br/>ai-approved"]
P1496["#1496 PeriodsAndSpecialValues: roadmap<br/>ai-approved"]
P1498["#1498 PadicHodgeRegulators: roadmap<br/>ai-approved"]
P1504["#1504 CongruenceSpectralGap: roadmap<br/>ai-approved"]
P1519["#1519 StratifiedSpacesAndTameTopology: strati…<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck topoi, …<br/>ai-approved"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
P1694["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved"]
  P1425 --> P1172
  P1425 --> P1230
  P1425 --> P1314
  P1425 --> P1351
  P1425 --> P1391
  P1425 --> P1428
  P1425 --> P1458
  P1425 --> P1469
  P1428 --> P857
  P1428 --> P868
  P1428 --> P1042
  P1428 --> P1044
  P1428 --> P1057
  P1428 --> P1064
  P1428 --> P1065
  P1428 --> P1314
  P1428 --> P1351
  P1430 --> P936
  P1430 -.-> P948
  P1430 -.-> P1142
  P1430 --> P1212
  P1430 --> P1227
  P1430 --> P1229
  P1430 --> P1281
  P1430 --> P1302
  P1430 -.-> P1320
  P1430 --> P1418
  P1432 --> P858
  P1432 --> P869
  P1432 --> P873
  P1432 -.-> P1142
  P1432 --> P1212
  P1432 --> P1248
  P1432 --> P1281
  P1432 --> P1302
  P1432 --> P1418
  P1458 --> P1227
  P1458 --> P1230
  P1461 --> P792
  P1461 --> P858
  P1461 --> P871
  P1461 --> P999
  P1461 --> P1037
  P1461 --> P1043
  P1461 --> P1212
  P1461 --> P1227
  P1461 --> P1229
  P1461 --> P1306
  P1461 --> P1418
  P1461 --> P1470
  P1469 --> P1043
  P1469 --> P1212
  P1469 --> P1227
  P1469 --> P1281
  P1469 --> P1314
  P1469 -.-> P1320
  P1469 --> P1351
  P1469 --> P1391
  P1469 --> P1418
  P1469 --> P1430
  P1469 --> P1432
  P1469 --> P1498
  P1470 --> P848
  P1470 -.-> P1199
  P1470 --> P1212
  P1470 --> P1229
  P1470 --> P1281
  P1470 --> P1313
  P1472 --> P853
  P1474 --> P792
  P1474 --> P851
  P1474 --> P856
  P1474 --> P858
  P1474 --> P924
  P1474 --> P925
  P1474 --> P929
  P1474 --> P1063
  P1474 --> P1208
  P1474 --> P1232
  P1474 --> P1688
  P1493 --> P857
  P1493 --> P868
  P1493 --> P1044
  P1493 --> P1057
  P1493 --> P1064
  P1493 --> P1065
  P1493 --> P1070
  P1493 --> P1212
  P1493 --> P1227
  P1493 --> P1229
  P1493 --> P1248
  P1493 --> P1281
  P1493 --> P1302
  P1493 --> P1351
  P1493 --> P1425
  P1493 --> P1428
  P1493 --> P1458
  P1495 --> P792
  P1495 -.-> P1126
  P1495 --> P1167
  P1496 --> P848
  P1496 --> P852
  P1496 --> P856
  P1496 --> P857
  P1496 --> P858
  P1496 --> P869
  P1496 --> P879
  P1496 --> P913
  P1496 --> P924
  P1496 --> P928
  P1496 --> P968
  P1496 --> P970
  P1496 --> P1001
  P1496 --> P1002
  P1496 --> P1006
  P1496 --> P1021
  P1496 --> P1039
  P1496 --> P1040
  P1496 --> P1043
  P1496 --> P1075
  P1496 -.-> P1142
  P1496 --> P1208
  P1496 --> P1212
  P1496 --> P1285
  P1496 --> P1306
  P1496 --> P1307
  P1496 --> P1313
  P1496 -.-> P1320
  P1496 --> P1375
  P1496 --> P1418
  P1496 --> P1461
  P1496 --> P1470
  P1496 --> P1688
  P1496 --> P1689
  P1498 --> P849
  P1498 --> P852
  P1498 --> P854
  P1498 --> P858
  P1498 --> P869
  P1498 --> P879
  P1498 --> P940
  P1498 --> P1043
  P1498 --> P1062
  P1498 --> P1064
  P1498 --> P1229
  P1498 --> P1281
  P1498 --> P1302
  P1498 --> P1306
  P1498 --> P1307
  P1498 --> P1309
  P1498 --> P1310
  P1498 -.-> P1320
  P1498 --> P1360
  P1498 --> P1364
  P1498 --> P1418
  P1498 --> P1424
  P1498 --> P1430
  P1498 --> P1461
  P1504 --> P792
  P1504 --> P856
  P1504 --> P871
  P1504 --> P873
  P1504 --> P924
  P1504 --> P925
  P1504 --> P929
  P1504 --> P931
  P1504 -.-> P1027
  P1504 --> P1037
  P1504 --> P1040
  P1504 -.-> P1126
  P1504 --> P1688
  P1519 --> P933
  P1519 --> P1694
  P1520 --> P922
click P792 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/792"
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
click P936 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/936"
click P940 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/940"
click P948 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/948"
click P968 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/968"
click P970 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/970"
click P999 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/999"
click P1001 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1001"
click P1002 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1002"
click P1006 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1006"
click P1021 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1021"
click P1027 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1027"
click P1037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1037"
click P1039 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1039"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1042 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1042"
click P1043 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1043"
click P1044 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1044"
click P1057 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1057"
click P1062 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1062"
click P1063 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1063"
click P1064 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1064"
click P1065 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1065"
click P1070 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1070"
click P1075 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1075"
click P1126 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1126"
click P1142 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1142"
click P1167 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1167"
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
click P1285 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1285"
click P1302 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1302"
click P1306 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1306"
click P1307 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1307"
click P1309 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1309"
click P1310 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1310"
click P1313 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1313"
click P1314 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1314"
click P1320 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1320"
click P1351 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1351"
click P1360 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1360"
click P1364 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1364"
click P1375 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1375"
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
click P1495 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1495"
click P1496 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1496"
click P1498 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1498"
click P1504 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1504"
click P1519 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1519"
click P1520 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1520"
click P1688 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1688"
click P1689 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1689"
click P1694 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P792,P848,P849,P851,P852,P853,P854,P856,P857,P858,P868,P869,P871,P873,P879,P913,P922,P924,P925,P928,P929,P931,P933,P936,P940,P968,P970,P999,P1001,P1002 approved
  class P1006,P1021,P1037,P1039,P1040,P1042,P1043,P1044,P1057,P1062,P1063,P1064,P1065,P1070,P1075,P1167,P1172,P1208,P1212,P1227,P1229,P1230,P1232,P1248,P1281,P1285,P1302,P1306,P1307,P1309 approved
  class P1310,P1313,P1314,P1351,P1360,P1364,P1375,P1391,P1418,P1424,P1425,P1428,P1430,P1432,P1458,P1461,P1469,P1470,P1472,P1474,P1493,P1495,P1496,P1498,P1504,P1519,P1520,P1688,P1689,P1694 approved
  class P948,P1027,P1126,P1142,P1199,P1320 merged
```

### Part 9 of 9 — dependency arrows from PRs #1521–#2038

```mermaid
flowchart LR
P785["#785 reductive groups, part II<br/>merged"]
P789["#789 integral Hecke algebras and Galois dete…<br/>merged"]
P848["#848 Complex comparison, part II: coherent a…<br/>ai-approved"]
P849["#849 Abelian schemes and arithmetic moduli (…<br/>ai-approved"]
P850["#850 Inverse Galois theory and arithmetic fu…<br/>ai-approved"]
P851["#851 Geometry of numbers, quadratic forms an…<br/>ai-approved"]
P852["#852 Néron models and semistable abelian var…<br/>ai-approved"]
P853["#853 Algebraic moduli and representability f…<br/>ai-approved"]
P856["#856 Arithmetic Galois representations and c…<br/>ai-approved"]
P857["#857 Crystalline cohomology, de Rham–Witt co…<br/>ai-approved"]
P858["#858 Continuous cohomology of profinite grou…<br/>ai-approved"]
P868["#868 Derived de Rham cohomology and the cota…<br/>ai-approved"]
P873["#873 Lefschetz pencils, nearby cycles and va…<br/>ai-approved"]
P875["#875 Classical analytic étale cohomology: th…<br/>ai-approved"]
P879["#879 finite flat group schemes and integral …<br/>ai-approved"]
P924["#924 automorphic L-functions and local factors<br/>ai-approved"]
P925["#925 automorphic spectral theory and trace d…<br/>ai-approved"]
P929["#929 Deligne weights, purity and the Weil bo…<br/>ai-approved"]
P942["#942 Clarify signed-point orientations and f…<br/>merged"]
P1000["#1000 Arakelov geometry and heights of abelia…<br/>ai-approved"]
P1017["#1017 Heights, rational points and obstructions<br/>ai-approved"]
P1040["#1040 Étale cohomology foundations, part II: …<br/>ai-approved"]
P1046["#1046 Effective Diophantine methods and exact…<br/>ai-approved"]
P1056["#1056 Formal connections, opers and Drinfeld–…<br/>ai-approved"]
P1060["#1060 GrothendieckInfinityGroupoids: Grothend…<br/>ai-approved"]
P1142["#1142 Algebraic K-theory: shared suppliers an…<br/>merged"]
P1158["#1158 Spectral manifolds: reconstruction, rea…<br/>ai-approved"]
P1199["#1199 ResolutionOfSingularitiesCharacteristic…<br/>merged"]
P1212["#1212 GeneralAlgebraicKTheory: general algebr…<br/>ai-approved"]
P1222["#1222 OrthogonalTamagawaAndLatticeMass: compa…<br/>ai-approved"]
P1227["#1227 Homotopy foundations for algebraic K-th…<br/>ai-approved"]
P1229["#1229 K-theory of schemes, localisation and o…<br/>ai-approved"]
P1232["#1232 Relative Jacobians and integral models …<br/>ai-approved"]
P1266["#1266 hermitian K-theory of Poincaré categories<br/>ai-approved"]
P1281["#1281 K-theory of finite and local fields<br/>ai-approved"]
P1302["#1302 K₂ symbols and Brauer groups<br/>ai-approved"]
P1313["#1313 motives and algebraic cycles<br/>ai-approved · awaiting-author"]
P1418["#1418 ArithmeticKTheory: roadmap<br/>ai-approved"]
P1474["#1474 FunctionFieldArithmetic: roadmap<br/>ai-approved"]
P1493["#1493 RefinedTraceMethods: roadmap<br/>ai-approved"]
P1495["#1495 SieveMethodsAndPrimePatterns: roadmap<br/>ai-approved"]
P1496["#1496 PeriodsAndSpecialValues: roadmap<br/>ai-approved"]
P1520["#1520 GrothendieckTopoi: Grothendieck topoi, …<br/>ai-approved"]
P1521["#1521 HomotopyTheoryOfCategories: basic local…<br/>ai-approved"]
P1522["#1522 GroupSchemesOverABase: multiplicative t…<br/>ai-approved"]
P1523["#1523 Pseudoline arrangements and oriented ma…<br/>no status label"]
P1652["#1652 AlgebraicTopology: Layer form at the cu…<br/>merged"]
P1663["#1663 Specify intersections, representatives …<br/>merged"]
P1676["#1676 Specify elementary group points and the…<br/>merged"]
P1685["#1685 Equivariant intersection theory and Pic…<br/>merged"]
P1688["#1688 smooth representations of local groups …<br/>ai-approved"]
P1689["#1689 integral Hecke algebras and Galois dete…<br/>ai-approved"]
P1691["#1691 GeometryOfNumbersAndQuadraticArithmetic…<br/>ai-approved"]
P1694["#1694 AlgebraicTopologyPartII: roadmap<br/>ai-approved"]
P1706["#1706 separate newform orbits by trace vector…<br/>merged"]
P1707["#1707 roadmap for hyperelliptic curves<br/>ai-approved"]
P1747["#1747 PCurvature: p-curvature, Cartier descen…<br/>ai-approved"]
P1754["#1754 AlgebraicModuliForArithmeticGeometryPar…<br/>ai-approved"]
P1782["#1782 LocallyConvexDuality: roadmap<br/>ai-approved"]
P1783["#1783 GrothendieckUniverses: roadmap<br/>no status label"]
P1796["#1796 AdicCoefficientsAndComparisonsPartII: r…<br/>ai-approved"]
P1834["#1834 QuadraticFormInvariantsPartII: roadmap<br/>ai-approved"]
P1901["#1901 HigherToposTheory: roadmap for HTT and …<br/>no status label"]
P1926["#1926 LocallyPresentableCategories: locally p…<br/>no status label"]
P1927["#1927 TotallyDistributiveTopoi: topoi with th…<br/>ai-approved"]
P1929["#1929 FiniteEquivalenceRelations: quotients b…<br/>awaiting-reviewer"]
P1930["#1930 QuadraticFormsOverABase: quadratic form…<br/>ai-approved"]
P1997["#1997 ClassifyingTopoi: classifying topoi of …<br/>awaiting-reviewer"]
P2036["#2036 HomologicalStabilityOfGeneralLinearGrou…<br/>ai-approved"]
P2037["#2037 CyclicHomologyLieHomologyAndQuasiFreeAl…<br/>ai-approved"]
P2038["#2038 ThetaInvariantsOfEuclideanLattices<br/>ai-approved"]
  P1521 --> P1060
  P1521 --> P1227
  P1521 --> P1901
  P1522 --> P849
  P1522 --> P850
  P1522 --> P852
  P1522 --> P853
  P1522 --> P879
  P1522 -.-> P1676
  P1522 -.-> P1685
  P1663 -.-> P1652
  P1688 -.-> P785
  P1688 -.-> P789
  P1689 --> P1688
  P1691 --> P851
  P1691 --> P1212
  P1691 --> P1266
  P1691 --> P1281
  P1691 --> P1418
  P1694 --> P848
  P1694 --> P850
  P1694 -.-> P942
  P1694 --> P1040
  P1694 --> P1227
  P1694 --> P1313
  P1707 --> P852
  P1707 --> P856
  P1707 --> P924
  P1707 --> P1017
  P1707 --> P1046
  P1707 --> P1232
  P1707 --> P1474
  P1707 --> P1496
  P1747 --> P857
  P1747 --> P868
  P1747 --> P1056
  P1754 --> P848
  P1754 --> P853
  P1754 -.-> P1199
  P1782 --> P925
  P1782 --> P1158
  P1796 --> P857
  P1796 --> P873
  P1796 --> P875
  P1796 -.-> P1199
  P1796 --> P1754
  P1834 --> P851
  P1834 --> P858
  P1834 --> P875
  P1834 --> P929
  P1834 --> P1266
  P1834 --> P1281
  P1834 --> P1302
  P1834 --> P1313
  P1834 --> P1796
  P1927 --> P1520
  P1930 --> P851
  P1930 --> P873
  P1930 --> P1222
  P1930 --> P1691
  P1930 --> P1707
  P1930 --> P1834
  P1997 --> P1520
  P1997 --> P1926
  P2036 -.-> P1142
  P2036 --> P1212
  P2036 --> P1227
  P2036 --> P1229
  P2037 -.-> P1142
  P2037 --> P1212
  P2037 --> P1281
  P2037 --> P1493
  P2038 --> P851
  P2038 --> P1000
  P2038 --> P1495
click P785 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/785"
click P789 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/789"
click P848 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/848"
click P849 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/849"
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
click P879 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/879"
click P924 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/924"
click P925 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/925"
click P929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/929"
click P942 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/942"
click P1000 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1000"
click P1017 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1017"
click P1040 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1040"
click P1046 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1046"
click P1056 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1056"
click P1060 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1060"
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
click P1691 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1691"
click P1694 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1694"
click P1706 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1706"
click P1707 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1707"
click P1747 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1747"
click P1754 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1754"
click P1782 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1782"
click P1783 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1783"
click P1796 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1796"
click P1834 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1834"
click P1901 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1901"
click P1926 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1926"
click P1927 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1927"
click P1929 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1929"
click P1930 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1930"
click P1997 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/1997"
click P2036 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2036"
click P2037 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2037"
click P2038 "https://github.com/TauCetiProject/TauCetiRoadmap/pull/2038"
classDef approved fill:#dafbe1,stroke:#1a7f37,color:#1f2328
classDef reviewer fill:#fff8c5,stroke:#9a6700,color:#1f2328
classDef merged fill:#ddf4ff,stroke:#0969da,color:#1f2328
classDef closed fill:#f6f8fa,stroke:#6e7781,color:#57606a
classDef author fill:#fbefff,stroke:#8250df,color:#1f2328
classDef untagged fill:#f6f8fa,stroke:#6e7781,color:#1f2328
  class P848,P849,P850,P851,P852,P853,P856,P857,P858,P868,P873,P875,P879,P924,P925,P929,P1000,P1017,P1040,P1046,P1056,P1060,P1158,P1212,P1222,P1227,P1229,P1232,P1266,P1281 approved
  class P1302,P1313,P1418,P1474,P1493,P1495,P1496,P1520,P1521,P1522,P1688,P1689,P1691,P1694,P1707,P1747,P1754,P1782,P1796,P1834,P1927,P1930,P2036,P2037,P2038 approved
  class P785,P789,P942,P1142,P1199,P1652,P1663,P1676,P1685,P1706 merged
  class P1929,P1997 reviewer
  class P1523,P1783,P1901,P1926 untagged
```
The recursive closure contains 227 PRs and 1762 declared dependency edges. Closed PRs are shown in gray when not merged; merged PRs are blue.
