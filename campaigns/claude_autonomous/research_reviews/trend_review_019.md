# trend_review_019 - application change: high-frequency soft magnets (Fe-Si-Al / Sendust) and calibration of intrinsic resistivity (2026-09-30)

Trigger (Section 6.1): change of target application (spin-polarized electrodes/pMTJ -> MHz soft-magnetic cores and
inductors) and of the figure of merit (high polarization/low rho -> high Ms with HIGH intrinsic resistivity), after the
067 benchmark closed the D022 ferrimagnet direction as method-limited. Also triggered by a method question the campaign
never tested: whether KKR-CPA residual resistivities are quantitatively meaningful for a well-characterized disordered alloy.
Searches: Q197-Q201 (WebSearch, WebFetch, Crossref API; Springer/ScienceDirect/AIP pages 403 or auth-redirect;
magnetism.eu slides certificate error). New verified sources S0082-S0084.

## Re-checked from trend_review_017/018
- Cubic spin-electrode Pareto set (010/009, 028, 032, C1b 061/045/062; CFAS benchmark 064 P 0.957) unchanged.
- T17 (D022 Mn3Z) CLOSED after 067: same-method Mn3Ga Tc_tc 365 K vs experiment > 730 K; D03 Mn3Z Tc (052/053) flagged.
- Campaign soft-magnetic points so far were A1 Ni-Fe(-Cr/Mo/Si) 022-025 (M 0.84-0.94 muB/atom, rho 13-23, Tc 650-661 K)
  and bcc Fe-Co(-Al/Si) 011-017 (rho 17-33 at 10% sp solute) - none calibrated against a measured resistivity.

## Trend T18: MHz soft-magnetic composites based on Fe-Si-Al
- Problem: at MHz frequencies, intra-particle eddy losses dominate unless the alloy's intrinsic resistivity rises without
  losing Ms; hysteresis loss needs low anisotropy/magnetostriction (Sendust's zero-K1/zero-lambda composition).
- Recent evidence (2025): Sn diffusing into FeSi9.1Al5.4 (wt%) substitutes Al sites (negative DFT formation energy
  for Sn@Al only), raises the composite resistivity (41.8 -> 148-190 kOhm cm, a composite value) and lowers coercivity; Ms of
  the particles goes from 144 to 136 emu/g (S0083). Recent (2024): carbonyl-iron-doped Fe-Si-Al composites trade permeability,
  Ms (160 emu/g) and core loss (S0084, record only).
- Recent theory (2024): first-principles Sendust in A2/B2/D03 shows itinerant Fe-3d character, a small B2 exchange stiffness,
  Al-for-Si substitution raises the exchange stiffness, and calculated Tc of the same order for all three structures (S0082).
- Unresolved gap: intrinsic (alloy) resistivity of substituted Sendust at fixed D03 order has not been quantified by a
  disorder-resolved method in the verified sources; S0083's resistivity is a composite value dominated by interfaces.
- What AkaiKKR/CPA can evaluate: Ms (muB/atom), residual rho from chemical disorder (Kubo-CPA, 0 K), mean-field Tc. It
  CANNOT evaluate K1, lambda_s, permeability, core loss or phonon/magnon resistivity (room-temperature rho is larger than
  the residual value).
- Implication: first calibrate the method on the base alloy (Ms vs S0083's 144 emu/g = 1.26 muB/atom); then test
  Sn-on-Al substitution (S0083 mechanism) as a discovery step with a same-method comparator.

## Conflicting/negative findings
- S0083's resistivity increase is measured on composites; bulk intrinsic rho changes may be much smaller.
- Search snippets quote Sendust Tc ~733 K (experiment) and a calculated D03 Tc ~1480 K (unverified; U0052): mean-field
  or 0 K exchange may strongly over-estimate Tc in this itinerant system (S0082 abstract supports the itinerant caveat).

## Method risks
- D03 order assumed (real Sendust is partially B2/D03 ordered); Fe-excess (74.5 vs 75 at%) neglected.
- Residual rho excludes thermal scattering; comparison with room-temperature measured rho is qualitative.
