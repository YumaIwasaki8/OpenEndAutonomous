# trend_review_043 - L21 Co2(Mn,Fe)Si line closed after calibration (134); C1b stoichiometry defects (excess Ni on the vacant 4d site) opened (2026-10-04)

Trigger (Section 6.1): mechanism change. Calibration (132/133) and the CFMS point (134) completed the L21
Co2(Mn,Fe)Si line. The next question is a defect mechanism in the calibrated C1b family, which matters for real
NiMnSb films.

## What 132-134 settled
- Calibration factors: f(C1b) = 1.35 (NiMnSb 983 K vs 730 K); f(L21) = 0.92 (Co2MnSi 908 K vs about 985 K).
- Co2(Mn,Fe)Si in one method:
  - P_sigma goes 0.9998 (x = 0.1) -> 0.994 (x = 0.4, CFMS, 134) -> 0.992 (x = 0.5);
  - calibrated Tc goes about 1040 -> 1170 -> 1195 K;
  - rho 7.3-8.9.
  - E_F crosses the PBE minority conduction edge between x = 0.1 and 0.4, but the edge states barely conduct.
  - Smooth front, no dominant point. Further x steps are uninformative, and every remaining electron-count lever
    costs rho (Z sp disorder: 002, 076; X-site Fe/Mn: 123, 086).
- Recurring CPA principle (112, 124/125, 129, 131, 134): heavy, disorder-damped minority states at E_F destroy DOS
  polarization far more than bulk Kubo P_sigma.

## Research problem -> evidence -> gap -> implication
Problem: NiMnSb films used in CPP-GMR show modest room-temperature MR (8%) despite bulk half-metallicity (S0215).
Real films and bulk samples deviate from stoichiometry. Excess Ni naturally fills the empty C1b 4d site, which is the
route to the full-Heusler Ni2MnSb.

Evidence:
- S0215 Wen et al. 2015 Sci. Rep. 5, 18387 (abstract): fully epitaxial NiMnSb/Ag/NiMnSb CPP-GMR gives 8% at RT
  (21% at 4.2 K). AMR indicates robust bulk half-metallicity against thermal fluctuation. The modest MR is attributed
  to interface effects.
- S0214 Govind et al. 2020 ACS Omega 5, 11895 (abstract): Ni1+xMnSb (x = 0, 0.3, 0.6) forms HH/FH composites as
  the VEC rises from 22 to 28. A transition from half-metallic to normal ferromagnet is reported with increasing x.
  Room-temperature moments are about 2.99 muB (NiMnSb) and 2.98 muB (Ni1.3MnSb), with a much lower value at x = 0.6.
- S0209 Rusz et al. 2006 PRB 73, 214412 (abstract, reused): disordered Ni2-xMnSb alloys form a continuous series
  from NiMnSb to Ni2MnSb. Exchange asymptotics differ strikingly between the end members; Tc was computed by mean
  field, RPA and MC.
- S0059 (reused): NiMnSb film damping is minimal at stoichiometry.

Gap: no bulk-transport (Kubo P_sigma, rho) evaluation of random excess Ni on the vacant site was found within the
documented scope. Experiments see the half-metal-to-ferromagnet transition only through magnetization and phase
fractions. Whether excess Ni(4d) kills bulk transport polarization, or only DOS polarization (the campaign's
recurring decoupling), decides whether Ni-rich composition control matters for CPP-GMR (bulk) or only for TMR.

Implication: 135 = Ni1.3MnSb in C1b with Ni0.3 on 4d (the S0214 composition), at the C1b anchored lattice with the
calibration f = 1.35. Stop after this material plus at most one follow-up if the result is surprising.

Sources: S0214, S0215 (new); S0209, S0059, S0061 (reused); campaign 048 (Mn on 4d), 132 (NiMnSb benchmark).
