# trend_review_068: Return to B2 Fe-Co for the solubility-feasible Zn line and resolution of the T63 dose threshold (2026-10-06 UTC)

**Trigger (Section 6.1):** a family change. The L21 Co2Mn1-xFexSi line closed at 196 (T64), and the search returns to B2 Fe-Co. A feasibility result also changes the ranking basis of the existing B2 front. The next ten-material refresh is due by 207.

## 1. What was re-checked and what changed
- **Co2Mn1-xFexSi (closed by T64).**
  - 196 (x = 0.2): cnd 45 P_sigma 0.99755 / rho 8.36 / Tc 1011 K.
  - The PBE/CPA conduction-edge onset is at x_c of about 0.15. P_sigma >= 0.999 together with Tc >= 1000 K is not reachable on this line.
  - Electron compensation with Al on Z raises rho (009: 10.3; 044: 16.2), so it does not rescue the line.
- **B2 Fe-Co closed-shell front (re-ranked by feasibility).**
  - Front points: 185 Cu2.5Zn2.5 (cnd 60: 0.9962 / 5.13 / 1754 K), 186 Cu3.75Zn1.25 (0.9935 / 4.43), 180 Cu5 (0.990 / 4.07 / 1760 K), 184 Zn5 (0.9953 / 5.83 / 1770 K).
  - **New evidence (S0287, Zhu et al. 2020, Materials & Design 188, 108437; OpenAlex abstract):** liquid-solid Fe/Zn diffusion couples at 700-1100 C measured the equilibrium compositions of the alpha-Fe and Gamma phases. Interdiffusion was extracted "across the whole solubility range" of alpha-Fe. So the bcc Fe(Zn) solid solution has a measurable, extended solubility range.
  - The commonly quoted maximum (about 42 at.% Zn in alpha-Fe) is a search summary only (U0144).
  - Cu, by contrast, has very limited bcc-Fe solubility (Cu-Fe miscibility gap). This is general metallurgical knowledge, not verified in this campaign; it is a limitation recorded, not a claim used.
  - **Implication:** among the closed-shell solutes, Zn is the feasibility-preferred one for bulk or annealed B2 Fe-Co.
- **T63 dose threshold (open).**
  - Zn-only: 2.5% gives cnd 60 P_sigma 0.9765 (195); 5% gives 0.9953 (184). The threshold lies between these doses.
  - The Zn-only line is the soluble one, so resolving the threshold matters for a feasible front point with higher M, Tc and lower rho than 184.
- **Device context.**
  - S0106 (2025, full text): CoFe/CFGG spin-injection layers.
  - S0041 (2024): CoFe/CFGG read-head electrodes.
  - S0288 (Barwal et al. 2023, STAM Methods; OpenAlex metadata): composition-gradient CoxFe1-x films used to measure the composition dependence of MR and STT. A search summary says the STT efficiency peaks in the same Co range as the MR ratio, attributed to the spin polarization of CoxFe1-x (U0145, unverified).
  - The spin polarization of the Fe-Co layer is therefore a direct device parameter. This is the quantity P_sigma screens.

## 2. Trend: research problem -> evidence -> gap -> implication
- **Problem.** Fe-Co layers in CPP-GMR/STT stacks need high spin-current polarization, low rho and high Tc, and must survive processing (S0106 interdiffusion).
- **Evidence.**
  - 184/195: Zn gives the cleanest minority channel at 5% but not at 2.5%.
  - S0287: Zn dissolves extensively in alpha-Fe.
- **Gap.** The Zn dose at which P_sigma first reaches 0.99 is unknown. That point would give the soluble-solute front point with the best rho, M and Tc.
- **Implication.** Compute B2 Co50Fe46.25Zn3.75 (A Co / B Fe0.925Zn0.075), with transport evaluated at cnd 60.

## 3. Negative or limiting evidence
- Zn volatility (boiling point 907 C) complicates melting routes. Thin-film sputtering or co-deposition avoids bulk melting, but this is unverified for this alloy.
- B2 order is required (183 A2 penalty).
- No Fe-Co-Zn bcc ternary data were found (Q626: only Zn-rich corner data).

## 4. Coverage
- **Searches:** Q625-Q628.
- **New sources:** S0287 (2020) and S0288 (2023).
- **Reused sources:** S0106 (2025), S0041 (2024), S0279, S0031.
- **Unverified:** U0144 and U0145.
- **Counts:** at least 5 independent primary studies; 3 recent.

## Addendum (2026-10-06 UTC, after material 197) - T63 refined: gradual Zn dose threshold
- 197 B2 Co50Fe46.25Zn3.75: cnd 60 P_sigma 0.98961, rho 5.25, Tc 1795 K, M 2.137. Partially supported; P_sigma misses 0.990 by 0.0004 (marginal).
- Zn-only line at 2.5 / 3.75 / 5%: sigma_dn 0.108 / 0.043 / 0.0176 (about 2.5x per 1.25% step); P_sigma 0.9765 / 0.9896 / 0.9953; rho 4.73 / 5.25 / 5.83. The threshold is gradual, with P_sigma >= 0.99 from about 3.8% Zn.
- Implication: the soluble-solute front is 184 / 197. The remaining ranking uncertainty is Zn site preference and B2 order (an internal run on 184).

## Addendum (2026-10-06 UTC, internal run 184/run_005) - T65: antisite fragility of the B2 minority dip
- 20% of Zn swapped onto the Co sublattice (with a Co antisite on the Fe sublattice), same composition and lattice: P_sigma 0.9953 -> 0.9832 (cnd 44); sigma_dn 0.0176 -> 0.063; minority DOS at E_F 5.94 -> 10.70; rho 5.79; Tc 1769 K.
- The swap costs +0.65 eV per Zn-Co exchange (CPA energy difference). Zn strongly prefers the Fe sublattice, but any antisite (cf. 182, Fe on the Co sublattice: 0.973) refills the minority dip.
- Implication: P_sigma >= 0.99 for the B2 closed-shell front requires near-complete B2 order. The final ranking must carry this as the main synthesis risk.
