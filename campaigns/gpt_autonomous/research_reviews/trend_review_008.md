# trend_review_008 — Fe/Co/Mn/Al substitution and experimentally anchored disorder

Reviewed 2026-09-26 UTC after material 028 closed the Sn/Sb local branch. This is a genuine direction change from Co2-based Z-site tuning to Fe-rich X-sublattice substitution, motivated by the need to test whether literature half-metallicity survives as useful Kubo current polarization in a synthesized quaternary series.

## Research problem → evidence → gap → calculation implication

1. **Ideal DOS half-metallicity often fails to predict current polarization.** Campaign M027/M028 retained P_sigma≈0.996–0.998 while P_DOS changed from 0.427 to 0.195. S0058 independently distinguishes orbital-selected and total-DOS polarization. The unresolved gap is whether a different, Fe-rich series with claimed 100% DOS polarization also exhibits low-resistivity current selectivity. **Implication:** use P_DOS only as a mechanism diagnostic and calculate Kubo P_sigma/rho explicitly.

2. **Fe2-xCoxMnAl now has direct recent phase and temperature evidence.** S0066 reports single-phase cubic samples for x=0.5–2.0, Co-dependent magnetism, measured Curie temperatures spanning 471–735 K, and calculated 75–100% spin polarization. S0067 predicts broad lattice windows of ideal half-metallicity; S0068 supplies updated lattice/moment/formation calculations. The gap is that these DOS/band claims are not matched to CPA Kubo transport and mean-field exchange under a clearly stated disordered-site model. **Implication:** begin at x=0.5, the smallest Co perturbation, because it is a controlled CPA test with an experimental phase anchor.

3. **High ordering does not guarantee high-temperature or interface polarization.** S0069 reviews electrical spin injection and emphasizes antisite/termination degradation; S0063 and S0065 likewise show surface/termination sensitivity in Sb-rich Heuslers. The gap is a lack of interface-resolved evidence for Fe1.5Co0.5MnAl. **Implication:** restrict the application conclusion to a bulk screen and treat interface transmission, damping, and finite-temperature depolarization as missing.

4. **Alternative 3d substitutions trade polarization for transition scale.** S0070 reports experimental Co1.5MnV0.5Al with improved L21 order and predicted 100% polarization but Tc≈533 K. S0066 reports Fe2-xCoxMnAl Tc below the campaign’s 800 K aspiration. The gap is whether campaign mean-field exchange follows or contradicts those lower experimental scales. **Implication:** freeze Tc as a likely trade-off/refutation discriminator, not an assumed success.

5. **The campaign needs experimentally anchored exploration, not another local Co2 composition.** M027 remains the polarization comparator; M005/M012 remain stronger exchange/low-rho comparators. A new family is worthwhile only if its literature half-metal mechanism produces distinct transport behavior or calibrates the campaign’s DOS-current separation. **Implication:** one Fe2-xCoxMnAl point first; continue locally only if it materially improves information or a Pareto objective.

## Sources used

- S0058 Kurniawan et al. 2022, finite-temperature Heusler polarization metrics, DOI 10.1103/PhysRevMaterials.6.L091402.
- S0063 Xu et al. 2026, Co2MnSb/CoFeMnSb bulk and surface sensitivity, DOI 10.1002/pssb.70268.
- S0065 Bhattacharya et al. 2024, endpoint MTJ interface transport, DOI 10.1039/D4CP01850H.
- S0066 Yadav et al. 2025, experimental Fe2-xCoxMnAl phase/magnetic series, DOI 10.1016/j.jallcom.2025.180579.
- S0067 Jain et al. 2018, lattice-range half-metal calculations for Fe2-xCoxMnAl, DOI 10.1063/1.5028925.
- S0068 Jain and Yadav 2026, updated electronic/magnetic/optical calculations, DOI 10.1007/s10948-026-07180-1.
- S0069 review, emerging ferromagnets for electrical spin injection, DOI 10.1038/s44306-024-00070-z.
- S0070 2025 experimental Co2-xMnVxAl substitution study, DOI 10.1016/j.jmmm.2025.173308.

## Decision boundary

The first Fe/Co/Mn/Al calculation is an exploration/calibration point, not a promised performance winner. Stay in this series only if validated P_sigma/rho or the discrepancy with measured Tc yields a sharply testable local question. Otherwise return to a different mechanism after one point.
