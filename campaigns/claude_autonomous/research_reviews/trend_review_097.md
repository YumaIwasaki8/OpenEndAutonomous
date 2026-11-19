# trend_review_097 - Bridging the two B2 spin-filtering regimes: Co50(Fe1-yAly)50 between B2 FeCo-X and B2 Co2FeAl (2026-10-08 UTC)

Trigger (Section 6.1): change of research question after closing the Co2FeAl defect-attribution line (T116-T119, materials 249-252); the next decisions connect two validated fronts of the campaign that have so far been explored separately.

## 1. What was re-checked and what is unchanged
- Front A (B2 FeCo-based, dilute sp/noble additions on the Fe sublattice): 180 Co50Fe45Cu5 (P 0.9905, rho 3.9, Tc 1760 K, cnd 60 validated), 185 Co50Fe45Cu2.5Zn2.5 (0.9964 / 4.8 / 1754 K, validated), 184 Zn5 (0.9953 / 5.8), 161 Co45Fe51.25Al3.75 (0.9911 / 8.8), 056 Co50Fe45Al5 (0.966 / 9.3), 028 Fe50Co45Al5 (0.9913 / 9.8). Mechanism (campaign T-rules up to T109): the minority channel of B2 FeCo is d-like and strongly scattered by dilute sp/noble impurities on the Fe sublattice while the majority sp-d channel stays fast; P_sigma reaches about 0.99-0.996 at very low rho, with Tc about 1750 K (calc; calibration factor about 1.15 for B2 FeCo).
- Front B (B2 Co2FeAl-type Heuslers): 149 Co2FeAl (0.9972 / 26.5 / 1059 K, cnd 60 validated) - here a genuine B2 minority pseudogap at E_F (minority DOS 3.4) gives the filtering; rho is 5x higher; T117-T119 give its defect tolerance.
- Unchanged: Pareto front (spin): C1b 132/045/228/047, L21 133/010/196, B2 185/184/180, B2 149. Validated: 133, 132, 149, 180, 184, 185, 248, 252.
- Not yet computed: any B2 Co-Fe-Al composition between 5% and 25% Al. Within the Co50 line, Al5 (056) gives P 0.966 (sigma_dn 0.079) and Al25 (149) 0.997 (sigma_dn 0.0023) - the minority conduction falls by x35 between the two, but the path (monotonic, a crossover minimum, or an early pseudogap) is unknown.

## 2. External evidence
- S0293 Weber et al. 2019 (J. Phys. D, DOI 10.1088/1361-6463/ab2096; registry title "Gilbert damping of CoFe-alloys"): damping of CoxFe1-x films has a minimum near 28% Co, associated with a DOS minimum at E_F (search summary Q837) - links low DOS at E_F to low damping in the same alloy class.
- Q837 summaries: (Fe1-yCoy)98Al2 films reach effective damping about 0.002 with Ms about 1800 emu/cc (Fe-Co-Al thin-film patent/paper summaries; unverified U0200) - small Al additions to FeCo are an active low-damping, high-Ms film route for high-frequency devices.
- S0348 (new) Perevozchikova, Irkhin, Semiannikova, Marchenkov 2024 (Phys. Met. Metallogr. 125, 1408; arXiv 2410.12611 abstract): Co2FeZ (Z = Al, Si, Ga, Ge, Sn, Sb) - magnetization of Co2FeAl and Co2FeSi follows Slater-Pauling; resistivity shows quadratic T dependence below 30 K and above 65 K and T^3.5-4 between (two-magnon scattering) - recent experimental transport benchmark of the Co2FeZ end of the bridge.
- S0346 (2014) and S0258 (2018): B2 Co2FeAl films with low damping and about 60% measured P.
- S0280 (2025): electron-count control of Co-based Heuslers.
Primary papers: S0348, S0293, S0346, S0258, S0280 (independent groups 5); recent (<= 24 months): S0348 (2024), S0280 (2025). Device-need recency: S0202 (2024), S0106 (2025) composition optimisation of CPP-GMR electrodes.

## 3. Problem -> evidence -> gap -> implication
Problem: CPP-GMR/STO electrodes need high bulk spin asymmetry at low resistivity and, for STOs, low damping; front A has low rho (4-10) and P 0.99-0.996, front B has the higher P (0.997) and a pseudogap (low DOS, a low-damping indicator) but 5x higher rho. Evidence: the two regimes are separated in composition only by the Al content on the Fe sublattice (Co50 fixed); 056 (Al5) vs 149 (Al25) bracket a x35 drop of minority conduction. Gap: whether the B2 minority pseudogap appears gradually (useful intermediate compositions with P >= 0.99 at rho of about 10-15) or only near the Heusler stoichiometry (intermediate compositions combine FeCo-like minority states with Al alloy scattering - the worst of both). Implication: compute B2 Co50Fe37.5Al12.5 (B sublattice Fe0.75Al0.25), the midpoint of the bridge.

