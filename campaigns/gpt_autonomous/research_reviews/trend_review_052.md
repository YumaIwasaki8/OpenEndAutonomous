# Trend review 052 — checkpoint after 140 resolved materials

Reviewed at the material-142 decision boundary after a complete v4.2 specification reload.

## Research problem → evidence → unresolved gap → next-calculation implication

1. **Balanced bulk polarization rather than a single half-metal label.** M138 preserved an excellent Co2MnGe/Si transport state (P_DOS 0.8827, validated P_sigma 0.999937, rho 6.22 micro-ohm cm) but gained only 1.1 K over M128 and remained below the registered 900 K target. The shallow response closes further Ge/Si subdivision. The next candidate should offer a mechanism capable of a material change in the multi-objective frontier, not another fractional interpolation.

2. **Published half-metallicity can fail under matched CPA/Kubo screening.** S0285 reports phase-pure L21 Fe2Cr0.75Co0.25Si and highlights it as a half-metallic composition, while S0286 supports Co-assisted phase formation and rising transition scale. M139 nevertheless produced P_DOS 0.6001, P_sigma 0.8643, rho 144.4 micro-ohm cm and Tc 184.2 K. Different correlation treatments, order models and lattice assumptions may explain the disagreement, but the immediate implication is to avoid extending that branch without an ordered/GGA+U diagnostic that this screening campaign does not presently provide.

3. **Dual-site CPA can retain a useful high-Tc frontier within a narrow composition window.** M140 Co2Fe0.5Mn0.5Al0.625Si0.375 passed all five registered targets after bz45 validation (P_DOS 0.6272, P_sigma 0.985061, rho 20.18 micro-ohm cm, Tc 1038.5 K, M 4.8498). M141 at xAl=.75 reduced P_DOS to 0.6153 and P_sigma to 0.96320 while lowering Tc to 1005.4 K. Thus M140 is a local balanced optimum; denser Al-rich subdivision is not justified. S0023's 2025 Co2MnAl1-xSix study independently shows that the Al-rich parent side can fall outside the half-metallic range, qualitatively supporting the observed turn.

4. **Disorder and interface sensitivity remain the translation bottleneck.** S0012 shows that Co-sublattice antisites can strongly reduce or reverse DOS polarization in Co2Fe/MnSi alloys. S0069 and S0271 emphasize that interfaces, symmetry breaking and surface magnons reduce practical spin polarization even when the ideal bulk is favorable. Therefore future candidates should preserve ordered Co sublattices where possible, use CPA on chemically intended sites, and keep bulk Kubo polarization distinct from a device-interface claim.

5. **Current opportunity.** The campaign has strong Pareto anchors in NiMnSb/Cu-Ni-MnSb, Co2MnGe/Si, M111 Co2FeAl, and M140 dual-CPA CFMS/AlSi. The next calculation should either (a) test a chemically distinct low-disorder substitution on one of these high-Tc parents, or (b) explore a new synthesis-supported family with a mechanism directly relevant to current polarization. It should not continue the closed Ge/Si, Fe2Cr/CoSi, or Al-rich M140 branches.

## Sources rechecked

- S0023 (2025): Co2MnAl1-xSix electronic/magnetic tuning; parent-series half-metal and Tc trend.
- S0069 (2025): electrical spin-injection review; disorder/interface constraints.
- S0271 (2025): surface-specific thermal depolarization in Co2MnSi.
- S0285 (2023): exact Fe2Cr1-xCoxSi phase and half-metal claim.
- S0286 (2025): annealing/phase/Tc evidence for Fe2Cr1-xCoxSi.
- S0287 (2024): mechanosynthesized Fe2CrSi order/synthesis evidence.

Coverage remains limited by the absence of matched Kubo transport measurements for most exact CPA compositions and by method differences between PBE/SRA, GGA+U, Monte Carlo, and experiment.
