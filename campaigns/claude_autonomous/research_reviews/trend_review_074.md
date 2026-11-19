# trend_review_074: Family and application change to fcc 3d high-entropy alloys with tunable Curie temperature for near-room-temperature magnetocaloric use (2026-10-07 UTC)

**Trigger (Section 6.1):** a change of alloy family (bcc/B2 Fe-Co to fcc CoCrFeNi-based solid solutions), of target application (AC soft magnets to magnetocaloric refrigeration and thermomagnetic devices), and of figure of merit. For a second-order magnetocaloric material the goal is a Tc placed near the working temperature (about 250-350 K) with a large moment, not a maximized Tc. The Fe-Co thread closed with T73 (206). This review also serves as the 10-material refresh (previous full review: 070).

## 1. What was re-checked and what is new
- **S0296: Belyea et al. 2015** (Sci. Rep. 5, 15755; PMC full text).
  - NiFeCoCrPd_x is single-phase fcc for x = 0-11.11 at% Pd.
  - Tc rises monotonically from about 100 K (0% Pd) to about 280 K (11.11% Pd), and Ms at 5 K from about 30 to 46 emu/g.
  - The transition is second order, and refrigerant capacity improves by about 40%.
  - The authors explain the trend qualitatively (mean field, Bethe-Slater, lattice expansion); there is no first-principles calculation in that paper.
  - Pd above 10% is outside this campaign's element rule, so the 280 K endpoint cannot be reproduced directly.
- **S0297: Tiwari et al. 2026** (arXiv 2605.25236, abstract), recent.
  - Equiatomic FeNiCoCrCu has Tc 110 K. Fe/Co-enriched Fe34Ni17.7Co24.8Cr15.2Cu8.3 reaches 420 K, with |dS| 1.24 J/kg K at 1.6 T and RCP 92 J/kg.
  - DFT plus Monte Carlo shows Cu dilutes the magnetic sublattice and lowers Tc.
  - Composition (Fe/Co enrichment vs Cr) is therefore the main Tc lever, and the target window spans the 110-420 K range.
- **Search summaries (U0154, unverified):**
  - CoCrFeNi Tc is about 120 K.
  - KKR-CPA DLM calculations give zero local moments on Ni, Co and Cr, and Cr has no self-consistent DLM moment (arXiv 2001.11416).
  - A 2025 study correlates Cr content with magnetic order and MCE in FeCoNi-based medium-entropy alloys (not opened).
- **Campaign evidence:**
  - 141 (A1 NiCoFe): KKR-CPA reproduced M (1.64 vs 1.7 muB/atom) and rho (4.6 vs 4.87 uOhm cm).
  - 204: Cr antiparallel in mixed shells (T71).
  - The campaign has never calculated a Cr-containing fcc HEA, and never tested how well its ferromagnetic-reference mean-field Tc works for a low-Tc, weakly magnetic alloy.

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Place a second-order Tc near room temperature in an earth-abundant, single-phase fcc alloy while keeping the moment large.
- **Evidence.**
  - Tc can be tuned from 100 to 420 K by Pd, Fe/Co enrichment or Cu dilution (S0296, S0297).
  - Cr suppresses magnetism: it is antiparallel or carries no moment.
- **Gap.**
  - It is unclear whether KKR-CPA ferromagnetic-reference mean-field Tc (tc mode) gives usable absolute Tc for these weakly magnetic, Cr-rich alloys.
  - The mean-field overestimate of near-critical moments is unknown here.
- **Implication.**
  1. Benchmark equiatomic CoCrFeNi (experimental Tc about 100-120 K, Ms about 30 emu/g) to calibrate.
  2. Then use the calibrated trend to design Fe/Co-enriched or Pd(<=10%)-modified compositions targeted at about 300 K.
- **Limitation.** AkaiKKR/CPA cannot compute the magnetic entropy change or hysteresis. Only Tc, M and exchange serve as proxies.