## 4. Conflicting / negative evidence
- 056 vs 028 (Al5): the Co/Fe ratio alone changes P from 0.966 to 0.991 - the FeCo-side behaviour is electron-count sensitive, so a midpoint can land on either side.
- T113/T114: B2 filtering needs a large localized minority DOS and E_F inside the pseudogap; at 31.5 e/4 atoms the electron count is far above the 29-e Heusler count, so E_F may sit in the minority d band rather than in the gap.

## 5. Coverage
Searches Q837-Q838 (decision 253): no B2 Co-Fe-Al study at intermediate Al (10-20%) found; (Co50Fe50)1-xAlx composition series not found in 2024-2025 literature within scope. New source S0348; leads U0200. AkaiKKR CPA evaluates P_sigma, rho, Tc and DOS (damping only by DOS proxy, labelled inference).


## Addendum (2026-10-08T18:45:22 UTC, after material 253) - T120: the pseudogap forms between 5 and 12.5% Al
- 253 B2 Co50Fe37.5Al12.5 at 5.40 (vertex 5.395): minority DOS at E_F 5.3 (pseudogap minimum 3.9 at -0.01 Ry), sigma_up 2.64, sigma_dn 0.0079, P_sigma 0.994 (cnd 60 identical), rho 16.4 (fails 16 by 2.6%), Tc_tc 1516 K. Partially supported (2/3); H-early-gap supported. Bridge Al 5 / 12.5 / 25%: P 0.966 / 0.994 / 0.997, rho 9.3 / 16.4 / 26.5, Tc 1729 / 1516 / 1059 K - the midpoint is the knee of the Al route, but 185 (Cu/Zn, 0.9964 / 4.8 / 1754 K) dominates it. Bridge closed per stopping rule. Open: combining a small Al pseudogap contribution with Cu/Zn filtering on the FeCo side.

## Re-entry addendum (2026-10-08T19:09:58 UTC, before material 254) - order fragility of the Cu/Zn filter
- Internal run 185/run_005 (S = 0.8): P_sigma 0.9964 -> 0.9822, sigma_dn x4.4, rho 4.8 -> 5.5, Tc 1754 -> 1734 K; ordering energy E(S=0.8) - E(S=1) = 1.68 mRy/atom. A2 analogues (183: 0.924; 202: 0.902) confirm that FeCo-type filtering requires B2 order. New S0349 (Fujiwara et al. 2006, MRS Proc. 980; abstract): in B2 CoFe1-xAlx Co-type disorder proceeds at x = 0.30 but not at x = 0.70 - Al stabilizes the Co sublattice. S0247 (Duan et al. 2026, MetalMat perspective; re-used): robust, reproducible electrodes are the bottleneck. Gap: can a small Al addition make the Cu/Zn filter order-robust? Implication: B2 Co50Fe40Al5Cu2.5Zn2.5 with a registered S = 0.8 internal run. Searches Q840-Q843.

## Addendum (2026-10-08T20:00:33 UTC, after material 254) - T121: Al does not make the Cu/Zn filter order-robust
- 254 B2 Co50Fe40Al5Cu2.5Zn2.5 at 5.40 (vertex 5.390): S = 1 P_sigma 0.984, rho 10.65, Tc 1604 K (sigma_up 4.05, sigma_dn 0.032 vs 185 8.99 / 0.016); S = 0.8 (internal run) P 0.965, rho 11.2; ordering energy 1.94 mRy/atom (185: 1.68). Not supported (1/4). Al halves the majority and doubles the minority conductivity and raises the order-induced loss (1.9 vs 1.4 points). The FeCo-type front needs processing control of B2 order; it is now characterised (composition, order, Al co-doping) - leave it.

