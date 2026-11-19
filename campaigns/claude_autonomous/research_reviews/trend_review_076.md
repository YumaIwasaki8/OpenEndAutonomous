# trend_review_076: Return to spintronic half-metals after closing the fcc thermal/magnetocaloric/Invar threads; off-stoichiometric Co2(Mn,Fe)Si electrodes (2026-10-07 UTC)

**Trigger (Section 6.1):** a family and application change. The Invar thread (075; materials 212-214) closed, and the campaign returns to spintronic half-metal electrodes.

## 1. What was re-checked and what is unchanged
- **Closed threads**
  - fcc magnetocaloric HEAs (074; 207-211): one-dimensional M-Tc trade-off; Mn reference unstable.
  - Invar (075; 212-214): absolute proxies unreliable; only dopant differences of about +30 K were resolvable (Cu5 matches Pt2Pd2).
  - Neither yields a final-ranking candidate on the spec's core objectives (P_sigma, Tc, rho).
- **Pareto set re-checked (summary.csv)**
  - Co2MnSi-type L21 at P_sigma 1.000:
    - 133 Co2MnSi: Tc_tc 908 K, rho 6.3 uOhm cm.
    - 010 Co2Mn0.9Fe0.1Si: 959 K, 7.3 uOhm cm.
    - 196 Co2Mn0.8Fe0.2Si: 0.998, 1011 K, 8.1 uOhm cm.
  - C1b NiMnSb 132: 1.000, 983 K, 6.1 uOhm cm.
  - B2 Fe-Co (184/185): P_sigma 0.995-0.996, about 1760 K, about 5 uOhm cm, but order-sensitive (T70).
  - Unchanged: the strongest validated candidates are Co2(Mn,Fe)Si and NiMnSb.
- **Device-side re-check (unchanged)**
  - S0023 (2016, PRB 93, 134403): off-stoichiometric Co2(Mn,Fe)Si electrodes give record TMR. Mn-rich, lightly Fe-doped Co2Mn1.24Fe0.16Si0.84 MTJs show 2610% at 4.2 K and 429% at 290 K (search summaries).
  - Suppressing Co antisites at Mn/Fe sites is critical (summary).
  - The bottleneck remains the room-temperature degradation of TMR (2026 J. Phys. D review, summary only).
- **Campaign gap.** The exact record electrode composition has not been computed. 086 (Co0.48Mn0.27Si0.25) was Mn-rich without Fe and without Si deficiency.

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Keep half-metallicity robust against off-stoichiometry and antisites in a real electrode composition.
- **Evidence.** Mn-rich/Si-deficient Co2(Mn,Fe)Si suppresses harmful Co_Mn antisites and gives record TMR (S0023).
- **Gap.** No KKR-CPA assessment exists of the full off-stoichiometric defect set: Mn_Si, Mn_Co implied by atomic fractions, and Fe_Mn.
- **Implication.** Compute Co2Mn1.24Fe0.16Si0.84 with an atomic-fraction-conserving defect model on the L21 4-site cell. Test P_sigma, Tc and rho against 133/196/086.

## 3. Limitations
- Defect assignment is a model: the exact site distribution in films is unknown.
- TMR is an interface property and is not computed.
- Experimental values are known from summaries only.

## 4. Coverage
- **Searches:** Q684-Q685.
- **Reused sources:** S0023 (2016), S0005 (Balke 2006, Co2Mn1-xFexSi), S0095 (2025, off-stoichiometric Heusler damping and half-metallicity), S0224 (2022).
- **New sources:** none.
- **Recent (24 months):** S0095 (2025) and the 2026 J. Phys. D review (summary).

## Addendum (2026-10-07 UTC, after material 215) - T82: record-electrode defect set preserves P_sigma but costs rho
- 215 L21 Co2Mn1.24Fe0.16Si0.84 (Mn_Si 20.8% parallel, Mn_Co 5.7% antiparallel, Fe_Y): P_sigma 0.987, M 5.51/cell (SP 5.55), Tc_tc 900 K, rho 76.2 (12x Co2MnSi). Minority E_F states from Fe_Y, not Mn_Co. Not supported by frozen predicates (Tc short by 0.05 K; moment window mis-derived, correction recorded).
- 133/196 remain the bulk Pareto points. Next: Co-full variant to separate Mn_Si vs Mn_Co scattering, or a new low-rho route.

## Addendum (2026-10-07 UTC, after material 216) - T83: Mn_Co dominates the extra resistivity; Mn_Si limits Tc
- 216 L21 Co-full Co2Mn1.07Fe0.16Si0.77 (Mn_Si 23%): P_sigma 0.996, rho 31.9 (215: 76.2), Tc_tc 919 K, M = SP. Partially supported (Tc < 950).
- Mn_Co about 7.8 uOhm cm per at% on X vs Mn_Si about 1 per at% on Z; Tc 900-920 K for Mn-rich/Si-deficient vs 1011 K for stoichiometric 196. 196 remains the bulk Pareto point. Next: leave off-stoichiometry; new low-rho/high-Tc route or ranking robustness checks.
