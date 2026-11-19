# trend_review_053 - T44 closed (sublattice specificity confirmed in L12, 163); T45 opened: predictive use of the sublattice sp rule in the XA inverse Heusler Fe2CoSi (2026-10-05)

Trigger (Section 6.1): structure/family change (fcc L12 -> XA inverse Heusler) after T44 closure. The ten-material refresh (153-162) was done in trend_review_052; the next ten-material refresh is still due by 172.

Re-checked / unchanged:
- f_rho 0.88-0.94;
- Tc factors f(C1b) 1.35, f(L21) 0.92, f(Mn-B2) 0.48. No XA-specific Tc calibration exists in the campaign. Fe2CoSi experiment Tc 1038 K (S0051) is available as a possible future benchmark, but it is not applied here;
- ordered-compound transport is diagnostic only;
- the cnd 60 check is a B2 rule. For the 4-site fcc cell, cnd 35 was validated in 031 run_004.

## T44 result (163)

Al on the Fe corner of L12 Ni3Fe gave:
- P_sigma 0.81 -> 0.49;
- sigma_dn 1.16 -> 1.33;
- sigma_up 11.0 -> 3.9.

The minority E_F states sit on the Ni faces, so sp disorder on the corner only scatters the majority channel. Together with T43 this fixes the rule: sp disorder suppresses minority conduction only on the sublattice that carries the minority E_F states. In T43 the E_F shift and localisation occurred together, so their separate roles were not resolved.

## New diagnostic (log NOTE 2026-10-05T06:40Z; tools/compdos_ef.R)

Component minority DOS at E_F (states/Ry per component atom), from existing outputs:

| Material | Component | Minority DOS at E_F |
| --- | --- | --- |
| 161 (B2, Al on A) | Fe(A) | 3.21 |
| | Al | 0.13 |
| | Co(B) | 2.65 |
| | Fe(B) | 2.62 |
| 159 (no sp) | Co(A) | 7.49 |
| | Fe(A) | 5.98 |
| | Fe(B) | 5.67 |
| | Ni(B) | 26.7 |
| 039 (XA Fe2CoSi0.75Al0.25) | Fe(4a) | 3.71 |
| | Fe(4c) | 4.58 |
| | Co(4d) | 5.11 |
| | Si/Al(4b) | 0.41-0.46 |

In 039 the minority DOS of Fe(4c) and Co(4d) falls steeply across E_F (10.5 at -0.01 Ry, 1.5-2.3 at +0.01 Ry), so E_F lies on the upper edge of the minority valence band, just below a minority (pseudo)gap. 039 results: P_sigma 0.850, sigma_dn 0.244 a.u., rho 13.4 uOhm cm, M 1.18 muB/atom, Tc_tc 963 K. The Si/Al disorder there sits on the Z (4b) site, which carries almost no minority weight. Under the rule this explains why it did not localise the minority carriers.

## Research problem -> evidence -> gap -> implication

**Problem.** Can the rule be used predictively, and does localisation work without an E_F shift?

**Evidence.**
- Fe2CoSi is a near zero-gap minority-channel inverse Heusler, with flat minority bands touching E_F, a strong spin asymmetry of conductivity, 4.88 muB at 5 K and Tc 1038 K (S0051, abstract).
- Cr for Co keeps near half-metallicity (S0170).
- B-for-Si (Z-site sp) substitution raises Tc and keeps soft magnetism (S0254, preprint abstract).
- Fe2CoSi-based MTJs with high TMR are reported (S0253, Crossref record only).
- In Fe-Co-Al Heuslers, B2 (Fe-Co/Al) disorder lowers the moment (S0043, 2026).

**Gap.** No report of sp atoms on the Fe(4c) sublattice of Fe2CoSi, and no CPA transport study of sublattice-resolved sp disorder in XA, was found.

**Implication for 164.** XA Fe(4a) / Fe0.95Al0.05(4c) / Si(4b) / Co(4d).
- The design has the same valence electron count as 039 (28.75 e/f.u.), so the rigid-band E_F position is matched. Only the sublattice of the sp disorder changes (Z -> minority-carrying 4c).
- The rule predicts a sigma_dn drop well below 0.244 and P_sigma > 0.92.
- If sigma_dn stays near 0.24, then the T43 effect needs the E_F shift into a minority valley, and localisation alone is insufficient.

Recent coverage: S0043 (2026). No 2024-2026 Fe2CoSi transport work was verified, and the Fe2CoAl1-xSix 2023 DFT paper is publisher-blocked (U0123).

## Coverage
- WebSearch (Q490-Q492, Q495);
- Crossref (Q493, Q494);
- ScienceDirect HTTP 403;
- re-used S0051, S0170, S0043, S0247;
- new S0253 (database_record), S0254 (abstract_only via the Crossref-served preprint abstract).
