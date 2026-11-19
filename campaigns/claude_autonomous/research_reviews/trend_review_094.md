# trend_review_094 - Does Y/Z (B2) disorder raise Kubo spin polarization in non-half-metallic Co2YZ hosts? Test on Co2FeSi (2026-10-08 UTC)

Trigger (Section 6.1): physical-mechanism change (from closed-shell solutes in B2 Co-Fe, closed by T109 at 242, to sublattice disorder in Co2YZ Heuslers) and a campaign-wide pattern that challenges the usual "order improves polarization" interpretation.

## 1. Campaign evidence re-checked (same method, L21 vs B2 pairs at fixed composition)
| composition | L21 P_sigma / rho | B2 P_sigma / rho | L21 Kubo half-metal? |
|---|---|---|---|
| Co2FeAl (150/149) | 0.976 / 5.2 | 0.9972 / 26.5 | no (minority DOS 6.1) |
| Co2FeGa0.5Ge0.5 (042/139) | 0.968 / 9.5 | 0.9952 / 38.3 | no (9.4) |
| Co2FeAl0.5Si0.5 (064/151) | 0.957 / 10.6 | 0.9925 / 40.3 | no (10.5) |
| Co2MnAl (237/153) | 0.633 / 25.5 | 0.70 / 88 | no (4.6) |
| Co2Cr0.6Fe0.4Al (231/094) | 0.906 / 115 | 0.988 / 124 | no |
| Co2Mn0.9Fe0.1Si (010/095) | 0.99983 / 7.3 | 0.9975 / 60.8 | yes |
| Co2Mn0.6Fe0.4Si (134/138) | 0.9940 / 8.9 | 0.9924 / 57.9 | nearly |
Also: 170 Co2FeSi - fully ordered L21 control 0.950 (minority DOS high), DO3-type Co/Fe swap 0.9924 (sigma_dn 0.236 -> 0.025). Pattern (empirical, campaign-internal): Y/Z or Y/X disorder raises P_sigma when the L21 parent has minority states at E_F, by scattering the low-velocity minority states more strongly than the majority sp-d carriers, at a large rho cost (x4-8); it lowers P_sigma when the parent is already a Kubo half-metal. The 30-electron Fe host Co2FeSi in B2 (Fe/Si swap) has not been computed - it is the largest-moment, highest-Tc Heusler (S0007: 6 muB, 1100 K) and its PBE E_F lies in the minority conduction band (170), the regime farthest from the gap.

## 2. External evidence
- S0007 Wurmehl 2006 (APL 88, 032503): Co2FeSi Tc 1100 K, 6 muB/f.u.; half-metallicity requires correlation (LDA+U).
- S0009 Zhou 2025 (STAM; full text): Co2FeSi film ANE vs theory; the experiment-theory comparison is used to estimate the on-site Coulomb U at the Co site - recent evidence that the Co2FeSi electronic structure near E_F depends on correlation treatment (PBE vs +U).
- S0240 Makinistian 2012 (arXiv): experimental + ab initio on Co2FeSi half-metallicity.
- S0272 Biswas 2021 (ACS AEM, record): effect of disorder and strain on Co2FeSi spin polarization (content not read).
- U0194 (search summary, amrita.edu record inaccessible): DFT on B2-disordered Co2FeSi - half-metallicity lost at moderate B2 disorder by new minority states at E_F, retained at low/high disorder (in a calculation where ordered L21 Co2FeSi is half-metallic; method not read) - conflicting evidence for the campaign pattern.
- S0119 Inomata 2006 and Q807 summary: TMR of CFSA MTJs higher for L21 than B2 - device evidence that B2 is worse for tunnelling (interface/tunnelling P, not bulk Kubo P).
- S0270 Nedelkoski 2026 (AIP Adv.): Co2FeSixAl1-x/Ge interfaces - recent interest in the Fe-host family for spin injection.
Primary: S0007, S0009, S0240, S0119, S0270 (independent); recent: S0009 (2025), S0270 (2026).

## 3. Problem -> evidence -> gap -> implication
Problem: films of Fe-host Heuslers are frequently B2; the device consequence depends on whether B2 disorder destroys or filters bulk spin transport. Evidence: campaign pattern (table) vs conflicting DFT/TMR reports (U0194, S0119). Gap: B2 Co2FeSi (30 e, E_F in minority band) untested. Implication: compute B2 Co2FeSi; P_sigma >= 0.995 would confirm disorder filtering in the extreme regime (Pareto-relevant: Tc about 1100 K), P_sigma < 0.9924 would limit the pattern to near-gap hosts.

## 4. Coverage
Searches Q805-Q807. No new source (U0194 unverified). Re-used S0007, S0009, S0240, S0272, S0119, S0270.

