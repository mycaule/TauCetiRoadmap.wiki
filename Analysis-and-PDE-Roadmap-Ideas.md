# Analysis and PDE: roadmap ideas from the French school

Ideas for new roadmaps in the « Analysis and PDE » area of the document *100 definitions for Tau Ceti* (`definitions_100_v2`, October 2026, entries 32–48). As of 17 November 2026. Nothing here is a roadmap yet: each idea still needs the usual checks (what Mathlib and Tau Ceti already have, open PRs, sources read in a legal copy) before it becomes one.

## Where the 17 definitions stand now

The summary table counted 15 of these definitions as « not planned anywhere ». The batch of roadmaps opened by Chris Birkbeck on 16 November covers most of them:

| # | Definition | Planned by |
|---|---|---|
| 32 | `C^k(M)` and `C^{k,α}(M)` on a compact manifold | partly, as a tool: ComplexHessianEquations (#2440), CompressibleEulerEquations (#2442), RicciFlow (main) |
| 33 | Domain of dependence for compressible Euler | CompressibleEulerEquations (#2442) |
| 34 | Neumann eigenvalues of the Laplacian on a bounded domain | **not planned** (#2424 has the Neumann Laplacian on an interval only) |
| 35 | Absolutely continuous spectrum | SchrodingerOperatorsAndSpectralTypes (#2424) |
| 36 | Amenable trace on a C\*-algebra | **not planned** |
| 37 | Caloric gauge | YangMillsConnectionsAndCaloricGauge (main) |
| 38 | Complex Hessian equations on a Hermitian manifold | ComplexHessianEquations (#2440) |
| 39 | Hard sphere dynamics on the torus | HardSphereDynamicsAndKineticLimits (#2448) |
| 40 | Laplace–Beltrami operator on a complete manifold | SchrodingerOperatorsAndSpectralTypes (#2424) |
| 41–42 | Quasiregular maps, quasiregularly elliptic manifolds | QuasiregularMaps (#2134) |
| 43–44 | SU(1,1) non-linear Fourier transform, Dirac scattering | DiracScatteringAndNonlinearFourierTransform (#2444) |
| 45 | Schrödinger operator `−Δ + V` | SchrodingerOperatorsAndSpectralTypes (#2424) |
| 46 | Schur multipliers on Schatten classes | SchattenClassesAndSchurMultipliers (#2421) |
| 47 | Sobolev maps between manifolds | SobolevMapsBetweenManifolds (main) |
| 48 | Instanton number | YangMillsConnectionsAndCaloricGauge (main) |

So the open gaps among the definitions are **34** and **36**. The ideas below fill them, and above all build on the new roadmaps as their consumers, with theories where French mathematicians did much of the work.

## Ideas

Each idea gives the theory, the definitions it plans or consumes, its headline targets, and the sources it would follow. References are from memory and must be checked against the texts before a README cites them.

### 1. BoltzmannGradLimitAndLanford: from Newton to Boltzmann

- **Theory.** Lanford's theorem: in the Boltzmann–Grad limit, the hard-sphere gas is described for a short time by the Boltzmann equation. The modern proof and its extensions are by Gallagher, Saint-Raymond and Texier, then Bodineau, Gallagher, Saint-Raymond and Simonella (fluctuations, long-time correlations).
- **Definitions.** Consumes 39. HardSphereDynamicsAndKineticLimits (#2448) leaves exactly this to « a roadmap on the BBGKY hierarchy » in its Downstream consumers, so this one has a place waiting.
- **Targets.** The BBGKY and Boltzmann hierarchies, their Cauchy problems in weighted `L^∞` spaces, the pruning of recollisions, convergence term by term, propagation of chaos.
- **Sources.** I. Gallagher, L. Saint-Raymond, B. Texier, *From Newton to Boltzmann: hard spheres and short-range potentials*, Zurich Lectures in Advanced Mathematics, EMS (2013); Bodineau–Gallagher–Saint-Raymond–Simonella (2023), already cited by #2448.

### 2. OptimalTransportAndSyntheticRicci: Brenier, Villani

- **Theory.** Optimal transport and its geometry: Kantorovich duality, Brenier's theorem, McCann's displacement convexity, Wasserstein spaces, and the synthetic Ricci bounds `CD(K, N)` of Lott–Villani and Sturm, stable under measured Gromov–Hausdorff convergence.
- **Definitions.** Consumes 40 (Laplace–Beltrami) and 32; meets RicciFlow and SobolevMapsBetweenManifolds.
- **Targets.** Brenier's polar factorisation; Bishop–Gromov and Brunn–Minkowski under `CD(K, N)`; equivalence of `CD(K, ∞)` with `Ric ≥ K` on a smooth manifold.
- **Sources.** Y. Brenier, *Polar factorization and monotone rearrangement of vector-valued functions*, CPAM 44 (1991); C. Villani, *Optimal transport, old and new*, Grundlehren 338 (2009); J. Lott, C. Villani, *Ricci curvature for metric-measure spaces via optimal transport*, Ann. of Math. 169 (2009).

### 3. BakryEmeryCalculusAndFunctionalInequalities

- **Theory.** The `Γ`-calculus of Markov diffusion operators: the curvature-dimension condition `Γ₂ ≥ K Γ` and its consequences, which are Poincaré and logarithmic Sobolev inequalities, hypercontractivity and the Lichnerowicz eigenvalue bound.
- **Definitions.** Consumes 40 and 45 (#2424); it would be the analytic counterpart of idea 2.
- **Sources.** D. Bakry, M. Émery, *Diffusions hypercontractives*, Séminaire de probabilités XIX, LNM 1123 (1985); D. Bakry, I. Gentil, M. Ledoux, *Analysis and Geometry of Markov Diffusion Operators*, Grundlehren 348 (2014).

### 4. Hypocoercivity: Villani

- **Theory.** Exponential convergence to equilibrium for degenerate kinetic equations (kinetic Fokker–Planck, linear Boltzmann), where the dissipation alone does not control the distance to equilibrium.
- **Definitions.** Builds on idea 3; consumes 45.
- **Targets.** Villani's abstract hypocoercivity theorem in `H¹`; the `L²` method of Dolbeault–Mouhot–Schmeiser.
- **Sources.** C. Villani, *Hypocoercivity*, Mem. Amer. Math. Soc. 202 (2009); J. Dolbeault, C. Mouhot, C. Schmeiser, *Hypocoercivity for linear kinetic equations conserving mass*, Trans. Amer. Math. Soc. 367 (2015).

### 5. LandauDamping: Mouhot, Villani

- **Theory.** Nonlinear Landau damping for the Vlasov–Poisson equation on the torus, the result cited for Villani's Fields Medal.
- **Targets.** The linear theory and the Penrose stability criterion first, then the nonlinear theorem in analytic or Gevrey regularity.
- **Sources.** C. Mouhot, C. Villani, *On Landau damping*, Acta Math. 207 (2011); the shorter proof of Bedrossian, Masmoudi and Mouhot, Ann. PDE (2016).
- **Scale.** This is the largest idea on the list. A first roadmap would stop at the linear theory and Penrose's criterion.

### 6. ShapeOptimizationAndLaplacianEigenvalues: plans definition 34

- **Theory.** Extremal problems for eigenvalues of the Laplacian on bounded domains.
- **Definitions.** **Plans 34**, which nothing plans yet; consumes the self-adjoint operator machinery of #2424.
- **Targets.** The Neumann and Dirichlet Laplacians through their quadratic forms, discreteness of the spectrum on Lipschitz domains, Faber–Krahn (the ball minimises `λ₁` among domains of given volume) and Szegő–Weinberger (the ball maximises `μ₁`).
- **Sources.** A. Henrot, *Extremum Problems for Eigenvalues of Elliptic Operators*, Birkhäuser (2006).

### 7. GinzburgLandauVortices: Bethuel, Brezis, Hélein, Sandier, Serfaty

- **Theory.** Minimisers of the Ginzburg–Landau energy as `ε → 0`: vortices, the renormalised energy, and their limits for many vortices.
- **Definitions.** Consumes 47 (SobolevMapsBetweenManifolds), on maps to the circle `S¹`.
- **Sources.** F. Bethuel, H. Brezis, F. Hélein, *Ginzburg–Landau Vortices*, Birkhäuser (1994); E. Sandier, S. Serfaty, *Vortices in the Magnetic Ginzburg–Landau Model*, Birkhäuser (2007).

### 8. SemiclassicalAnalysisAndTunnelling: Helffer, Sjöstrand

- **Theory.** Schrödinger operators `−h²Δ + V` as `h → 0`: Weyl's law, Agmon estimates, and tunnelling between wells, with an exponentially small splitting of the first two eigenvalues.
- **Definitions.** Consumes 45 (#2424) and PseudodifferentialOperators (main).
- **Sources.** B. Helffer, J. Sjöstrand, *Multiple wells in the semi-classical limit I*, Comm. PDE 9 (1984); M. Dimassi, J. Sjöstrand, *Spectral Asymptotics in the Semi-Classical Limit*, LMS Lecture Note Series 268 (1999).

### 9. AmenableTracesAndInjectiveFactors: Connes, plans definition 36

- **Theory.** Amenable traces on C\*-algebras and their link with hyperfinite and injective von Neumann algebras.
- **Definitions.** **Plans 36**, which nothing plans yet; consumes VonNeumannAlgebras (main) and SchattenClassesAndSchurMultipliers (#2421).
- **Targets.** Equivalent definitions of an amenable trace (via an invariant state on `B(H)`, and via Følner-type approximations); amenable traces on nuclear C\*-algebras. Connes's characterisation of injective II₁ factors is a long-term target.
- **Sources.** A. Connes, *Classification of injective factors*, Ann. of Math. 104 (1976); N. Brown, N. Ozawa, *C\*-Algebras and Finite-Dimensional Approximations*, AMS Graduate Studies in Math. 88 (2008).

### 10. CubicSzegoEquation: Gérard, Grellier

- **Theory.** The cubic Szegő equation on the Hardy space of the circle, a completely integrable model of non-dispersive Hamiltonian PDE: its Lax pair, explicit formula and turbulent solutions.
- **Definitions.** Consumes 43 and 44 (#2444), the Hardy-space and scattering side.
- **Sources.** P. Gérard, S. Grellier, *The cubic Szegő equation*, Ann. Sci. ÉNS 43 (2010).

## Suggested order

1. **Ideas 1 and 6.** The first has a downstream slot already named in #2448. The second plans a definition left open and needs mostly existing operator theory.
2. **Ideas 2 and 3.** They share the Laplace–Beltrami carrier of #2424 and lead to idea 4.
3. **Ideas 7, 8 and 9.** Each consumes one of the new roadmaps directly.
4. **Ideas 5 and 10.** These are the most ambitious; a first roadmap would cover only their linear or explicit parts.

Before opening any of them, check:
- Mathlib and Tau Ceti, with Loogle and the depgraph, for Wasserstein distance, logarithmic Sobolev inequalities and Hardy spaces;
- the open PRs, against the [dependency graph](Open-PR-Dependency-Graph);
- that each source is read in a legal copy and cited with locators.
