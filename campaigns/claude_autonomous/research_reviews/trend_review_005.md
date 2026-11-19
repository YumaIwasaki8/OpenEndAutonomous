# trend_review_005 — ten-material refresh (materials 011-020): complementary-scatterer design of high-Ms, high-rho FeCo alloys (2026-09-28)

Trigger: Section 6.1 (>= 10 completed iterations since trend_review_003's ten-material refresh; materials 011-020).
trend_review_003 (T6 soft magnets) and trend_review_004 (sp-scattering reversal) remain the records for their
iterations; this review re-checks them against the ten new results and adds new verified sources.

## Part A. What materials 011-020 established (re-check of T6 and trend_review_004)
- sp additives in bcc Fe0.63Co0.27 (same lattice/settings): Al 17.4 < Si 32.4 ~ Ge 33.4 uOhm cm at M 2.01-2.04
  muB/atom -> valence count (3 vs 4 sp electrons), not level depth, controls majority-channel scattering
  (trend_review_004 conclusion re-checked: unchanged).
- d additives: V (10%) 36.6 uOhm cm with inverted transport polarization (sigma_up 0.40 < sigma_dn 0.79 a.u.);
  V and Cr carry antiparallel moments (-1.0 to -1.5 muB) and block the host-majority channel resonantly.
- Complementary-scatterer rule (new, controlled): combining a majority blocker (V, Cr) with a minority limiter
  (Si) gives large positive deviations from Matthiessen's rule: Si5V5 55.8 (+62% over linear), Si7V3 49.2 (+46%),
  Si5Cr5 61.9, Si4Cr4 53.4 uOhm cm; the equal-anisotropy control Al5Si5 gives only +5.5% (26.3). Cr is a stronger
  blocker than V at equal content with a smaller net moment penalty.
- Moment levers: ratio tuning at fixed total additive is inefficient (~2.9 uOhm cm per 0.01 muB/atom); lowering
  the total additive at 1:1 is ~2.4x more efficient (~1.2 uOhm cm per 0.01 muB/atom). Current A2 Pareto set:
  Si5Cr5 (61.9, 1.976) and Si4Cr4 (53.4, 2.045); both dominate every single-additive alloy.
- Mean-field Tc_tc stays 1570-1630 K throughout (overestimate; not a discriminating objective in this family).
- Ordering robustness: material_020 (B2 partial order of the Si4Cr4 composition) tests the main model risk;
  outcome recorded in its own row (see Part D once available).

## Part B. Verified evidence added since trend_review_004 (mechanism and device need)
- S0032 (Mertig et al. 1994, PRB): ab initio KKR residual resistivity of dilute ternary alloys; Matthiessen's rule
  holds in Cu but deviations follow the two-current model in ferromagnetic Ni -> supports computability of the
  complementary-scatterer effect.
- S0033 (Kajzar & Parette 1980, PRB): V, Cr, Mn impurities in Fe carry large antiparallel localized moments
  (virtual bound states), decreasing with concentration -> matches the calculated V/Cr moments and their growth at
  lower content (-1.00 -> -1.17 muB for V; -1.32 -> -1.52 muB for Cr).
- S0034 (Lowitzer et al. 2009, PRB): KKR-CPA shows Fe1-xCrx residual rho linear to ~10% Cr then a plateau, because
  minority-spin conduction dominates and is nearly insensitive to Cr/V -> explains why an sp minority limiter is
  needed and why V10 alone saturates.
- S0035 (Freitas & Berger 1988, PRB): B2 ordering raises rho of CoxFe100-x at 30-40 at.% Co (gap at E_F) but lowers
  it at 40-70 at.% Co -> ordering effect for our Fe-rich hosts is composition-sensitive and must be computed.
- S0036 (Han et al. 2022, Nature; arXiv abstract): multicomponent Fe-Co-Ni-Ta-Al soft magnet reaches 103 uOhm cm
  with Hc 78 A/m but only ~100 A m2/kg (moderate Ms), via coherent paramagnetic nanoparticles -> the field pursues
  high rho with microstructure at a large Ms cost; our route raises intrinsic (single-phase) rho at Ms ~2 muB/atom.
- Device-side leads (unverified): Cr in Fe70Co30 for corrosion resistance with Ms dilution (2026, U0012); FeCo-2V
  rho ~40 x10^-8 Ohm m (U0018); Cr/Si patents for FeCo laminations (U0023).

## Part C. Unresolved gaps -> implications for the next calculations
1. Ordering and short-range order: A2 CPA overestimates disorder if B2/D03 order forms; B2 robustness (material_020)
   decides whether quenched-state predictions are the only relevant ones. If rho survives ordering, explore
   B2-compatible designs; if not, restrict device claims to rapidly solidified/film states.
2. Finite temperature: residual CPA rho excludes phonons/magnons; spin mixing at RT weakens two-current
   enhancements (S0028 framework) - the enhancement at 300 K is likely smaller than at 0 K; CPA cannot quantify it.
3. Coercivity/magnetostriction/anisotropy are not computable; Cr and Si are known to lower magnetostriction/anisotropy
   in Fe (general knowledge, unverified) - remains an inference only.
4. Family saturation: further A2 composition tuning (Si3Cr3, Mn blocker, Cr+V) gives incremental gains; after the
   ordering test, one or two more design-curve points are worthwhile, then an exploration step (different host or
   application: e.g. Fe-Ni-based or Heusler-derived hosts where the complementary rule could raise rho for
   spin-caloritronic or sensor layers, or a return to MTJ electrodes with Co antisite robustness).

## Part D. Ordering robustness result (material_020, closed before this review was finalized)
- B2 partial order of Fe0.65Co0.27Si0.04Cr0.04 (A: Fe0.92Cr0.08, B: Co0.54Fe0.38Si0.08) gives rho 59.4 uOhm cm
  (mesh-validated) vs 53.4 in A2, with M 2.055 vs 2.045 muB/atom: ordering closes the minority channel further
  (0.158 vs 0.257 a.u.) while Cr keeps blocking the majority channel. Direction consistent with S0035 (ordering raises
  rho at 30-40 at.% Co). Implication: for Fe-rich hosts A2 predictions are conservative; the design survives the
  usual ordering anneal (only one assumed occupancy model tested).

## Conflicts / cautions
- U0015 (patent, unverified) weights Al above Si per wt% at finite temperature in Fe-Cr heating alloys, opposite to our
  0 K CPA ranking; different host/temperature, not a verified conflict.
- S0035 implies ordering can increase rho near 30-40% Co; the common belief that ordering always lowers FeCo rho
  (U0024, equiatomic) does not transfer to Fe-rich compositions.

## Recent-coverage statement
Verified within 24 months: S0024 (2025), S0027 (2024). The 2026 FeCoCr (Springer), 2025 multicomponent SMC review
(ScienceDirect 403) and 2025 (Co,V,Si) steel papers were not accessible (leads). Foundational verified sources: S0028,
S0029, S0032, S0033, S0034, S0035, S0036.

## Sources (stable IDs)
S0024, S0025, S0027, S0028, S0029, S0030, S0031, S0032, S0033, S0034, S0035, S0036 (new); leads U0012, U0018, U0023, U0024.
