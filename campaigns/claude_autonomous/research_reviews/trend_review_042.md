# trend_review_042 - calibration programme for the spintronic front: C1b done (132), L21 Co2MnSi next (2026-10-04)

Trigger (Section 6.1): structural family change (C1b -> L21) and a change of purpose from discovery to calibration of
the front families before further discovery and the eventual final ranking (Section 18 requires transparent,
uncertainty-aware ranking).

## Why calibration now
- 132 showed the campaign's C1b mean-field Tc overestimates the measured NiMnSb Tc by 35% (983 K vs 730 K, S0061).
  Calibrated C1b front values:
  - 045 Ni0.9Cu0.1MnSb: about 650 K;
  - 061 NiMnSb0.9Sn0.1: about 770 K;
  - 047 NiMnSb0.5Si0.5: about 930 K.
- The other front family, L21 Co2MnSi-based, has never been benchmarked against its stoichiometric parent. Affected
  points: 010 (0.9998, 959 K, 7.3), 004 (0.9988, 851 K, 6.3), 124/125 (935/944 K) and 123 (718 K).
- If the L21 mean-field Tc is closer to experiment than C1b's, raw Tc values from the two families are not
  comparable in the final ranking. The campaign's raw values currently place C1b points above many L21 points.

## Evidence
- S0211 Sumida et al. 2025 Commun. Phys. 8 (abstract): Co2MnSi is the most investigated half-metallic Heusler, with a
  high Tc of about 985 K. Surface spin polarization measured by spin-ARPES is about 60-75% at 50 K and about 30-50%
  at 300 K. The surface depolarization follows a thermally excited magnon model well below Tc. Devices degrade at
  room temperature, which is the current device bottleneck.
- S0212 Zhang et al. 2020 IUCrJ 7, 113 (full text via PMC): Co2MnSi is a good half-metal with Tc higher than
  985 K. Experimental lattice parameter 5.646 A. Co2-xRuxMnSi (x = 0, 0.25) are rigorous half-metals; Tc > 750 K
  for all x.
- S0208 Ritchie 2003 PRB (reused): Co2MnSi single crystal, PCAR 56%.
- S0180, S0179 (reused, T33): Mn-deficient Co2MnSi film physics.
- Theory context: mean-field Tc for Co-based full Heuslers is known to be closer to experiment than for
  half-Heuslers. The localized Mn moments in NiMnSb rely on long-range RKKY-type coupling, while Co-Mn
  nearest-neighbour exchange dominates in Co2MnSi (campaign data: 124 Mn-Co(X) 15.6 meV vs 132 Mn-Ni 2.46 meV).
  This is an inference to be tested, not a cited fact.

## Gap -> implication
- No same-method Co2MnSi reference exists in the campaign.
- 133 = stoichiometric Co2MnSi (L21) at the verified lattice (5.646 A = 10.669 bohr, S0212) with the campaign's L21
  settings (010/124 protocol, 3-point scan).
- Stopping rule: one L21 benchmark. After it, the calibration factors f(C1b) and f(L21) are fixed and discovery
  resumes with calibrated Tc targets (calibrated Tc >= 800 K for room-temperature margin, S0211).

Sources: S0211, S0212 (new); S0208, S0061, S0179, S0180 (reused); campaign 010, 124, 132.
