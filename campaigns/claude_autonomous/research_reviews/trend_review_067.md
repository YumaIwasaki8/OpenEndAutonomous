# trend_review_067: Leaving the B2 Fe-Co closed-shell family, testing low-Ms Heusler routes, and returning to the Co2Mn1-xFexSi mid-gap front (2026-10-06 UTC)

**Trigger (Section 6.1):** a family change. B2 Fe-Co closed-shell solutes (180-188, 195) are closed by T63, so the search returns to L21 Co2YZ. The ten-material refresh is due by 204; this review resets that clock (next due by 206).

## 1. What was re-checked and what changed
- **B2 Fe-Co closed-shell family (closed).** 195 (Zn 2.5%) gave cnd 60 P_sigma 0.9765 / 4.73 / 1816 K. At 2.5% dose, all solutes (Cu, Cu/Zn, Zn) leave E_F on the minority edge, ranked by valence. About 5% is needed (T63). The front stays 180 / 186 / 185 / 184. The remaining work there is robustness for the final ranking (partial order), not discovery.
- **Low-Ms STT routes re-screened against campaign evidence and literature.**
  - **Co2(Mn,Ti)Si.** A DFT study of the Sn analogue exists: Wang & Zhu 2016, JALCOM 679, 74 (Crossref metadata only, S0286). Search-engine text states half-metallicity for all x with a Slater-Pauling moment and falling Tc; this is unverified (U0143). The campaign's own 130, L21 Co2(Ti0.5Mn0.5)Sn, gave P_sigma 0.81 and rho 112: the high-contrast Ti/Mn Y pair scatters strongly and E_F sits at the gap edge. Ti also removes electrons, which in Co2MnSi (E_F already low in the gap) pushes E_F toward the valence edge. **Rejected.**
  - **Mn2VZ ferrimagnets.** Low M, but the campaign already covers them: 101, L21 Mn2V(Al0.5Ga0.5), gave P_sigma -0.84 and rho 34; 110-112 Mn2VGa gave rho 49-82. Sources: S0045 (2025, DLM transport, negative polarization), S0128 (2024, Mn2VGa CPP-GMR), S0144 (2024). Re-checked: Weht & Pickett (PRB 60, 13006; arXiv abstract) find that GGA makes Mn2VAl a half-metallic ferrimagnet with the minority channel conducting. The film literature (search summaries) reports reduced Tc in L21-ordered films. Li et al. 2024 (J. Materiomics 10, 511; Crossref metadata) used Mn2V(Al0.96Si0.04) for thermoelectrics. No new transport question remains that the campaign has not answered. **Not pursued.**
  - **Co2(Cr,Fe)Al / CoFeCrAl.** Low M but low Tc: the OSTI record of L21 CoFeCrAl films gives Tc about 390 K, consistent with the campaign's 118 (478 K) and 094 (586 K, rho 124). **Not pursued.**
  - **Conclusion.** In method-reliable cubic Heuslers, low M implies low Tc and/or E_F near a gap edge (T62). The low-Ms STT target is set aside, with this limitation recorded.
- **The Co2Mn1-xFexSi front (re-examined with campaign data).** Campaign PBE/CPA L21 points:

  | ID | x (Fe) | P_sigma | rho | Tc (K) |
  | --- | --- | --- | --- | --- |
  | 133 | 0 | 0.99994 | 6.25 | 908 |
  | 010 | 0.1 | 0.99983 | 7.29 | 959 |
  | 134 | 0.4 | 0.9940 | 8.90 | 1076 |
  | 001 | 0.5 | 0.9923 | 8.59 | 1099 |
  | 075 | 0.7 | 0.9877 | 8.13 | 1120 |

  - Tc rises steadily with Fe, while P_sigma degrades by x = 0.4. The x = 0.2-0.3 window is uncomputed in pure-Si form; 005 is x = 0.25 with Ge0.5 (0.9972 / 8.98 / 991).
  - Literature: S0005 (Balke 2006, abstract) predicts E_F moving through the minority gap, with the most robust half-metallicity near x = 0.5 (LDA+U). The campaign's PBE/CPA data place the conduction-edge onset nearer x of about 0.3. This method-dependent difference is itself worth locating.