## Addendum (2026-10-08T11:05:26 UTC, after material 243) - T110: B2 filtering is restricted to near-gap hosts
- 243 B2 Co2FeSi at 5.36 (vertex 5.341): M 5.38 muB/f.u., minority DOS at E_F 13.8 (E_F on the lower flank of a minority peak; pseudogap 0.01-0.04 Ry below), sigma_up 0.88 (170 DO3-swap 6.61), sigma_dn 0.035 (0.025), P_sigma 0.924, rho 47.4, Tc_tc 1052 K. Not supported (1/3). Fe/Si (Y/Z) disorder destroys majority conduction in the 30-e host, whereas Co/Fe (Y/X) disorder in 170 was benign; the filtering pattern holds only for 29-29.75 e hosts (Co2FeAl, CFGG, CFAS).


## Re-entry addendum (2026-10-08T12:15:14 UTC, before material 246) - near-gap Mn host
- Re-checked after the spacer excursion (trend_review_095, T111/T112): the B2 filtering rule is still classified only for Fe hosts (near-gap: supported; 30-e: refuted, T110) and the hole-doped Co2MnAl (153). New evidence: S0345 Ravel 2002 (APL 81, 2812; abstract) - Co2MnGe/Si films show P 50-60% with Co/Mn site swapping measured by anomalous XRD; Q816 summary of S0018 - Mn-Ge swaps keep half-metallicity in supercell DFT. Gap: B2 (Mn/Ge) Co2MnGe transport, with the L21 parent 239 computed (P 0.968, minority DOS 2.27). Implication: compute B2 Co2MnGe (material 246). Searches Q815-Q817; new source S0345.


## Addendum (2026-10-08T12:43:14 UTC, after material 246) - T113: B2 filtering needs a large localized minority DOS
- 246 B2 Co2MnGe at 5.46 (vertex 5.476): M 5.02 muB/f.u.; sigma_up 7.39 -> 0.71 (/10.4), sigma_dn 0.120 -> 0.021 (/5.8) vs L21 239; P_sigma 0.943, rho 59.6, Tc_tc 576 K; L21 lower by 1.36 mRy/atom; DOS at E_F unparsed (diagnostic 10.3/1.4). Partially supported by count, decisive P criterion failed. Suppression-factor table: P rises only when minority suppression (x22-44 in Fe/Al-Ga hosts) exceeds majority loss (x4-5); fails for Co2FeSi (Fe/Si) and Co2MnGe (Mn/Ge). Rule classification complete.


## Addendum (2026-10-08T13:15:28 UTC, after material 247) - T114: B2 filtering also needs E_F inside the B2 minority pseudogap
- 247 B2 Co2FeGa at 5.43 (vertex 5.440): M 4.94 muB/f.u.; minority DOS at E_F 6.0 (149 Co2FeAl 3.4); sigma_up 1.79 (149: 1.64), sigma_dn 0.0282 (149: 0.0023); P_sigma 0.969, rho 23.9, Tc_tc 1019 K. T113 prediction failed: at 29 e with the larger Ga lattice E_F lies on the minority valence flank; CFGG (29.5 e) and Co2FeAl place it in the pseudogap. B2 rule line closed: tolerant = Co2FeAl, CFGG, CFAS; not tolerant = Co2FeSi, Co2FeGa, Co2MnGe.


## Addendum (2026-10-08T14:05:22 UTC, after material 248) - T115: B2 tolerance switches on between x = 1 and 0.75 in Co2Fe(GaxGe1-x)
- 248 B2 Co2FeGa0.75Ge0.25 at 5.44 (vertex 5.448): P_sigma 0.9958, rho 31.1 (cnd 60 identical), Tc_tc 1057 K; minority DOS 4.2, sigma_dn 0.0029 (247: 0.0282). Supported. Series x = 1/0.75/0.5: P 0.969/0.9958/0.9952, rho 23.9/31.1/38.3. x = 0.75 is the rho-optimal B2-tolerant Ga electrode; B2 Co2FeAl (0.9972/26.5) still dominates. B2 rule line complete (T110, T113-T115).



## Addendum (2026-10-08T15:38:05 UTC, after material 249) - T116: A2 (Co-mixing) disorder destroys the B2 filtering of Co2FeAl
- 249 A2 Co2FeAl at 5.40 (vertex 5.417): M 5.34 muB/f.u. (above Slater-Pauling 5.0); minority DOS at E_F 11.2 (B2 149: 3.4; L21 150: 6.1); sigma_up 1.10 (B2 1.64), sigma_dn 0.167 (B2 0.0023, x73); P_sigma 0.736, rho 34.3, Tc_tc 1136 K; A2 above B2 by 14.9 mRy/atom. Partially supported by count, decisive P failed. Co antisites (Co on Fe/Al sites) flood the minority pseudogap; B2 order is required for Fe-host electrodes; A2 films (on Si, S0346) lose bulk spin asymmetry. Co2FeAl order series L21/B2/A2 complete.