# Analysis and PDE: roadmap ideas from the French school

Ideas for new roadmaps in the « Analysis and PDE » area of the document *100 definitions for Tau Ceti* (`definitions_100_v2`, October 2026, entries 32–48). As of 17 November 2026. Nothing here is a roadmap yet: each idea still needs the usual checks (what Mathlib and Tau Ceti already have, open PRs, sources read in a legal copy) before it becomes one.

## Where the 17 definitions stand now

The summary table counted 15 of these definitions as « not planned anywhere ». The batch of roadmaps opened by Chris Birkbeck on 16 November covers most of them:

| # | Definition | Planned by |
|---|---|---|
| 32 | `C^k(M)` and `C^{k,α}(M)` on a compact manifold | partly, as a tool: ComplexHessianEquations ([#2440](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2440)), CompressibleEulerEquations ([#2442](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2442)), [RicciFlow](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (main) |
| 33 | Domain of dependence for compressible Euler | CompressibleEulerEquations ([#2442](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2442)) |
| 34 | Neumann eigenvalues of the Laplacian on a bounded domain | the PDE roadmap, Lane G, mixed and Neumann boundary conditions and their spectra ([#1614](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1614)) |
| 35 | Absolutely continuous spectrum | SchrodingerOperatorsAndSpectralTypes ([#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424)) |
| 36 | Amenable trace on a C\*-algebra | [AmenableTracesOnCStarAlgebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmenableTracesOnCStarAlgebras) (main, 15 Nov.), with the necessity half of Schafhauser's AF-embedding theorem (§8.5); the theorem itself is owned by [CStarAlgebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) C9; see also TracesOnCStarAlgebras ([#2464](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2464)) |
| 37 | Caloric gauge | [YangMillsConnectionsAndCaloricGauge](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (main) |
| 38 | Complex Hessian equations on a Hermitian manifold | ComplexHessianEquations ([#2440](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2440)) |
| 39 | Hard sphere dynamics on the torus | HardSphereDynamicsAndKineticLimits ([#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448)) |
| 40 | Laplace–Beltrami operator on a complete manifold | SchrodingerOperatorsAndSpectralTypes ([#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424)) |
| 41–42 | Quasiregular maps, quasiregularly elliptic manifolds | QuasiregularMaps ([#2134](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2134)) |
| 43–44 | SU(1,1) non-linear Fourier transform, Dirac scattering | DiracScatteringAndNonlinearFourierTransform ([#2444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2444)) |
| 45 | Schrödinger operator `−Δ + V` | SchrodingerOperatorsAndSpectralTypes ([#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424)) |
| 46 | Schur multipliers on Schatten classes | SchattenClassesAndSchurMultipliers ([#2421](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2421)) |
| 47 | Sobolev maps between manifolds | [SobolevMapsBetweenManifolds](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (main) |
| 48 | Instanton number | [YangMillsConnectionsAndCaloricGauge](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (main) |

So **every one of the 17 definitions is now planned**, on main or in an open PR (a first version of this page, which checked only the batch of 16 November, listed 34 and 36 as gaps). The ideas below are therefore not gap-fillers: they build on these roadmaps as consumers, with theories where French mathematicians did much of the work.

## Ideas

Each idea gives the theory, the definitions it plans or consumes, its headline targets, and the sources it would follow. References are from memory and must be checked against the texts before a README cites them. The talks come from the YouTube channels of the [IHÉS](https://www.youtube.com/@IhesFr), the [IAS](https://www.youtube.com/@videosfromIAS) and the [Institut Henri Poincaré](https://www.youtube.com/@InstitutHenriPoincar%C3%A9), matched by title on 17 November 2026. General-audience videos come from [Numberphile](https://www.youtube.com/@numberphile) and Mickaël Launay's [Micmaths](https://www.youtube.com/@Micmaths); the other ideas have none on these two channels.

### 1. BoltzmannGradLimitAndLanford: from Newton to Boltzmann

- **Theory.** Lanford's theorem: in the Boltzmann–Grad limit, the hard-sphere gas is described for a short time by the Boltzmann equation. The modern proof and its extensions are by Gallagher, Saint-Raymond and Texier, then Bodineau, Gallagher, Saint-Raymond and Simonella (fluctuations, long-time correlations).
- **Definitions.** Consumes 39. HardSphereDynamicsAndKineticLimits ([#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448)) leaves exactly this to « a roadmap on the BBGKY hierarchy » in its Downstream consumers, so this one has a place waiting.
- **Targets.** The BBGKY and Boltzmann hierarchies, their Cauchy problems in weighted `L^∞` spaces, the pruning of recollisions, convergence term by term, propagation of chaos.
- **Sources.** I. Gallagher, L. Saint-Raymond, B. Texier, *From Newton to Boltzmann: hard spheres and short-range potentials*, Zurich Lectures in Advanced Mathematics, EMS (2013); Bodineau–Gallagher–Saint-Raymond–Simonella (2023), already cited by [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448).
- **Talks.**
  - IHÉS: Laure Saint-Raymond, *Hard Sphere Dynamics in the Low Density Limit*, course in four parts: [1/4](https://www.youtube.com/watch?v=kln66ot3UJU), [2/4](https://www.youtube.com/watch?v=cQBxO0CXTBI), [3/4](https://www.youtube.com/watch?v=G8XVbsvIDuk), [4/4](https://www.youtube.com/watch?v=6uocwNRM1cY).
  - IAS: Laure Saint-Raymond, [*Disorder increases almost surely*](https://www.youtube.com/watch?v=k8gFBIttnXg), [*Space-time correlations at equilibrium*](https://www.youtube.com/watch?v=W7PLunkP4Dw), [*Fluctuations look like white noise*](https://www.youtube.com/watch?v=pIc-sXtGYjY).
  - IHÉS: [*Boltzmann and the Bridge Between Two Worlds*](https://www.youtube.com/watch?v=uJGyTcehW18).

### 2. OptimalTransportAndSyntheticRicci: Brenier, Villani

- **Theory.** Optimal transport and its geometry: Kantorovich duality, Brenier's theorem, McCann's displacement convexity, Wasserstein spaces, and the synthetic Ricci bounds `CD(K, N)` of Lott–Villani and Sturm, stable under measured Gromov–Hausdorff convergence.
- **Definitions.** Consumes 40 (Laplace–Beltrami) and 32; meets RicciFlow and SobolevMapsBetweenManifolds.
- **Targets.** Brenier's polar factorisation; Bishop–Gromov and Brunn–Minkowski under `CD(K, N)`; equivalence of `CD(K, ∞)` with `Ric ≥ K` on a smooth manifold.
- **Sources.** Y. Brenier, *Polar factorization and monotone rearrangement of vector-valued functions*, CPAM 44 (1991); C. Villani, *Optimal transport, old and new*, Grundlehren 338 (2009); J. Lott, C. Villani, *Ricci curvature for metric-measure spaces via optimal transport*, Ann. of Math. 169 (2009).
- **Talks.**
  - IHÉS: Cédric Villani, *La théorie synthétique de la courbure de Ricci*, course in seven parts: [1/7](https://www.youtube.com/watch?v=xzVk56EKBUI), [2/7](https://www.youtube.com/watch?v=QyiMdodXye0), [3/7](https://www.youtube.com/watch?v=Vq1U2vi_HWI), [4/7](https://www.youtube.com/watch?v=c_jqy-3Bnsk), [5/7](https://www.youtube.com/watch?v=xDBYkSZoCDI), [6/7](https://www.youtube.com/watch?v=FV4D3FJJLJY), [7/7](https://www.youtube.com/watch?v=FQFiwTA-aLE).
  - IAS: Cédric Villani, [*Curvature and Regularity of Optimal Transport*, Part I](https://www.youtube.com/watch?v=4Lyax1kVzCo) and [*Synthetic formulations*](https://www.youtube.com/watch?v=AIrLXbwyYXQ); Yann Brenier, [*From the Monge transportation problem to Einstein's gravitation through Euler's hydrodynamics*](https://www.youtube.com/watch?v=UO_sw4G-Fzk); Elia Bruè, [*Optimal transport and spaces with Ricci curvature bounded below*](https://www.youtube.com/watch?v=0mdYqGRG2wE).
  - IHP: Gabriel Peyré, [*Transport optimal et applications*](https://www.youtube.com/watch?v=s7CCvCwozMM) (computational side).
  - General audience: Numberphile, [*Ricci Flow*](https://www.youtube.com/watch?v=hwOCqA9Xw6A) (the smooth flow that the synthetic theory parallels).

### 3. BakryEmeryCalculusAndFunctionalInequalities

- **Theory.** The `Γ`-calculus of Markov diffusion operators: the curvature-dimension condition `Γ₂ ≥ K Γ` and its consequences, which are Poincaré and logarithmic Sobolev inequalities, hypercontractivity and the Lichnerowicz eigenvalue bound.
- **Definitions.** Consumes 40 and 45 ([#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424)); it would be the analytic counterpart of idea 2.
- **Sources.** D. Bakry, M. Émery, *Diffusions hypercontractives*, Séminaire de probabilités XIX, LNM 1123 (1985); D. Bakry, I. Gentil, M. Ledoux, *Analysis and Geometry of Markov Diffusion Operators*, Grundlehren 348 (2014).
- **Talks.**
  - IAS: Jean Dolbeault, [*Generalized Entropy Methods and Stability in Sobolev and Related Inequalities*](https://www.youtube.com/watch?v=AMlJ29QZSWE); Alessio Figalli, *Quantitative Stability in Geometric and Functional Inequalities*, [I](https://www.youtube.com/watch?v=arkZeYnKP_0), [II](https://www.youtube.com/watch?v=5Z56iZGyc5E), [III](https://www.youtube.com/watch?v=5R9kyQqSMEY); Eric Carlen, [*Functional inequalities and gradient flow for quantum evolution*](https://www.youtube.com/watch?v=iZRFyMAJzCg).
  - IHÉS: Masha Gordina, [*Dimension-independent functional inequalities on sub-Riemannian manifolds*](https://www.youtube.com/watch?v=BbBN8rhHScU).
  - No talk by Bakry or Ledoux was found on the three channels.

### 4. Hypocoercivity: Villani

- **Theory.** Exponential convergence to equilibrium for degenerate kinetic equations (kinetic Fokker–Planck, linear Boltzmann), where the dissipation alone does not control the distance to equilibrium.
- **Definitions.** Builds on idea 3; consumes 45.
- **Targets.** Villani's abstract hypocoercivity theorem in `H¹`; the `L²` method of Dolbeault–Mouhot–Schmeiser.
- **Sources.** C. Villani, *Hypocoercivity*, Mem. Amer. Math. Soc. 202 (2009); J. Dolbeault, C. Mouhot, C. Schmeiser, *Hypocoercivity for linear kinetic equations conserving mass*, Trans. Amer. Math. Soc. 367 (2015).
- **Talks.**
  - IHÉS: Clément Mouhot, *Regularity Theory of Kinetic Equations with Rough Coefficients*, four parts: [1/4](https://www.youtube.com/watch?v=orFu3cpZD-E), [2/4](https://www.youtube.com/watch?v=Yt8_H2H3Cq8), [3/4](https://www.youtube.com/watch?v=Kg9-PHcBixo), [4/4](https://www.youtube.com/watch?v=qV6gAh6bF9Y); Jean-Michel Bismut, [*Fokker-Planck Operators and the Center of the Enveloping Algebra*](https://www.youtube.com/watch?v=yG4CefbaOEE); François Golse, [*The Regularity Problem for the Landau Equation*](https://www.youtube.com/watch?v=cPQqUSCQpoU).

### 5. LandauDamping: Mouhot, Villani

- **Theory.** Nonlinear Landau damping for the Vlasov–Poisson equation on the torus, the result cited for Villani's Fields Medal.
- **Targets.** The linear theory and the Penrose stability criterion first, then the nonlinear theorem in analytic or Gevrey regularity.
- **Sources.** C. Mouhot, C. Villani, *On Landau damping*, Acta Math. 207 (2011); the shorter proof of Bedrossian, Masmoudi and Mouhot, Ann. PDE (2016).
- **Talks.**
  - IHP: Cédric Villani, *From KAM Theory to Landau Damping* (30 September 2013), [part 1](https://www.youtube.com/watch?v=pHJV-E1EOA8), [part 2](https://www.youtube.com/watch?v=R5wgHwP5K1E); Clément Mouhot, *Mathematical results about kinetic theory of self-gravitating systems*, [part 1](https://www.youtube.com/watch?v=fgLoaC_Nlbc), [part 2](https://www.youtube.com/watch?v=i4tzxFmEMxM), [part 3](https://www.youtube.com/watch?v=__GGDrbt8Uo), [part 4](https://www.youtube.com/watch?v=IGB5xh1XZ-M).
  - IAS: Clément Mouhot, [*Landau damping: Gevrey regularity and paraproducts*](https://www.youtube.com/watch?v=eja7NTV7Igs).
  - IHÉS: Erwan Faou, [*Some Landau damping results for the HMF model and its discrete time approximation*](https://www.youtube.com/watch?v=XvF-82amM8U).
  - General audience: Numberphile, [*The Fields Medal (with Cédric Villani)*](https://www.youtube.com/watch?v=Vp3sgYKULp0) and [*Spider-Man (Cédric Villani)*](https://www.youtube.com/watch?v=Gq4REVI30Qc).
- **Scale.** This is the largest idea on the list. A first roadmap would stop at the linear theory and Penrose's criterion.

### 6. ShapeOptimizationAndLaplacianEigenvalues: plans definition 34

- **Theory.** Extremal problems for eigenvalues of the Laplacian on bounded domains.
- **Definitions.** Consumes 34, planned by the PDE roadmap's Lane G ([#1614](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1614)), and the self-adjoint operator machinery of [#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424).
- **Targets.** The Neumann and Dirichlet Laplacians through their quadratic forms, discreteness of the spectrum on Lipschitz domains, Faber–Krahn (the ball minimises `λ₁` among domains of given volume) and Szegő–Weinberger (the ball maximises `μ₁`).
- **Sources.** A. Henrot, *Extremum Problems for Eigenvalues of Elliptic Operators*, Birkhäuser (2006).
- **Talks.**
  - IAS: Emanuel Milman, [*Isoperimetry, Spectral Geometry and Stability of Soap-Bubbles*](https://www.youtube.com/watch?v=xSAIvcKU4ZQ); Alessio Figalli, [*Serrin's Overdetermined Problem in Rough Domains*](https://www.youtube.com/watch?v=I5Sh1ykalM0).
  - IHÉS: Richard Schoen, [*Minimal Surfaces Defined by Extremal Eigenvalue Problems*](https://www.youtube.com/watch?v=u1OnbrJ_IEM).
  - No talk by Henrot was found on the three channels.
  - General audience: Micmaths (Mickaël Launay), [*Dido and the isoperimetric problem*](https://www.youtube.com/watch?v=onRwvJfatcs), the classical problem behind Faber–Krahn.

### 7. GinzburgLandauVortices: Bethuel, Brezis, Hélein, Sandier, Serfaty

- **Theory.** Minimisers of the Ginzburg–Landau energy as `ε → 0`: vortices, the renormalised energy, and their limits for many vortices.
- **Definitions.** Consumes 47 (SobolevMapsBetweenManifolds), on maps to the circle `S¹`.
- **Sources.** F. Bethuel, H. Brezis, F. Hélein, *Ginzburg–Landau Vortices*, Birkhäuser (1994); E. Sandier, S. Serfaty, *Vortices in the Magnetic Ginzburg–Landau Model*, Birkhäuser (2007).
- **Talks.**
  - IHÉS: Sylvia Serfaty, [*From superconductors to Coulomb gases: crystallization questions*](https://www.youtube.com/watch?v=yqYVHFVy25s) (the same talk at the IAS: [video](https://www.youtube.com/watch?v=8GaZ6S3-0Jg)); Rupert Frank, *A microscopic derivation of Ginzburg–Landau theory*, [1/3](https://www.youtube.com/watch?v=EuRkgfFivPY), [2/3](https://www.youtube.com/watch?v=DmqxV9EhiMU), [3/3](https://www.youtube.com/watch?v=RiHgX8ZAc-c).
  - IAS: Daniel Stern, [*Min-max solutions of the Ginzburg–Landau equations on closed manifolds*](https://www.youtube.com/watch?v=7LXvUGt83hs).
  - IHP (general audience): Sylvia Serfaty, [Math Park, 1 February 2014](https://www.youtube.com/watch?v=jFeszQTWCUE).

### 8. SemiclassicalAnalysisAndTunnelling: Helffer, Sjöstrand

- **Theory.** Schrödinger operators `−h²Δ + V` as `h → 0`: Weyl's law, Agmon estimates, and tunnelling between wells, with an exponentially small splitting of the first two eigenvalues.
- **Definitions.** Consumes 45 ([#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424)) and [PseudodifferentialOperators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (main).
- **Sources.** B. Helffer, J. Sjöstrand, *Multiple wells in the semi-classical limit I*, Comm. PDE 9 (1984); M. Dimassi, J. Sjöstrand, *Spectral Asymptotics in the Semi-Classical Limit*, LMS Lecture Note Series 268 (1999).
- **Talks.**
  - IAS: Semyon Dyatlov, [*Semiclassical analysis, chaotic dynamics, and fractal uncertainty principle*](https://www.youtube.com/watch?v=hkILLljv2z4); Jacob Shapiro, [*Quantum Tunneling and Its Absence in Deep Wells and Strong Magnetic Fields*](https://www.youtube.com/watch?v=d-EVSNoMcvY); Melissa Tacy, [*Semiclassical Eigenfunction Estimates*](https://www.youtube.com/watch?v=GD15NEzKv_Q).
  - No talk by Helffer or Sjöstrand was found on the three channels.

### 9. AmenableTracesAndInjectiveFactors: Connes, plans definition 36

- **Theory.** Amenable traces on C\*-algebras and their link with hyperfinite and injective von Neumann algebras.
- **Definitions.** 36 is planned by [AmenableTracesOnCStarAlgebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmenableTracesOnCStarAlgebras), which also owns the Connes–Kirchberg characterisations; what is left here is Connes's theorem on injective factors, beyond that roadmap. Consumes [VonNeumannAlgebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (main) and SchattenClassesAndSchurMultipliers ([#2421](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2421)).
- **Targets.** Equivalent definitions of an amenable trace (via an invariant state on `B(H)`, and via Følner-type approximations); amenable traces on nuclear C\*-algebras. Connes's characterisation of injective II₁ factors is a long-term target.
- **Sources.** A. Connes, *Classification of injective factors*, Ann. of Math. 104 (1976); N. Brown, N. Ozawa, *C\*-Algebras and Finite-Dimensional Approximations*, AMS Graduate Studies in Math. 88 (2008).
- **Talks.**
  - IHÉS: Stefaan Vaes, [*Classification of regular subalgebras of the hyperfinite II₁ factor*](https://www.youtube.com/watch?v=XeYIp6AoKGk); Amine Marrakchi, [*Le problème du bicentralisateur de Connes*](https://www.youtube.com/watch?v=Ed4gFslbCws).
  - IAS: Thomas Vidick, [*Connes Embedding Problem, Kirchberg's Conjecture and Tsirelson's Problem*](https://www.youtube.com/watch?v=NsknMxuynKc); Michael Chapman, [*Why was Connes' embedding conjecture refuted…*](https://www.youtube.com/watch?v=aLhuekj4GXY).

### 10. CubicSzegoEquation: Gérard, Grellier

- **Theory.** The cubic Szegő equation on the Hardy space of the circle, a completely integrable model of non-dispersive Hamiltonian PDE: its Lax pair, explicit formula and turbulent solutions.
- **Definitions.** Consumes 43 and 44 ([#2444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2444)), the Hardy-space and scattering side.
- **Sources.** P. Gérard, S. Grellier, *The cubic Szegő equation*, Ann. Sci. ÉNS 43 (2010).
- **Talks.**
  - IHÉS: Patrick Gérard, [*The Soliton Resolution Conjecture for the Benjamin–Ono Equation*](https://www.youtube.com/watch?v=oAvOP4vjnAc) and [*Interaction of small mass solitons for the half wave equation*](https://www.youtube.com/watch?v=oRIE7DcO_bs).

## Suggested order

1. **Idea 1.** It has a downstream slot already named in [#2448](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2448).
2. **Ideas 2 and 3.** They share the Laplace–Beltrami carrier of [#2424](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2424) and lead to idea 4.
3. **Ideas 7, 8 and 9.** Each consumes one of the new roadmaps directly.
4. **Ideas 5 and 10.** These are the most ambitious; a first roadmap would cover only their linear or explicit parts.

Before opening any of them, check:
- Mathlib and Tau Ceti, with Loogle and the depgraph, for Wasserstein distance, logarithmic Sobolev inequalities and Hardy spaces;
- the open PRs, against the [dependency graph](Open-PR-Dependency-Graph);
- that each source is read in a legal copy and cited with locators.
