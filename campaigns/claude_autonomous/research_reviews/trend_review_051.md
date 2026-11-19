# trend_review_051 - T42 (Mn-based Co2 Heuslers, 153-157) closed; T43 opened: dilute B2 CoFe with combined Ni (majority short circuit) and sp-element (minority localisation) substitution on the Fe sublattice (2026-10-05)

Trigger (Section 6.1): family change. T42 is closed after 157, and the search returns to dilute B2 CoFe hosts (T40 lineage).
trend_review_050 remains the ten-material refresh (next due by 165). This review records what was re-checked, the T42 closure and the evidence for T43.

## T42 closure (153-157)

| Material | State | P_sigma | rho | Tc_tc | Lesson |
| --- | --- | --- | --- | --- | --- |
| 153 | B2 Co2MnAl (benchmark) | 0.70 | 88.5 | 323 (exp 677) | E_F below the gap; f(Mn-B2) = 0.48 |
| 154 | B2 Co2MnAl0.625Si0.375 | 0.9966 | 85.1 | 473 | E_F in the gap; rho high |
| 155 | B2 + Fe on B | 0.980 | 101 | 568 | Fe narrows the gap; rho grows with species count |
| 156 | L21 (Z Al/Si) | 0.897 | 19.2 | 649 | Order removes localisation |
| 157 | L21 (Y Mn/Fe) | 0.759 | 26.0 | 812 | E_F on the valence edge; disorder location secondary |

**Unifying rule (149-157):** disorder-protected bulk spin asymmetry requires E_F at or above the minority valley centre, on the conduction side. Disorder then localises the edge states. Disorder on the majority-carrying sublattice raises rho.

## Re-checked / unchanged
- f_rho 0.88-0.94; Tc factors f(C1b) 1.35, f(L21) 0.92, f(Mn-B2) 0.48.
- Dilute B2 CoFe front:
  - 028: B2 Co0.45Fe0.50Al0.05 (A Fe0.9Al0.1, B Co0.9Fe0.1), P_sigma 0.991, rho 9.8-10.1, M 2.10, Tc 1748 K;
  - 145: B2 Co0.50Fe0.45Ni0.05, Ni on the Fe sublattice, P_sigma 0.974-0.975, rho 3.9-4.0 (mesh-stable), M 2.13, Tc 1763 K;
  - 040: B2 Co0.35Fe0.60Al0.05, P_sigma 0.947, rho 11.1, M 2.12.
- In B2 CoFe, the two additives act on different channels:
  - Al (sp) on the Fe sublattice localises minority states (028: sigma_dn 0.019 a.u.) at a moderate majority cost;
  - Ni on the Fe sublattice adds a dispersive majority network ("majority short circuit", T40) and lowers rho.

  Their combination has not been calculated.

## Research problem -> evidence -> gap -> implication

**Problem.** CPP-GMR read heads and spin-torque devices need ferromagnetic layers with high bulk spin-scattering asymmetry beta. The figure of merit also involves resistivity: higher rho with high beta increases the active bulk-scattering contribution (S0249). MRAM/MTJ electrodes and spin-current sources instead favour low rho at high polarization.

**Evidence.**
- S0249 (Carey/Childress/Maat, US 7,826,182 B2, granted 2010, database record): (Co50Fe50)74Ge26 raises beta to about 0.77 vs crystalline CoFe and raises rho from about 10.6 (Co50Fe50) to 40-90 uOhm cm as Ge rises from 20 to 35 at.%. sp-element addition to CoFe increases both beta and rho, as the campaign's B2 Al/Si results found (028, 029).
- S0233 (Shiokawa 2015): beta is maximal near Co0.5Fe0.5.
- S0225 (Jin 2016): NiCoFe measured rho0 4.87 uOhm cm.
- S0041 (2024) and S0106 (2025): CPP-GMR/STT device work still relies on Heusler or CoFe-type layers.
- S0247 (2026): bulk polarization is only a screening proxy for junction polarization.

**Gap.** No calculation or measurement was found of dilute B2 CoFe carrying both a small Ni fraction and a small sp fraction on the Fe sublattice. In the T40/T41 picture, Al should localise minority carriers (raising P_sigma towards 0.99) while Ni keeps the majority channel short-circuited, so rho stays near 5-7 rather than 10.

**Implication for 158.** Calculate B2 Co0.50Fe0.425Ni0.05Al0.025 (A = Co; B = Fe0.85Ni0.10Al0.05), the 145 configuration-II host with half of the 028 Al content moved to the B sublattice. If P_sigma >= 0.985 with rho <= 7, it is a new front point between 028 and 145.

## Conflicting/negative
- S0249: for CPP-GMR, higher rho can be beneficial when beta stays high, so "low rho" is application-dependent. The campaign keeps rho as a reported trade-off, not a universal minimisation target.
- 029: Si costs twice as much majority conduction as Al.

Sources: S0249 (patent record, 2010), S0233, S0225, S0041 (2024), S0106 (2025), S0247 (2026), S0232, S0021, S0245. Coverage: 9 verified sources, 3 from 2024-2026. OpenAlex returned 429 (rate limit) for 3 queries; WebSearch and Crossref were used as alternatives.
