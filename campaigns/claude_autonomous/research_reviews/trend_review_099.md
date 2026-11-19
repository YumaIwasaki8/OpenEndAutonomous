# trend_review_099 - Ten-material refresh (materials 260-269): from screening to design rules for the B2 FeCo filter electrodes, and the Tc calibration of the final ranking (2026-10-09 UTC)

Trigger (Section 6.1): ten-material refresh (previous full refresh trend_review_098 at decision 259/260) and a change of research question - the B2 FeCo-X filter line moved from screening to mechanism, order, composition and calibration, and is now closed.

## 1. What was re-checked across 260-269 and what changed
| ID | Material | Key result (P_sigma / rho uOhm cm / Tc_tc K) | Rule |
|---|---|---|---|
| 260 | A2 Co50Fe50 (binary) | 0.897 / 3.99 / 1806 | T127: binary maximum near Co50 (as measured, S0233); Ni gain +0.02-0.03 from this baseline |
| 261 | A2 Co50Fe40Ni5Cu5 | 0.929 / 4.44 / 1631 | T128: majority factors multiply, minority factors saturate; A2 capped at about 0.93 |
| 262 | B2 Co50Fe50, S = 0.8 | 0.948 / 4.50 / 1831 | T129: partial order gives most of the gain; Cu/Zn still add +0.034 at S = 0.8 |
| 263 | L21 Co2(Fe0.9Zn0.1)(Ga0.2Ge0.8) | 0.987 / 9.83 / 1072 | T130: Zn worse than Cu on the Heusler Y site |
| 264 | B2 Co50Fe45Ga5 | 0.969 / 10.08 / 1730 | T131: three sp electrons overshoot the minority valley |
| 265 | B2 Co50Fe45Mg5 | 0.993 / 8.23 / 1778 | T132: sp count sets the filter, the d10 core sets the majority cost |
| 266 | B2 Co47.5Fe47.5Zn5 | 0.9946 / 6.35 / 1762 | T133: Zn filter tolerant to 2.5 at.% Fe excess |
| 267 | B2 Co52.5Fe42.5Zn5 | 0.982 / 5.77 / 1744 | T134: Co-rich side critical; window asymmetric (about 20x) |
| 268 | B2 Co40Fe55Zn5 | 0.967 / 6.63 / 1756 | T135: valley pinned to total count; iso-count map (Cu/Zn at Co50, Al/Ga at Co45) |
| 269 | bcc Fe | Tc_tc 1024 vs about 1043 K | T136: Fe-family Tc needs no downward scaling |

Internal runs in the block: 190 run_004_swap10 (L21 Co2(Fe0.9Cu0.1)(Ga0.1Ge0.9), 10% Fe/Co swap): P 0.9765, rho 7.84, Tc 978 K (ordered 0.9916 / 6.74 / 1051 K) - the Cu-tuned Heusler optimum is order-sensitive, unlike the uncompensated Co2FeSi/Ge hosts (170/173) where antisites help.

Unchanged: the electrode front - B2 Co50Fe45Cu2.5Zn2.5 (185), B2 Co50Fe45Zn5 (184), B2 Co50Fe45Cu5 (180), L21 Co2FeSi/Ge with antisites (170/172/173), L21 Co2(Mn,Fe)Si (010/196), C1b NiMnSb-Sn/Si (061/228), order-insensitive A2 Co50Fe40Ni10 (258). Changed: the B2 front now has a mechanistic design rule and quantified tolerances - (i) solute sp count <= 2 at Co50 (T131/T132), d10 core for low majority cost (Cu lowest rho, Zn best P); (ii) the minority valley is pinned to the total electron count, giving a composition window of Co 47.5-50 at.% for Zn (T133-T135); (iii) partial order S = 0.8 keeps about 60% of the solute gain (T129); (iv) the Tc axis is calibrated across families (T136 with 105/132/133).

