# trend_review_096 - Ten-material refresh (materials 240-249) and point-defect (antisite) control of B2 Fe-host electrodes (2026-10-08 UTC)

Trigger (Section 6.1): ten-material refresh (last full refresh trend_review_092 at 240) and a result that challenges the current interpretation (249: A2 Co2FeAl collapses to P_sigma 0.736, T116).

## 1. What was re-checked across 240-249 and what changed
| ID | Material | Key result | Rule |
|---|---|---|---|
| 240 | L21 Co2FeAl0.4Sn0.6 | P 0.968; no PBE gap | T107 |
| 241 | L21 Co1.8Mn1.2Si | P 0.9992, rho 85.9; Mn_Co costs ~8 uOhm cm/% | T108 |
| 242 | B2 Co50Fe42.5Cu2.5Zn5 | P 0.988; Cu/Zn optimum narrow | T109 |
| 243 | B2 Co2FeSi | P 0.924, rho 47 | T110 |
| 244/245 | B2/A2 Cu50Zn45Ga5 spacer | rho 4.05 / 8.18 | T111/T112 |
| 246 | B2 Co2MnGe | P 0.943 | T113 |
| 247 | B2 Co2FeGa | P 0.969; E_F on minority flank | T114 |
| 248 | B2 Co2FeGa0.75Ge0.25 | P 0.9958, rho 31.1, Tc 1057 K | T115 |
| 249 | A2 Co2FeAl | P 0.736, sigma_dn x73 vs B2 | T116 |
Unchanged: spin Pareto front - C1b 132/045/228/047, L21 133/010/196, B2 FeCo-based 180/185/184 (validated at cnd 60), B2 Co2FeAl 149 (cnd 60 check running in decision 250). Re-validated in this block: 133 (cnd 50) and 132 (cnd 60) - both stable. Changed: B2 filtering is now a complete rule set (T110, T113-T115) and has a disorder ceiling (T116): Y/Z (Fe/Al) disorder filters, full A2 mixing floods the minority channel.

## 2. External evidence (re-checked and new)
- S0346 Belmeguenai 2014 (JAP 115; arXiv abstract): Co2FeAl films stay A2 on Si and order to B2 on MgO - order is processing-controlled.
- S0258 Zhang et al. 2018 (Sci. Rep.; registry title: direct observation of high spin polarization in Co2FeAl thin films). Q827 search summary (not verified against the paper): a 20 nm B2 Co2FeAl film shows isotropic P about 60%, with lattice disorder blamed for the shortfall from half-metallicity.
- S0047 Gonzalez Szwacki & Majewski 2016 (JMMM 409, 62; arXiv 1212.1781 abstract re-read Q828): Si alloying pushes E_F into the minority gap and Si-rich compositions are more resistant to structural disorder - consistent with T114/T115 (E_F position controls disorder tolerance).
- S0018 Picozzi 2004: Co antisites produce minority in-gap states in Co2MnZ; S0179 (registry): Co_Mn antisites in Co2MnSi films.
- S0118 Miura 2004 (PRB 69, 144413; abstract, campaign records): KKR-CPA - Cr-Al (Y/Z) disorder does not significantly reduce the DOS polarization of Co2CrAl, whereas Co-Cr disorder does - the closest same-method precedent for T116 (Co-involving disorder is the destructive one).
- S0256 Huang 2015: current polarization of Co2FeAl is about 100% although DOS polarization is not (re-checked; consistent with 149/150).
- Q829/Q830 summaries: off-stoichiometry is "inevitable" in sputtered Co2YZ films (Co2FeSi films found Co2Fe(Si0.92Fe0.08)); CCFA MTJs close to stoichiometry show higher TMR; U0197 (PRB 93, 134403, off-stoichiometry/antisites, content not readable) unverified.
- Recent need: S0002/S0106 Barwal 2025 (CPP-GMR CFGG electrodes), S0202 Barwal 2024 (composition-gradient CPP-GMR, Mn-rich optimum).
Primary papers: S0346, S0258, S0047, S0018, S0118, S0202, S0106 (independent groups >= 4); recent (<= 24 months): S0106 (2025), S0202 (2024).

## 3. Problem -> evidence -> gap -> implication
Problem: sputtered Co2FeAl electrodes are B2 and inevitably off-stoichiometric (Q829), and measured P stays near 60% (S0258) despite the campaign's bulk B2 P_sigma 0.9972 (149). Evidence: 249 shows that adding Co onto the Fe/Al sublattice (A2) multiplies minority conduction x73; but A2 simultaneously puts Fe/Al on the Co sublattice, so T116 cannot yet attribute the collapse to Co antisites specifically. In Mn hosts, Mn_Co (T108, 241) keeps the gap while Co_Mn is the destructive defect (S0018/S0179). Gap: no same-method test isolates Co antisites on the B2 Fe/Al sublattice (Co-rich off-stoichiometry, the composition error that also adds electrons) from Fe on the Co sublattice (Co-poor). Implication: compute Co-rich B2 Co2.2Fe0.8Al (B sublattice Co0.1Fe0.4Al0.5). If P_sigma collapses (sigma_dn >> 0.0023), Co_B antisites are the destructive defect and Co-excess must be avoided in electrode targets; if B2 filtering survives, the A2 loss stems from Fe/Al on the Co sublattice and the Co-poor side becomes the critical test.

