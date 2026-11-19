# trend_review_049 - T41 closed (B2 Co2Fe(Al,Si) series, 149-152); opening T42: Mn-based intrinsically-B2 Heuslers (Co2MnAl family) as a transfer test of the B-site localisation rule and as the missing B2 Tc calibration (2026-10-05)

Trigger (Section 6.1): the search changes alloy family. Co2Fe(Z) B2 is exhausted after 149-152; the next material moves to Mn on the Y/B sublattice.
This review does not replace the ten-material refresh due by 158; it is the family-change review. Sources verified in this round: S0242 (2025), S0243 (2026), S0244 (2026), S0245 (2008), plus re-checked S0021, S0237, S0239, S0240.

## What was re-checked / unchanged
- f_rho 0.88-0.94 (141) and Tc factors f(C1b) 1.35, f(L21) 0.92: unchanged.
- No calibration exists for mean-field Tc in **B2** Heuslers. 139, 145, 149, 151 and 152 all quote uncalibrated Tc_tc. This is now an explicit gap.
- Ordered compounds: Kubo transport is broadening-limited and only diagnostic (150 lesson). This still holds.

## T41 summary (B2 Co2Fe(Al1-xSix), clean Co A-sublattice, Fe/Z B-site CPA)

| x | Material | P_sigma | P_DOS | rho (uOhm cm) | Tc_tc (K) | M (muB/f.u.) | SP deficit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 149 | 0.997 | +0.35 | 26.5 | 1059 | 4.87 | 0.13 |
| 0 (L21) | 150 | transport diagnostic | | | 1282 | 4.90 | |
| 0.5 | 151 | 0.9925 | +0.07 | 40.3 | 1113 | 5.16 | 0.34 |
| 0.75 | 152 | 0.983 | -0.12 | 44.9 | 1095 | 5.27 | 0.48 |

Lesson: B-site disorder localises the minority edge states, so the transport spin asymmetry stays at or above 0.98 over a 0.75-e window, even when P_DOS turns negative (152). The cost is rising rho (sp-element contrast). Tc peaks near x = 0.5. B2 bulk P_sigma exceeds L21 CFAS (064: 0.957), the same direction as the B2 > L21 TMR of S0237.

## Research problem -> evidence -> gap -> implication

**Problem.** Is the localisation rule a general property of B2 Heuslers with a clean Co sublattice, or specific to Fe on the Y/B site? Device interest in B2 Co2MnAl is currently driven by:
- anomalous Nernst/Hall effects (S0021: Fermi-level tuning and order in Co2MnAl1-xSix);
- thick-film thermal harvesters (S0244 2026: 750-nm Co2MnAl films, B2 optimised at 600 C on MgO, Si interdiffusion degrades to A2; Ms about 600 emu/cm3).

**Evidence.**
- S0243 (Datta 2026, Phys. Scr., abstract): arc-melted Co2MnAl samples are B2 with different degrees of order. The more disordered sample shows a larger half-metallic gap and larger anomalous Hall conductivity, and B2 disorder lowers M and Tc while causing weak localisation. This is qualitatively the same "disorder helps the gap" direction as T41.
- S0245 (Umetsu 2008, JAP, abstract): B2 -> L21 order-disorder transition at about 950 K; Tc(L21) = 726 K, Tc(B2) = 677 K; Ms 4.07 (L21) and 4.16 (B2) muB/f.u., close to the Slater-Pauling value of 4.
- U0117 (Kumar 2022 JMMM, record only): supercell DFT on B2-disordered Co2MnAl; summary claims spin polarization up to 100% with disorder (unverified).

**Gap.**
- No KKR-CPA Kubo P_sigma or residual rho for B2 Co2MnAl has been verified.
- The campaign has no B2 Tc benchmark. S0245 provides a measured Tc for a **fully B2** ternary Heusler at known stoichiometry, the cleanest available B2 calibration point.

**Implication for 153.** B2 Co2MnAl (A = Co, B = Mn0.5Al0.5) serves as both:
- a benchmark: measured Ms and Tc in the B2 state (S0245) give the first f(B2) calibration factor;
- a transfer test: does B-site Mn/Al disorder localise minority states as Fe/Al did in 149?

Follow-ups (exploitation) would tune E_F with Si (S0021) or mix Fe/Mn on B.

## Conflicting/negative evidence
- S0240: Co2FeSi PCAR 40-60%. Si-rich ends lose DOS half-metallicity, consistent with 152's P_DOS of -0.12.
- S0244: B2 Co2MnAl films on Si degrade to A2 above 500 C, a processing constraint. A2 is outside the clean-Co-sublattice regime in which the localisation rule applies.

Sources: S0242 (2025), S0243 (2026), S0244 (2026), S0245, S0021, S0237, S0239, S0240, S0236. Coverage: 9 verified sources, including 3 recent (2025-2026), from at least 3 independent groups. All are abstract-level.