## 3. Limitations
- Only 2 verified sources (one full text, one recent abstract); experimental details of S0297 were not read.
- Single-site CPA misses short-range order and Cr-Ni clustering, which are known to matter in CoCrFeNi (general knowledge).

## 4. Coverage
- **Searches:** Q656-Q658.
- **New sources:** S0296 (2015), S0297 (2026).
- **Reused sources:** S0226 (Mu 2018, NiFeCoCrMn electron scattering), S0025.
- **Unverified:** U0154.

## Addendum (2026-10-07 UTC, after material 207) - T74: calibration of FM-reference mean-field Tc for Cr-diluted fcc HEAs
- 207 A1 CoCrFeNi: Fe 2.11, Co 1.22, Ni 0.35, Cr -0.84 (antiparallel), M 0.680 muB/atom (2.2x the 0.30 measured), Tc_tc 359 K (3.6x the about 100 K measured, S0296), rho 43.0, a_fit 6.719 bohr. Partially supported.
- Implication: a 300 K experimental target corresponds to Tc_tc of about 900-1100 K if the ratio transfers. Next: a second calibration point with a measured near-room-temperature Tc.

## Addendum (2026-10-07 UTC, after material 208) - T75: Cu raises FM-reference Tc in CoCrFeNi via exchange strengthening
- 208 A1 CoCrFeNiCu: Tc_tc 461 K (+28% vs 207), M 0.545 (diluted), Fe 2.32, Co 1.32, Cr -1.15; Fe-Co 10.5, Co-Co 9.0, Fe-Fe 7.1 meV (vs 7.2/6.7/2.9); rho 60.3; a_fit 6.762. H-Cu-enhance supported (S0298 direction); S0297 dilution claim not reproduced for Tc.
- Calibration ratio drifted 3.6 -> 4.2 (S0297 110 K); measured +10% vs computed +28%. Next: test a near-room-temperature reference to check the drift.

## Addendum (2026-10-07 UTC, after material 209) - T76: constant-offset calibration
- 209 A1 Fe34Co24.8Ni17.7Cr15.2Cu8.3 (S0297, 420 K): Tc_tc 671 K (ratio 1.60), M 0.934, Cr -1.59, rho 50.4. Supported (ratio decreases).
- Offsets Tc_tc - Tc_exp: +259 (207), +351 (208), +251 K (209): Tc_exp about Tc_tc - 300 +/- 50 K. Room-temperature target -> Tc_tc 550-650 K. Calibration sequence closed; next: design with larger net moment (limit Cr compensation).

## Addendum (2026-10-07 UTC, after material 210) - T77: Cr dominates Tc reduction; no moment gain at matched Tc
- 210 A1 Fe30Co20Ni30Cr8Cu12: Tc_tc 861 K (about 560 K expected exp.), M 1.009, Cr -2.22, Fe-Co 14.2 meV, P_sigma +0.16, rho 43.7. Partially supported (Tc above window).
- Cr: about -35 to -45 K Tc_tc per at%; Ni/Cu dilution of Fe/Co: about -10 K per at%. M vs Tc_tc remains one-dimensional across 207-210. Next: a different Tc reducer (Mn, V) or close the family.

## Addendum (2026-10-07 UTC, after material 211) - T78: Mn trapped parallel in the FM reference (locally unstable)
- 211 A1 FeCoNiCuMn: FM reference gives Mn +3.05 (parallel), M 1.611, Tc_tc 794 K, rho 15.0, P_sigma +0.76. But Mn-Mn -35.6 meV gives a concentration-weighted field on Mn of about -54 meV: the parallel-Mn state is locally unstable, consistent with the reported antiparallel Mn (U0159). Partially supported, with a state-stability flag; scan not strictly bracketed (fit 6.844).
- Method rule: check J0 sign for Mn-containing alloys before trusting M/Tc. The Cr family is self-consistent (Cr converges antiparallel).
