# trend_review_086 - Family change: fcc CoFe electrode class -> C1b NiMnSb front; site-selectivity of hole doping (2026-10-08 UTC)

Trigger (Section 6.1): family change after T99/T100 closed the fcc electrode class (232-233). The C1b NiMnSb front holds the campaign's highest P_sigma at low rho (132 NiMnSb 0.99998/983 K/6.06; 045 Ni0.9Cu0.1MnSb 0.99997/880 K/8.4; 228 NiMnSb0.9Si0.1 0.99996/1053 K/10.6).

## 1. Re-check of the C1b front (campaign data, unchanged)
- Electron count controls Tc steeply (T37 / 131): hole doping raises Tc (Sn0.1 061: 1035 K; Si0.1 228: 1053 K; Co0.25 on Ni 063: 1020 K), electron doping lowers it (Cu0.1 on Ni 045: 880 K; Fe0.25 on Mn 131: 559 K).
- rho cost depends on the site and species: Cu on Ni +2.3 (045), Si/Sn on Sb +4.6 (228/061), Co0.25 on Ni +13 (063), Fe on Mn +1.3 (131, low contrast).
- Co on Ni widens the minority gap (+27% at 25% Co, 063) but 0.25 holes pushed E_F into the valence-band tail (P_DOS 0.71, P_sigma 0.997).
- Open: at equal hole count (0.1 h/f.u.), is the X-site (Co on Ni, d) or Z-site (Si/Sn on Sb, sp) route better for Tc per rho? 063's next-step guidance (smaller Co content) was never executed.
- Method rule unchanged: C1b E(a) has an empty-sphere bias (trend_review_082 CORRECTION); properties at Vegard-anchored lattices.

## 2. External evidence
- S0022 Sasioglu et al. 2005 (PRB 72, 184415; registry): in half-Heuslers NiMnSb/CoMnSb the dominant exchange is between nearest Mn atoms - so X-site substitution acts on Tc mainly through band filling, not through direct X-Mn coupling.
- S0060 Galanakis et al. 2008 (registry): CoMnSb and NiMnSb are both half-metallic semi-Heuslers.
- S0335 Sasioglu, Sandratskii, Bruno 2005 (JMMM 290-291, 385; arXiv abstract, new): increasing Ni content in Ni(1+x)MnSb lowers Tc, in agreement with experiment - X-site electron count sensitivity confirmed from the opposite side.
- Device context (re-used): NiMnSb films with tunable damping (S0059) and room-temperature SOT (S0325).
- Gap: no verified experimental Ni1-xCoxMnSb (half-Heusler) Tc/transport data within scope (Q769 returned full-Heusler Ni2-xCoxMnSb work only, not used); recent (24-month) primary NiMnSb alloy work not verified.

## 3. Problem -> evidence -> gap -> implication
Problem: raise NiMnSb Tc at minimal rho while keeping P_sigma > 0.9999. Evidence: hole doping raises Tc on both sites; X-site Co also widens the gap. Gap: site comparison at equal hole count. Implication: compute C1b Ni0.9Co0.1MnSb (21.9 e) at the anchored lattice and compare directly with 228 (Si0.1) and 061 (Sn0.1).

## 4. Coverage
Searches Q769-Q771 (WebSearch, arXiv abstracts). New source S0335. Re-used S0022, S0060, S0059, S0325.

## Addendum (2026-10-08T04:14:51 UTC, after material 234) - T101: NiMnSb trade-off is set by electron count, not dopant site/species
- 234 C1b Ni0.9Co0.1MnSb (anchored 11.149): M 3.90 (SP), gap 0.33 eV with E_F inside, P_sigma 0.99995, Tc_tc 1028 K, rho 10.69 (sigma_up 4.066). Equivalent to Si0.1 (228: 1053 K/10.64) and Sn0.1 (061: 1035 K/10.71). Not supported under the frozen rule (Tc 2 K short, rho inconclusive). The rho penalty per 0.1 h/f.u. is site- and species-independent, i.e. a band-filling effect; C1b front saturated, leave C1b.

## CORRECTION (2026-10-08T04:16:48 UTC, during Step 1 of material 235) - T101 interpretation narrowed
- Re-reading campaign evidence: isoelectronic 062 Ni0.9Cu0.1MnSb0.9Sn0.1 has rho 13.18 = 6.06 (132) + 2.34 (Cu, 045) + 4.65 (Sn, 061) + 0.1, i.e. dopant resistivities are additive (Matthiessen-like) even at unchanged electron count. Therefore the near-identical rho of Co0.1 (234), Si0.1 (228) and Sn0.1 (061) cannot be attributed to band filling alone; each 10% hole dopant contributes about 4.6 uOhm cm of impurity scattering, and the equality across X- and Z-site dopants is an empirical coincidence of comparable scattering strength. The corrected T101: in NiMnSb, Tc follows electron count (site-independent), while rho penalties are additive per dopant and similar (about 4.6 per 10% site occupancy) for Co(X), Si(Z) and Sn(Z), lower for Cu(X, 2.3). Practical conclusion unchanged (no site/species route beats the trade-off; C1b saturated). Original addendum retained above.
