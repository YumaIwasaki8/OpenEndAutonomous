# trend_review_090 - From calibration back to discovery: Fermi-level engineering of Co2MnSi by dilute Z-site Al (2026-10-08 UTC)

Trigger (Section 6.1): mechanism/objective change after the calibration benchmark 237 (T104); return to discovery on the L21 Co2MnSi electrode, and the ten-material refresh is due at 241 (last full refresh 084 at 231).

## 1. Re-checked campaign evidence
- 133 Co2MnSi (29 e): P_sigma 0.99994, Tc 908 K (exp about 985 K, ratio 0.92), rho 6.25 (ordered floor).
- Electron side: 010 Co2Mn0.9Fe0.1Si (29.1 e): 0.99983 / 959 K / 7.3; 196 Fe0.2 (29.2 e): 0.998 / 1011 K / 8.1 - electrons push E_F toward the minority conduction edge.
- Isoelectronic Fe+Al: 009 (Fe0.1/Al0.1): 0.99988 / 930 K / 10.3; 044 (0.3/0.3): 0.9944; 002 (0.5/0.5): 0.986.
- Strong hole side: 156 Co2MnAl0.625Si0.375 (28.375 e): 0.897 / 649 K / 19.2; 237 Co2MnAl (28 e): 0.633 / 439 K (ratio 0.60, T104).
- Gap: the dilute hole side (28.9 e, Al0.1 on Z without Fe) is missing; it decides whether E_F can be moved toward mid-gap (higher robustness) at small rho and Tc cost.
- Low-Ms gap conclusion re-checked: experimental Tc of low-moment half-metals is mostly low (Fe2CrSi 2 muB/f.u., Tc 520 K, summary U0190; CoFeMnSi 620 K; Co2MnAl 726 K at 1.0 muB/atom); only CoFeCrGe (866 K, S0326) exceeds 800 K below 1 muB/atom - the gap is largely physical (Slater-Pauling/Tc relation), not only method-limited.

## 2. External evidence
- S0340 Guillemard et al. (arXiv 2002.02686, 2020; abstract): Co2MnAlxSi1-x films with spin polarization tuned from 63% (Al-rich) to 100% (Si-rich half-metal); Gilbert damping falls from 1.1e-3 to 4e-4 and demagnetization time scales with 1/(1-P).
- S0021 Sakuraba 2020 (registry): Si promotes L21 order in Co2MnAl1-xSix; ANE maximum at x = 0.37.
- S0281 Fecher 2007 (registry): in Co2FeAl1-xSix, Si electron doping stabilises E_F mid-gap.
- Device need (summary, Q785): Co2MnSi MTJ tunnelling polarization 89% at 2 K falling to 72% at RT; CPP-GMR with Co2MnSi.

## 3. Problem -> evidence -> gap -> implication
Problem: E_F position inside the Co2MnSi minority gap controls polarization robustness and damping (S0340). Evidence: electron doping lowers P_sigma (010/196); strong hole doping destroys it (156/237). Gap: dilute hole doping (Al0.1) not computed. Implication: compute L21 Co2MnSi0.9Al0.1.

## 4. Coverage
Searches Q784-Q786. New source S0340. Unverified U0190. Re-used S0021, S0281, S0211, S0212.

## Addendum (2026-10-08T07:04:03 UTC, after material 238) - T105: Co2MnSi already sits at the minority-DOS minimum
- 238 L21 Co2MnSi0.9Al0.1 at 10.71: M 4.90 (SP), minority DOS at E_F 0.98 (133: 0.99), P_sigma 0.999916, rho 8.29 (sigma_up 6.96 -> 5.24), Tc_tc 859 K (-49 K; Mn-Co 13.6 meV). Partially supported (Tc 1 K short). Neither Z-site hole (Al) nor Y-site electron (Fe, 010) doping lowers the minority DOS; Co2MnSi is the polarization optimum of the family in this method.
