# trend_review_013 — ten-material refresh (040-049): from bcc/L21 spin transport to the C1b Sb/Si half-Heusler design space (2026-09-29)

Trigger (Section 6.1): ten completed materials since trend_review_011 (040-049), the C1b family has been mapped (045-049), and 049 answered the mechanism question raised in trend_review_012.
Live search this refresh: Q152 (2025 NiMnSb films / STO / magnonics) returned only pre-2016 primary work plus a 2020 JAP growth
review (not opened); recent (24-month) coverage for the C1b family remains a GAP. Recent sources available in the registry: S0054
(2024, FeCo damping vs local order); U0041 (2025 CFGG damping vs order, unverified).

## Re-checked (unchanged)
- T12 (damping ~ N(E_F); minority gap removes spin-flip channels): S0052, S0053, S0055, S0020 - unchanged.
- bcc FeCo proxy: additives raise N(E_F) (040 Fe antisites 7.63, 041 V 9.53 vs 028 5.02) - closed.
- Co2Fe(Ga,Ge) (042/043): no GGA gap at E_F; P_sigma max at x = 0.5 (matches PCAR direction, S0058) - closed.
- L21 Co2Mn(Fe)(Si,Al) compensation: linear dn-Tc trade-off (009/044/002) - design constraint retained.

## T13 (new). C1b Ni-Mn-(Sb,Si) half-Heuslers: best campaign minority gap, Si-specific Tc lever, order-sensitive
- Evidence (campaign, 0 K KKR-CPA):
  045 Ni0.9Cu0.1MnSb: dn 0.56, P 0.99997, rho 8.0-8.4, Tc 880 K;
  046 NiMnSb0.75Si0.25: Tc 1127 K, dn 0.71, P 0.99992, rho 13.9;
  047 NiMnSb0.5Si0.5: Tc 1249 K, dn 0.55, P 0.99996, rho 14.0 (supported; best balanced point);
  049 NiMnSb0.5Sn0.5 (isoelectronic, larger): Tc 765 K, dn 9.11, M above Slater-Pauling -> E_F below gap.
  Mechanism: the Si benefit is lattice compression / Si p-d hybridization, not electron count.
- Defect hierarchy (campaign): 5% Mn/Ni antisites destroy the gap (046 run_002: dn 7.86, P 0.944; cost ~2.9 eV/pair) whereas
  5% interstitial Mn(4d) is mild (048: P 0.9945, dn 2.65, rho 34.8).
- Literature: S0062 (NiMnZ Tc and gap depend on Z, Si best), S0063 (NiMnSi HM, gap ~1 eV; Ni-involving defects destroy HM),
  S0064 (excess Mn weakly coupled, Mn_E canted; thermal disorder closes gap), S0059 (NiMnSb films damping low 1e-3), S0061
  (NiMnSb Tc 730 K; interface termination critical).
- Gap: C1b stability of Sb/Si solid solutions (NiMnSi not grown); finite-temperature half-metallicity (S0064); interfaces (S0061).
- Conflicting/limiting: mean-field Tc overestimates (~+150 K for NiMnSb-type); collinear CPA misses Mn_E canting; lattice of the
  Si end member is theoretical.

## Campaign Pareto context after 049
- Spin transport + Tc: 047 (P 0.99996, Tc 1249 K, rho 14.0) > 046 > 045; L21 032 (P 0.992, rho 24.3, Tc 1457 K) keeps the Tc lead.
- Low rho + high P: 045 (rho 8.0), 028 (B2 FeCoAl, P 0.990, rho 9.8, Tc 1748 K).
- High rho + high P (CPP-GMR bulk scattering): 033/035 (L21 Cr resonance).

## Implication for the next calculations
1. The C1b family is mapped; further Sb/Si tuning has diminishing returns. Keep 047 as the lead recommendation.
2. Next exploration should test whether the "compression + sp-hybridization" lever transfers to other gap hosts or to a Tc-rich
   family, or open a genuinely new property class (e.g. compensated/low-moment ferrimagnets, or high-rho soft magnets), with a
   specific mechanism question.
3. Maintain the order/defect lens for any recommended half-metal.

## Sources
S0059-S0064, S0062, S0020, S0052-S0055 re-checked; recent-coverage gap recorded (Q152).
