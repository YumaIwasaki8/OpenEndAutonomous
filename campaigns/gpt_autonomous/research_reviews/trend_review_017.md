# Trend review 017 - compensated-current Pareto design after 80 materials

Reviewed 2026-09-27 UTC before material 082.

## Problem -> evidence -> gap -> calculation implication

### Bulk compensation must be paired with a conducting spin channel

The campaign's recent benchmarks separate three failure modes. Material 078 Cr0.5Fe0.5S reproduces opposed local moments and near compensation, but its P_DOS magnitude is 0.791 and rho is about 306 micro-ohm cm. Material 079 CrMnSb0.5P0.5 reaches M=0.0057 muB/cell and mesh-stable P_sigma about 0.99967, but rho remains 141-145 micro-ohm cm. Material 080 at x=0.25 lowers rho to 66.0 but weakens P_DOS to 0.556 and P_sigma to 0.937. Material 081 at x=0.375 locates a new Pareto knee: M=0.0099, P_DOS=0.9057, mesh-stable P_sigma=0.99967, and rho=88.7-89.4.

The unresolved design problem is now narrower than nominal compensation: determine whether a small shift toward the lower-disorder parent side can retain the x=0.375 spin channel while further reducing rho, and then stop local interpolation unless the gain is material.

### Verified substitution evidence supports the mechanism but not phase realization

S0204 (O'Leary et al., 2020, DOI 10.1063/5.0021467) reports that P substitution reduces the CrMnSb cell volume, moves the Fermi level into the minority gap, and makes x=0.5 robustly half-metallic over epitaxial strain. S0205 (Joshi et al., 2025, DOI 10.2139/ssrn.5337600) provides a recent parent-CrMnSb electronic and antiparallel-sublattice treatment. These sources support the chemical-pressure mechanism, but no exact x=0.375 or x=0.3125 synthesis report was identified in the documented scope.

S0206 (Stuelke et al., 2022, DOI 10.1016/j.jmmm.2022.169267) is a useful contradictory control: Si substitution can retain favorable bulk electronic structure, yet the predicted thin-film surface states sharply reduce polarization and exact compensation is lost. Bulk KKR polarization therefore cannot be promoted to an interface claim.

### Recent experimental compensated systems keep phase and finite-temperature behavior central

S0026 (2023, DOI 10.1103/PhysRevB.108.094407) experimentally demonstrates compensated ferrimagnetism in disordered (Co0.5Mn0.5)MnAl with C1b/B2-type order, a 634 K transition, and a sublattice spin crossover. S0193 (Bender et al., 2025, DOI 10.3390/ma18194449) shows that recent Co0.5Mn1.5Al work remains limited by coupled vacancy/antisite disorder. S0207 (Siewierska et al., 2021, DOI 10.1103/PhysRevB.104.064414) establishes Mn-Ru-Ga as a thin-film compensated platform but also shows composition, disorder, and transport are coupled. Together these studies make phase control and temperature-dependent sublattice compensation at least as important as a 0 K bulk polarization scalar.

## Decision consequence

One final bounded parent-side CrMnSb1-xPx composition is justified because material 081 is a new mesh-validated Pareto point and x=0.25/x=0.375 bracket a sharp current-polarization onset. The strongest local test is x=0.3125, halfway between those campaign points, with an interpolated unrelaxed lattice. It should compete explicitly against x=0.4375 and against leaving the family for a synthesis-anchored compensated Heusler. Continue locally after that only if the result produces a material Pareto improvement or resolves a still narrower transition; otherwise prioritize phase-anchored exploration and formation/interface questions.

Sources: S0026, S0193, S0204, S0205, S0206, S0207.