## 2. Trends: research problem -> evidence -> gap -> implication

### A. High-Tc half-metallic electrodes for CPP-GMR / MTJ
- **Problem.** Read heads and STT devices need high bulk spin polarization at room temperature, so high Tc, with low resistivity.
- **Evidence.**
  - S0278 (2026): Co2MnSi films carry a fully spin-polarized current.
  - S0006 (2025): composition-spread Co2MnSi films optimized by HAXPES.
  - S0106 (2025, full text): CFGG/CoFe STT-CPP-GMR devices.
  - S0284 (Wurmehl et al. 2007, APL 91, 052506; Crossref abstract): 55Mn NMR shows Mn and Fe distribute randomly on the Y site of L21 Co2Mn1-xFexSi. This supports the CPA model of the Y site.
  - S0285 (Law et al. 2024, JMMM 171884; arXiv abstract): Mn-rich interfacial layers form in Co2FexMn1-xSi films irrespective of the Fe/Mn ratio. This is an interface limitation, not a bulk one.
- **Gap.** No campaign point combines P_sigma >= 0.999 with Tc >= 1000 K and rho <= 8. The best are 010 (0.9998 / 959 K) and 134 (0.994 / 1076 K).
- **Implication.** Compute L21 Co2(Mn0.8Fe0.2)Si. It tests whether the half-metallic transport window extends to x = 0.2 with Tc of about 1000 K, and brackets the conduction-edge onset x_c in PBE/CPA.

### B. Negative or limiting evidence
- PBE places the Co2MnSi gap and E_F differently from LDA+U/GW (S0005). The x_c value is functional-dependent.
- Mean-field Tc_tc underestimates Co2MnSi (908 vs about 985 K measured); compare only within the campaign.
- Interface phases (S0285) and Co/Mn antisites can dominate devices regardless of bulk P_sigma.

## 3. Coverage and integrity
- **Searches:** Q619-Q624.
- **New sources:** S0284 (2007), S0285 (2024), S0286 (2016, metadata only).
- **Reused sources:** S0005, S0006 (2025), S0278 (2026), S0106 (2025), S0045 (2025), S0128 (2024), S0282 (2025).
- **Unverified leads:** U0142 (a Co2Mn1-xFexSi x = 0-0.4 arc-melting study, search summary) and U0143 (Co2Mn1-xTixSn claims).
- **Counts:** at least 6 independent primary studies; 5 recent (2024-2026).
- **Next refresh** due by 206, or earlier on a family change.

## Addendum (2026-10-06 UTC, after material 196) - T64: conduction-edge onset in Co2Mn1-xFexSi (PBE/CPA)
- 196 L21 Co2(Mn0.8Fe0.2)Si: cnd 45 P_sigma 0.99755, rho 8.36, Tc 1011 K, M 5.15 muB/f.u. Not supported (only Tc criterion met).
- Along x = 0 / 0.1 / 0.2 / 0.4 / 0.5 / 0.7: minority DOS at E_F 0.99 / 1.63 / 3.81 / 7.20 / 9.04 / 15.1; sigma_dn 0.00021 / 0.00051 / 0.0064 / 0.0147 / 0.0195 / 0.033; Tc 908 / 959 / 1011 / 1076 / 1099 / 1120 K.
- The conduction-edge onset is at x_c of about 0.15 in PBE/CPA, versus about 0.5 in LDA+U (S0005). P_sigma >= 0.999 together with Tc >= 1000 K is not reachable on this line.
- Implication: the family is mapped. Next options: a gap-widening or edge-raising mechanism, or robustness checks of the top candidates for the final ranking.
