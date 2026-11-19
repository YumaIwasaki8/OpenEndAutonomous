# trend_review_060 - Family change back to the B2 Fe-Co(-Al) front: optimising the Fe_Co antisite level after the Heusler antisite line closed (2026-10-06)

## Trigger
The alloy family changes from L21 Co2Fe(Z,Z') (176/177, trend_review_059) back to B2 Fe-Co-Al (T43/T44, last reviewed in trend_review_051 for 158-161). The ten-material refresh covering 174-183 is still due by 184.

## Re-checked / unchanged
- The B2 sc 2-site protocol (go 10, dos 13, j/tc 10, cnd 44; mesh check cnd 60 when rho is within 10% of its threshold) is retained.
- f_rho 0.88-0.94.
- The 161 mesh check moved rho by -1.2%.
- The T43/T44 sublattice sp rule still holds: trivalent Al or Ga on the Fe-rich A site localises the minority conduction (162 Ga 0.9906 vs 161 Al 0.9911). Si on the same site behaves worse (029: 0.969 / 20.6, different arrangement).

## What 170-177 add to the B2 picture
The Heusler front was mapped to 0.993 / 6.7 uOhm cm / about 1085 K / 1.27 muB/atom:
- the antisite benefit needs E_F on a flat minority edge (exactly 30 e; 176);
- isovalent Z mixing is benign (177).

The same physics plausibly operates in B2 FeCo-Al. In 161:
- E_F sits at a local minority minimum just below a steep rise;
- sigma_dn is 0.022, and P_DOS is -0.16 while P_sigma is 0.991. This is the Kota-type contrast between DOS and conductivity polarization in FeCo (S0042: Fe50Co50 P_sigma +86% vs P_DOS -73%, with minority s electrons strongly scattered by minority d states).

The B2 front keeps far higher Tc (about 1780 K) and M (2.15 muB/atom), but at higher rho (8.7).

## Problem -> evidence -> gap -> implication

**Problem.** The B2 front's P_sigma depends on Fe_Co antisites on the Co-rich B sublattice. Campaign data at 10% Al on A:
- 056 (0% Fe_Co): 0.966 / 9.3;
- 028 (10% Fe_Co): 0.991 / 9.8;
- 040 (30% Fe_Co): 0.948 / 11.1.

The response is non-monotone, and the optimum is unlocated between 10% and 30%. Moving Fe onto B also raises Fe content toward the Slater-Pauling Ms maximum near Fe65-70Co30-35 that industry uses. S0044: Fe-Co with 27-49 mass% Co is B2 ordered, and Si/Al co-additions give soft magnetic, high-B performance.

**Evidence.**
- S0042 (Kota 2009, TB-LMTO-CPA-Kubo): residual rho of Fe-Co matches low-T experiment; conduction is dominated by s electrons, and minority s electrons are scattered by the minority d DOS.
- S0233 (Shiokawa 2015): the bulk scattering spin asymmetry of CoFe alloys governs nano-contact MR, so device output tracks bulk beta.
- S0249 (Carey 2010, US 7,826,182 B2): CoFeGe ferromagnetic layers in CPP sensors, i.e. sp additions raise CoFe beta at a rho cost.
- S0145 (Sakuraba 2026 review): vertical Heusler devices (CPP-GMR, STO) remain the main application. High-Ms bcc FeCo-X layers are the competing or complementary electrodes (patent-level snippet U0133: FeCo with Al/Si/Ge additions for STO layers).
- U0134 (unverified snippet): partially disordered B2 FeCo has more minority d states at E_F.

**Gap.** No calculation located the antisite optimum at fixed Al dose. Whether more Fe_Co (higher M) can keep P_sigma >= 0.985 is unknown.

**Implication for 178.** Bisect the 10-30% interval at 20% Fe_Co with the 161 Al dose (A Fe0.925Al0.075, B Co0.8Fe0.2; Co0.40Fe0.5625Al0.0375).
- If P_sigma stays >= 0.985 with M >= 2.18, the front shifts toward higher Ms.
- If it drops, the optimum is near 10%, and the B2 front is fully mapped.

## Coverage
- Q558-Q561 (WebSearch, arXiv, Crossref).
- Reused: S0042, S0145 (2026), S0233, S0044, S0249, S0251.
- Unverified: U0133, U0134.
- Recent coverage comes only from S0145 (2026, review). S0044 (Sato 2023) and S0251 (Ledwaba 2023) are just outside the 24-month window. No 2024-2026 primary study on FeCo antisite transport was located.

## Addendum (2026-10-06, after 178/179; used for the 180 decision)
**Results since the original review.**
- 178: the B2 Fe_Co optimum is about 10% (20% gives 0.981 with no M gain).
- 179: Fe enrichment of 30-e Co2FeSi via Fe_Si raises M and Tc but costs 39% of sigma_up (rho 10.7).

Both fronts are mapped in sp-chemistry, antisite and Fe-content directions.

**Unexplored lever on the B2 side: d10 impurities.** 145 (A Co / B Fe0.9Ni0.1) gives the lowest rho on the front (3.9) at P_sigma 0.974: Ni preserves the majority channel. Cu, with a full d shell and no minority d states at E_F, should preserve the majority Co/Fe-like sp-d channel at least as well, while acting as a much stronger minority scatterer in a host whose minority d states sit at E_F. This is a minority-selective impurity.

**Evidence.**
- S0274 (Isogami 2007, pssa 204, 4033; abstract): Cu dissolved in bcc Fe70Co30 layers keeps bcc and becomes spin polarized. The enhancement of spin-dependent scattering in CPP-GMR originates from the polarized Cu atoms embedded in Fe-Co.
- S0028 (Fert & Campbell 1976; abstract only, no numbers read): impurity-specific spin-band scattering in Fe- and Ni-based alloys.

**Implication for 180.** B2 Co0.50Fe0.45Cu0.05, the 145 analogue with Cu replacing Ni. Cu site preference is screened as in 145. The test is whether a d10 impurity can lift P_sigma toward 0.99 while keeping rho near the 145 level.

**Coverage.** Q567-Q570. New: S0274. Reused: S0028, S0251.
