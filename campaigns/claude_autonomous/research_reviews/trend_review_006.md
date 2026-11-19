# trend_review_006 — family/application change: complementary two-current scatterers in fcc Ni-Fe (permalloy) soft-magnetic films (2026-09-28)

Trigger: Section 6.1 change of alloy family, structure (bcc -> fcc) and target application (FeCo laminations ->
permalloy-type thin-film cores/shields/sensor layers). trend_review_005 remains the record for the FeCo family.

## T7. High-resistivity permalloy for high-frequency film inductors, write-head/shield layers and sensors
- Research problem: Ni80Fe20 permalloy has near-zero magnetostriction and very low coercivity but low
  resistivity (~20 uOhm cm at RT; film value), limiting high-frequency use (eddy currents) in integrated inductors
  and heads. Industrial fixes add Mo or Cr (Mo-permalloy, NiFeCr seed/shield layers).
- Evidence (verified): Farrell & Greig 1968 (S0037, J. Phys. C) - residual resistivity of Ni alloys is very small for
  near neighbours (Co, Fe, Cu, Pd) but large for Cr, V, Ti; strong Matthiessen deviations in Ni-Co/Ni-Fe/Ni-Mn
  explained by spin-dependent scattering with spin mixing. Fert & Campbell 1976 (S0028) - two-band model for Ni and
  Fe alloys. Mertig et al. 1994 (S0032) - ab initio KKR reproduces two-current Matthiessen deviations in Ni.
  Willard et al. 2025 (S0038, JAP 137, 123909) - Ni73Fe18Cr9 has Ms just under two-thirds of permalloy and is used as a
  low-magnetization ferromagnet in Josephson junctions (recent device use of NiFeCr).
- Evidence (unverified leads): 2 wt% Mo or Cr raises permalloy-film resistivity to >60 uOhm cm (~3x) with ~5% Bs loss
  (patent snippet, U0027); Ni-Fe-Cr/V residual resistivity follows the two-current model up to ~15% Fe and 7-8% Cr
  (Pramana paper, U0022); Cr in-situ alloyed SLM NiFeMo (2024) lowers Ms (snippet).
- Mechanism link to the campaign: in Ni, Fe impurities scatter mainly the minority channel (majority weakly
  scattered), whereas Cr/V form majority-direction virtual-bound states (S0037 large rho for Cr/V/Ti) - i.e. permalloy
  with Cr is a natural complementary pair, the fcc analogue of the Si+Cr rule found in bcc FeCo (trend_review_005).
- Unresolved gap: whether KKR-CPA reproduces the large Cr-induced enhancement in concentrated NiFe and how much
  moment (and Tc) is lost; whether an sp additive (Si) or Mo is more moment-efficient in this host.
- Implication: compute Ni-Fe-Cr (and later Ni-Fe-Si / Ni-Fe-Mo) at fixed permalloy host fractions; CPA gives rho, M,
  Tc; magnetostriction/anisotropy (the key permalloy design parameters) are not computable.

## Conflicts / cautions
- Spin mixing (strong at RT in Ni alloys; S0037) reduces two-current enhancements at finite temperature; CPA residual
  values overstate RT contrasts.
- Ni-Cr alloys lose ferromagnetism quickly with Cr; Tc reduction may be the limiting factor.

## Recent-coverage statement
Verified within 24 months: S0038 (2025). Other recent items (2024 SLM NiFeMo-Cr) are leads only.

## Sources (stable IDs)
S0028, S0032, S0037 (new), S0038 (new); leads U0022, U0027.