## 4. Conflicting / negative evidence
- 170: Co/Fe (DO3-type) swap in Co2FeSi was benign (P 0.950 -> 0.9924) - Co on the Fe sublattice is not always destructive.
- Extra Co adds 0.2 e/f.u.; T115 shows a modest electron addition can improve B2 filtering in the Ga host, so the Co-rich test confounds defect type and electron count (the two hypotheses predict opposite directions, which keeps the test discriminating).

## 5. Coverage
Searches Q827-Q830 (decision 250). No new verified source (RSC Adv 2023 Co2FeAl B2 spin-polarization paper returned 403; NYCU and Hokkaido repository pages certificate errors; U0197 recorded). Re-used S0346, S0258, S0047, S0018, S0179, S0118, S0256, S0106, S0202. AkaiKKR CPA can model the off-stoichiometric B2 directly (three-component CPA on the B sublattice); it cannot model short-range order or interfaces.


## Addendum (2026-10-08T16:31:22 UTC, after material 250) - T117: Co antisites on the B sublattice are a moderate defect
- 250 B2 Co2.2Fe0.8Al (B = Co0.10Fe0.40Al0.50) at 5.39 (vertex 5.392): M 4.72 muB/f.u. (SP 5.2, deficit 0.48), minority DOS at E_F 7.9 (149: 3.4), sigma_up 1.657 (unchanged), sigma_dn 0.0065 (x2.8), P_sigma 0.9922, rho 26.1, Tc_tc 1045 K. Partially supported (2/3); discriminator intermediate. Linear extrapolation of the Co_B effect explains only about a tenth of the A2 minority-conduction rise (inference) - Fe/Al on the Co sublattice (Co-poor side) is the next attribution test. 149 re-validated at cnd 60 (P 0.99722, rho 26.66).

## Re-entry addendum (2026-10-08T16:34:26 UTC, before material 251) - Fe on the Co sublattice
- Registry source S0280 (re-used; Mahat et al., arXiv 2509.20546, 2025; abstract): in (Co2-aFea)MnGe and related series the magnetisation follows Slater-Pauling and properties track the valence-electron count rather than the substitution scheme (single phase about 28.5-29.75 e) - a recent counter-hypothesis to defect-specific attribution. Lead U0198 (Chinese Phys. B 2010, summary only): Co-Fe disorder in Co2FeSi destroys half-metallicity at about 9%, Fe-Si tolerated to 25%. Gap: after T117 (Co_B moderate), the Fe-on-Co-sublattice component of the A2 collapse is untested. Implication: compute Co-poor B2 Co1.8Fe1.2Al (A = Co0.9Fe0.1) with M - M_SP as discriminator. Searches Q831-Q833.

## Addendum (2026-10-08T17:02:31 UTC, after material 251) - T118: asymmetric stoichiometry window of B2 Co2FeAl
- 251 B2 Co1.8Fe1.2Al (A = Co0.9Fe0.1) at 5.41 (vertex 5.393): M 4.76 muB/f.u. (SP 4.8), Fe(A) 1.41 muB, minority DOS at E_F 5.1, sigma_up 1.05 (149: 1.63), sigma_dn 0.0104 (x4.5), P_sigma 0.980, rho 41.2, Tc_tc 982 K. Not supported (0/3). Co-poor (Fe on Co sites) is far more harmful than Co-rich (250: P 0.9922, rho 26.1, Tc 1045 K) at symmetric electron shift: magnetization follows the electron count (S0280) but transport is defect-specific. Design rule: slight Co excess, never Co deficiency. Remaining A2 component: Al on the Co sublattice.

## Addendum (2026-10-08T17:53:52 UTC, after material 252) - T119: Al antisites pin E_F; the A2 collapse is collective
- 252 B2 Co1.9FeAl1.1 (A = Co0.95Al0.05) at 5.41 (vertex 5.412): M 4.81 muB/f.u. (SP 4.5, +0.31), minority DOS at E_F 4.3 (rigid-band estimate 10.5), sigma_up 1.22, sigma_dn 0.0037 (x1.6), P_sigma 0.9939 (cnd 60 identical), rho 35.5 (fails 35 by 1.4%), Tc_tc 1065 K. Partially supported (2/3); both mechanisms refuted for the minority channel. Per-defect series: Co_B mild, Fe_X worst, Al_X majority-only; none reproduces the A2 x73 minority flooding - A2 loss is a collective full-mixing effect. Co2FeAl defect line closed (stopping rule): leave the family at decision 253.