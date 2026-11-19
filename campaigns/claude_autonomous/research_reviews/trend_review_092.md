# trend_review_092 - Ten-material refresh (materials 231-239) and finite-temperature-guided Fermi-level tuning of Fe-host Heuslers (2026-10-08 UTC)

Trigger (Section 6.1): ten-material refresh (last full refresh trend_review_084 at 231) and change of host family after T106 (Ge host closed by 239).

## 1. What was re-checked across 231-239 and what changed
| ID | Material | Key result | Rule |
|---|---|---|---|
| 231 | Co2Cr0.6Fe0.4Al L21 | rho limited by Y-site Cr/Fe chemistry | T98 |
| 232/233 | fcc Co90Fe10(Mn5) | P 0.45; Mn majority scatterer | T99/T100 |
| 234 | Ni0.9Co0.1MnSb | Tc follows e-count; dopant rho additive | T101 (corrected) |
| 235 | B2 Co55Fe40Cu5 | P peaks at Co50 | T102 |
| 236 | Ni0.9Pt0.1MnSb | 5d method-limited | T103 |
| 237 | L21 Co2MnAl | Tc ratio 0.60 (Z-dependent) | T104 |
| 238 | Co2MnSi0.9Al0.1 | Co2MnSi already at minority-DOS minimum | T105 |
| 239 | L21 Co2MnGe | P 0.968; Ge narrows gap; Tc 771 K | T106 |
Unchanged: the Pareto front (spin): C1b 132/045/228/047, L21 133/010/196, B2 180/185/184. Changed: three lines are now closed (Co2MnSi Fermi tuning, Ge host, Cr hosts), and the Tc calibration table now covers Z = Si/Al (and approximate Ge 0.85 if U0192 is confirmed).

## 2. External evidence (re-checked and new)
- S0342 Kurniawan, Miura, Hono 2022 (PRMaterials 6, L091402; NIMS MDR abstract): DLM finite-temperature KKR-CPA + machine learning; Co2FeAl0.4Sn0.6 and Co2MnGa0.2As0.8 predicted to be highly spin-polarized at room temperature; Fermi-level tuning improves the temperature dependence of P, especially in Co2FeAlySn1-y.
- S0222 Kurniawan 2021 (Acta Mater., registry): DLM temperature dependence of P in Co2Fe(Ga0.5Ge0.5).
- S0256 Huang, Tung, Guo 2015 (PRB 91, 134409; registry): Kubo longitudinal current polarization ~100% in Co2FeX (X = Al, Ga, In, Al0.5Si0.5, Sn) even where DOS polarization is not saturated.
- S0211 Sumida et al. 2025 (Commun. Phys. 8, 12; NIMS MDR): Co2MnSi film surface spin polarization ~75% (50 K) -> ~50% (300 K) at X; surface magnons enhance depolarization - thermal robustness of P is the device bottleneck (recent).
- S0202 Barwal 2024 (APL Mater.): Co2MnxFe1-xGe CPP-GMR 38-45% (recent).
- S0340 Guillemard 2020: P vs damping in Co2MnAlxSi1-x.
- S0281 Fecher 2007 (registry): Co2FeAl1-xSix E_F moves through the gap; half-metallicity only with +U.
- S0339 Yamashita 2024 (registry): spin-fluctuation-induced effective half-metallicity in Co2MnAl.
Primary papers: S0342, S0256, S0211, S0202, S0339 (5, independent groups 3+); recent (<= 24 months): S0211 (2025), S0202 (2024), S0339 (2024).

## 3. Problem -> evidence -> gap -> implication
Problem: device-relevant P must survive room temperature (S0211); finite-temperature KKR-CPA work (S0342, same method family as AkaiKKR) points to Fe-host Co2FeAlySn1-y with E_F tuned by the Al/Sn ratio. Evidence: campaign end members 150 Co2FeAl (29 e: P 0.976, minority DOS 6.1, M 4.90) and 227 Co2FeSn (30 e: P 0.986, minority DOS 20, M 5.63 below SP) bracket the predicted composition; T94/T106 warn that lattice expansion (Sn) narrows the PBE gap; 064 Co2FeAl0.5Si0.5 (29.5 e) has minority DOS 10.5. Gap: the 0 K Kubo transport of the predicted Co2FeAl0.4Sn0.6 has not been computed in the campaign; whether its predicted room-temperature advantage has a 0 K bulk-transport counterpart (and at what rho cost from Al/Sn valence-plus-size disorder) is unknown. Implication: compute L21 Co2FeAl0.4Sn0.6 as a direct test of a same-method published prediction.

## 4. Conflicting / negative evidence
- S0281: Co2FeAl0.5Si0.5 is probably not a half-metal without +U - PBE CPA may not show a gap at 29.5-29.6 e.
- T94: Sn lowers Tc and pulls the minority conduction edge down in Co2FeZ.

## 5. Coverage
Searches Q792-Q797. New source S0342. Re-used S0256, S0222, S0211, S0202, S0281, S0339, S0340. AkaiKKR/CPA can compute the 0 K counterpart (P_sigma, rho, Tc) but not the DLM temperature dependence in this protocol (no DLM run registered).

## Addendum (2026-10-08T08:49:15 UTC, after material 240) - T107: no PBE minority gap in Co2FeAl1-ySny
- 240 L21 Co2FeAl0.4Sn0.6 at 11.26 (vertex 11.23): M 5.41 (below SP 5.6), minority DOS at E_F 9.75 (150: 6.1; 227: 20), P_sigma 0.968 (below both end members 0.976/0.986), rho 10.8 (sigma_up 3.95 vs 8.28/9.40), Tc_tc 1189 K. Not supported (2/4). The S0342 room-temperature prediction has no 0 K PBE bulk-transport counterpart; Fe-host Al/Sn line closed. Together with T94/T105/T106, Z-site Fermi-level tuning of L21 hosts is exhausted in this method.


## Addendum (2026-10-08T09:35:41 UTC, after material 241) - T108: Mn-rich Co2MnSi keeps the gap; the 2025 optimum is extrinsic
- 241 L21 Co45Mn30Si25 (X Co0.9Mn0.1) at 10.71: M 4.594 (SP 4.6), Mn(X) -0.84 muB, minority DOS at E_F 1.01 (x = 25/27: 0.99/1.00), total DOS 22.4 (x = 25/27: 16.9/19.6), P_sigma 0.99917, rho 85.9, Tc_tc 827 K. Calculated total-DOS minimum at x = 25 vs experimental x = 27 (S0006): best explained by Co_Mn antisite suppression in real films (S0179). Mn on X costs about 8 uOhm cm and 8-9 K per % of X sites. Co-Mn-Si series closed.