## Re-entry addendum (2026-10-08T20:05:04 UTC, before material 255) - structural transfer B2 -> A1 (fcc) of the sp-impurity filter
- Re-checked: the filtering mechanism of the low-rho front (minority d channel scattered by sp/noble impurities, majority sp channel weakly) is not specific to B2 order in principle; the B2 order dependence (185 run_005, T121) suggests testing a structure without long-range order. Local fcc evidence: 232 Co90Fe10 (P 0.449 / rho 3.4), 026 Co80Fe15Al5 (0.623 / 8.2: sigma_dn /3.6, sigma_up /2.2), 233 Co85Fe10Mn5 (0.204). External: S0350 (Bass 2016 CPP-MR review; abstract) - bulk asymmetries of F-alloys are device-relevant and poorly known; U0201 (Campbell-Fert dilute-alloy asymmetries, unverified). Gap: Zn in fcc CoFe untested. Implication: fcc Co85Fe10Zn5 (structural family change A1; this addendum serves as the refresh for the change). Searches Q844-Q847.

## Addendum (2026-10-08T20:18:19 UTC, after material 255) - T122: Zn is a selective minority filter in random fcc CoFe
- 255 fcc Co85Fe10Zn5 at 6.71 (vertex 6.717): sigma_up 7.34 (232: 9.36), sigma_dn 1.21 (232: 3.56), P_sigma 0.716 (232: 0.449; 026 Al5: 0.623), rho 5.09, Tc_tc 1427 K. Supported (3/3). New fcc Pareto point; no long-range order needed. Local follow-ups: Zn dose, Fe content, Cu+Zn.

## Addendum (2026-10-08T20:34:39 UTC, after material 256) - T123: the fcc Zn filter saturates above 5%
- 256 fcc Co80Fe10Zn10 at 6.73 (vertex 6.732): sigma_up 4.89, sigma_dn 0.761 (255: 7.34 / 1.21), P_sigma 0.731, rho 7.69, Tc_tc 1317 K. Partially supported (2/3); H-saturation (incremental loss ratio 1.06). Dose series Zn 0/5/10%: P 0.449/0.716/0.731, rho 3.4/5.1/7.7, Tc 1494/1427/1317 K. Minority DOS at E_F stays about 14 states/Ry - the host minority d DOS caps fcc filtering; 5% Zn is the optimum.

## Addendum (2026-10-08T20:52:22 UTC, after material 257) - T124: the Zn filter is host-selective
- 257 fcc (NiCoFe)95Zn5 at 6.74 (vertex 6.755): sigma_up 6.22 (141: 8.86), sigma_dn 0.477 (141: 0.596), P_sigma 0.857 (141: 0.874), rho 6.49, Tc_tc 1160 K. Partially supported (2/3); H-host-saturated (loss ratio 0.88). Zn raises P only in hosts with a weakly scattered minority channel (Co90Fe10); in strongly d-disordered NiCoFe it mainly scatters the majority channel. fcc filter line closed: 255 = useful Zn-alloyed fcc layer, 141/148/212 = better undoped fcc hosts.

## Re-entry addendum (2026-10-08T21:31:08 UTC, before material 258) - order checks of the L21 front; return to bcc A2 filters
- Internal run 133/run_005 (L21 Co2MnSi, 10% Co/Mn exchange): P_sigma 0.99994 -> 0.9875, rho 6.2 -> 47.3 (x7.6), M 4.69 (below SP), Tc 908 -> 883 K. Existing 001/run_090 (Co2Mn0.5Fe0.5Si, 5% Co/Y exchange): P 0.992 -> 0.992, rho 8.6 -> 17.1 (x2.0); records give x3.8 for Fe10 (010) and x1.0-2.2 for Fe70 (075): Fe on Y mitigates the antisite penalty. Both fronts (B2 Cu/Zn filter: P loss; L21 Co2MnSi: rho gain) are order-sensitive. Re-checked bcc A2 filters (order-insensitive): 144 Ni5 0.919/3.8, 183 Cu5 0.924/4.6, 202 Zn6 0.902/7.3, 201 Fe70Co27Zn3 0.868/5.8. Registry S0288 (Barwal 2023, CoxFe1-x gradient CPP-GMR) re-used. Implication: Ni dose in A2 CoFe (Co50Fe40Ni10). Search Q851.

## Addendum (2026-10-08T21:42:42 UTC, after material 258) - T125: Ni improves P and rho together in disordered bcc CoFe
- 258 A2 Co50Fe40Ni10 at 5.38 (vertex 5.371): sigma_up 11.53 (144 Ni5: 10.99), sigma_dn 0.439 (0.464), P_sigma 0.9267 (0.919), rho 3.63 (3.80), Tc_tc 1634 K (1718). Partially supported (2/3; P short of 0.93 by 0.003). Ni fills the majority d band and speeds majority conduction; new order-insensitive (A2) Pareto point in P and rho.