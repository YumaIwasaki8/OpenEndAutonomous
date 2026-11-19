# trend_review_055 - T46 closed (Z-site E_F pinning fails, 169); T47 opened: antisite-specific localisation of minority edge states in Co2FeSi-type Heuslers (2026-10-05)

Trigger (Section 6.1): a result that changes the mechanistic interpretation (170). The ten-material refresh (054) remains current; the next refresh is still due by 178.

Re-checked / unchanged:
- calibrations (f_rho 0.88-0.94; Tc factors);
- 4-site cnd 35 mesh effect: P_sigma below 0.001, rho below 2.5% (166/168/170);
- ordered-compound transport is diagnostic only.

## New evidence
- **169:** Z-site Al does not decouple DOS and transport polarization. The minority edge moves with E_F (non-rigid), and Z-site sp scatters the majority channel (sigma_up -28%). T46 is closed negative.
- **170 (Co2FeSi with 10% DO3-type Fe/Co exchange):** P_sigma 0.992, rho 6.55, Tc_tc 1114 K, P_DOS -0.22 (new Pareto point).
  - The ordered L21 control (5.22 mRy/cell lower) gives P_sigma 0.950 with sigma_dn 0.236 and P_DOS -0.53. This is consistent with S0256 (Huang 2015): high current polarization with negative P_DOS in ordered Co2FeSi.
  - So the disorder lowers sigma_dn by 90%.
  - The component DOS shows a narrow minority resonance on the Co antisite at the Fe(4a) site (27.5 states/Ry/atom at E_F). The Fe antisites on the Co sites carry little minority weight (2.1).

## Problem -> evidence -> gap -> implication

**Problem.** Which antisite species localises the minority conduction-band-edge states: Co on 4a (Co_Fe), or Fe on the Co sites (Fe_Co)?

**Evidence.**
- 168 had Fe_Co only (4c Fe0.25Co0.75, no Co_Fe) and gave sigma_dn 0.058.
- 170 had both and gave sigma_dn 0.024.
- Literature:
  - Co_Mn/Fe antisites are detrimental to half-metallicity and to TMR in Co2(Mn,Fe)Si films; Mn/Fe-rich compositions suppress them (S0023, abstract).
  - Co-sublattice disorder lowers DOS polarization (S0048).
  - Fe alloying changes the spectral function non-rigidly (S0177).

  All of these concern DOS/TMR, not bulk transport.

**Gap.** No study separates the effect of Co_Fe and Fe_Co antisites on spin-resolved bulk conductivity.

**Implication for 171.** Co-rich Co2.2Fe0.8Si with Co on 4a only (4a Fe0.8Co0.2; 4c, 4d pure Co).
- If Co_Fe is the key localiser: sigma_dn of about 0.03 or less, P_sigma >= 0.985.
- If both are needed: sigma_dn of about 0.1 or more.

Risk: the extra 0.2 e/f.u. pushes E_F deeper into the minority edge.

Device note: Co_Fe antisites are bad for TMR (S0023) but may help CPP-GMR bulk asymmetry. This is a materials-design tension worth testing (S0002 device need).

## Coverage
- Q520-Q522 (WebSearch, arXiv);
- registry reuse: S0023, S0177, S0048, S0256, S0007, S0002, S0009;
- no new source minted.