## 2. External evidence (re-checked and new)
- S0042 Kota et al. 2009 (JAP 105, 07B716; abstract; Fe50Co50 per search summary of the full text): KKR-CPA Kubo P_sigma 86% vs P_DOS -73% for Fe-Co, s-electron conduction scattered by minority d states - reproduced by 260 (0.897 / -0.57) and the mechanism behind the valley-position rule.
- S0331 Ahn et al. 2010 and S0233 Shiokawa 2015 (abstracts): CoFe bulk asymmetry beta about 0.88, maximum near Co50Fe50 - reproduced by the 259/260/200 binary curve.
- S0359 Pajda et al. 2001 (PRB 64, 174402; abstract, new): MFA vs RPA Curie temperatures of Fe/Co/Ni (RPA closer to experiment); S0360 Kakehashi & Patoary 2011 (JPSJ 80, 034706; abstract, new): experimental Fe Tc about 1043 K compared with a DCPA overestimate. The campaign's tc-mode value for Fe (1024 K) is close to experiment, possibly through error cancellation with the PBE moment.
- S0358 Egorov et al. 2023 (Phys. Rev. Materials 7, 044403; abstract, new): DFT-fitted magnetic BOP for Fe-Co reproduces point defects and the magnetic stabilisation of B2 - context for the antisite tolerance tests.
- S0355 Zhou et al. 2002 and S0356 Ma et al. 1993 (abstracts, new): bcc Fe-Zn and Fe-Cu solid solutions are metastable (Fe-Zn decomposes into Fe + Fe4Zn9; Fe-Cu has a large positive mixing enthalpy) - the synthesis caveat of the 184/185 filters; S0357 Ikeda 2002 (record, new): Ga forms bcc-based phases with Fe, but Ga fails as a filter at Co50 (264).
- S0352 Fathoni et al. 2019 (APL Mater. 7, 111106; abstract, new): bcc Co50Fe50/metastable bcc-Cu spin valves with band matching - device-level evidence that Cu and bcc CoFe match in the majority channel (consistent with Cu's low majority cost, T132).
- Recent device/research needs: S0095 Bhat et al. 2025 (JAP 138, 043904; abstract): improved atomic order lowers Gilbert damping to 3.5e-4 and enhances half-metallicity in off-stoichiometric CFGG films - order control is an active experimental lever, consistent with the campaign's order sensitivity results; S0106 Barwal et al. 2025 (Sci. Rep. 16, 1948; record) and S0041 Taparia et al. 2024 (STAM; full text): CoFe/CFGG bilayer CPP-GMR electrodes give the highest reported outputs (6.5 mV), so the bulk asymmetry of the CoFe layer is device-relevant; S0247 Duan et al. 2026 (MetalMat; abstract): electrode polarization is interface-resolved, limiting bulk screening claims.
Primary research from independent groups: S0042, S0359, S0360, S0358, S0352, S0095, S0106 (seven). Recent (<= 24 months): S0095 (2025), S0106 (2025), S0247 (2026).

## 3. Problem -> evidence -> gap -> implication
Problem: the final ranking needs comparable, robust figures of merit; the B2 FeCo filters have the best P/rho/Tc combination but metastable solutes, while the Heusler and C1b fronts have calibrated Tc but higher rho. Evidence: the B2 filter is now understood (sp-count rule, valley pinned to total count) and its windows are quantified (order S >= 0.8 keeps P >= 0.98; Co 47.5-50 at.% keeps P >= 0.994); the Tc scale is calibrated (Fe 1.02, Co2MnSi 1.08, Ni2MnGa 1.02, NiMnSb 0.74). Gap: with 31 decisions left, the remaining open questions are (a) whether the valley/count rule has an analogue in the other fronts that could be exploited (e.g. a closed-shell, count-neutral solute in the Co2FeSi antisite host 170, whose order tolerance is favourable, unlike 190), (b) families never tested at all (none of the remaining application classes is computable with SOC-free 0 K CPA), and (c) the final audit. Implication: the next decisions should transfer the count rule to the order-tolerant L21 Co2FeSi/Ge antisite hosts (170/173) - a closed-shell, count-neutral Y-site solute that does not need Ga compensation - and keep remaining decisions on rule transfer and robustness rather than further B2 screening.

## 4. Conflicting / negative evidence
- The Zn advantage seen in B2 did not transfer to the L21 Y site (263), and the Cu-tuned L21 optimum (190) is order-sensitive - the rules are family-specific.
- The Fe Tc agreement (T136) may be fortuitous (S0359 shows that mean field generally overestimates), so the calibration should be quoted with a ~10% uncertainty.
- The B2 solutes (Cu, Zn) are metastable in bcc Fe (S0355, S0356); the soluble Ga is a poor filter (264).

## 5. Coverage
Searches Q852-Q881 (decisions 259-269) plus this refresh (Q882: 2025-2026 CPP-GMR read-head FeCo layers - S0041 re-confirmed, a 2025 theoretical (Co2FeSi/Ag)N multilayer read-sensor study seen only as a summary; Q883: 2025 B2 ordering/atomic order in Heusler electrodes - S0095 re-confirmed, CoFeCrAl B2 MTJ (arXiv 1905.04070), Co2FeSi order studies). New sources this block: S0351-S0360. Access failures: KIST, DOAJ, Caltech, ar5iv (certificate errors/403). AkaiKKR CPA can test count/valley rules and order/composition windows; it cannot address interfaces (S0247), finite-temperature scattering or phase stability.
