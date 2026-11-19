# trend_review_100 - Refresh after materials 270-274 (brought forward): count rule transferred, defect-type rule for the B2 filters (T141), and the device-level gap between bulk P_sigma and CPP-GMR output (2026-10-09 UTC)

Trigger (Section 6.1): change of research question. Materials 270-274 and the internal runs on 172/184/266/273 closed both remaining open questions of the leading electrode families (count-rule transfer to the Heusler antisite host; order/defect tolerance of the B2 FeCo filters). The regular ten-material refresh would be due after 279; it is brought forward because the next decision must leave the B2 pair/defect line. This review replaces trend_review_099 for decisions from 275.

## 1. What was re-checked across 270-274 (and internal runs) and what changed
| ID | Material / run | Key result (P_sigma / rho uOhm cm / Tc_tc K) | Rule |
|---|---|---|---|
| 270 | L21 Co2(Fe0.95Cu0.05)(Si0.85Al0.15), 10% swap, 30 e | 0.9921 / 10.22 / 1098; sigma_dn 0.0168 | T137: minority filter follows the count; majority costs multiply |
| 271 | L21 Co2(Fe0.90Mn0.05Co0.05)Si, 10% swap, 30 e | 0.9922 / 7.79 / 1094 | T138: majority cost scales with solute mismatch (Mn/Co -18%, Cu/Al -36%, Si/Ge -3%) |
| 172 r005 | Co2.1Fe0.9Si at the 170 antisite level | 0.9916 / 6.51 (cnd 45) | Fe-on-Co antisites, not the +0.1 e, set 172's low rho |
| 272 | B2 Co47.5Fe47.5Cu2.5Al2.5 | 0.9915 / 7.16 / 1741 | T139: pair places the valley by its average count; depth does not average |
| 273 | B2 Co50Fe45Cu2.5Al2.5 | 0.9948 / 6.76 / 1749 (S = 0.8: 0.9745) | T140: full depth needs the count to centre the narrow dip; half-soluble near-front filter |
| 274 | B2 Co45Fe47.5Ni2.5Zn5 | 0.980 / 6.55 / 1711 | T141: Co_B and Ni_B carry a minority resonance at E_F (24-25 states/Ry/atom) that fills the valley; Fe_A benign |
| 184 r006 / 266 r004 | Zn5 filter at S = 0.8, Co50 vs Co47.5 | 0.9790 vs 0.9824 | Co-poor host only marginally more order-tolerant (+0.0034, below the registered +0.005) |

Unchanged: the electrode front - B2 Co50Fe45Cu2.5Zn2.5 (185: 0.9964 / 4.83), Co50Fe45Zn5 (184: 0.9953 / 5.81), Co47.5Fe47.5Zn5 (266), now joined by the half-soluble Co50Fe45Cu2.5Al2.5 (273); L21 Co2FeSi/Ge with antisites (170/177/173: about 0.992 / 6.5-6.7 / 1085-1114 K); C1b NiMnSb-Sn/Si (061/228, P about 1, rho 10-11, Tc x0.74). Changed: (i) the B2 filters are order-limited by a specific defect, Co on the Fe sublattice (T141), with every studied filter losing 0.012-0.022 in P_sigma at S = 0.8 (185 0.982, 266 0.982, 184 0.979, 273 0.975); (ii) the Heusler antisite route cannot be improved by count-neutral heterovalent additions (T137/T138), only isoelectronic ones are free; (iii) Ni is not a majority lever in B2 (unlike A2).

## 2. External evidence (re-checked and new)
- New: Du et al. 2015 (Appl. Phys. Lett. 107, 112405; Crossref abstract): fully epitaxial CFGG/AgZn/CFGG pseudo spin valves reach Delta-RA 21.5 mOhm um^2 and MR 59.6% at room temperature (200% at 10 K) - the spacer and the temperature dependence dominate device output.
- New: Wen et al. 2017 (Appl. Phys. Lett. 110, 102401; Crossref abstract): dual Ag-Mg spacer CPP-GMR nanojunctions give an intrinsic CPP-GMR ratio of 73% (Delta-RA 27 mOhm um^2) attributed to enhanced interfacial spin-asymmetry scattering.
- Re-checked: S0215 Wen et al. 2015 (Sci. Rep. 5, 18387): NiMnSb/Ag/NiMnSb CPP-GMR is only 8% at RT (21% at 4.2 K) despite NiMnSb's half-metallic bulk - conflicting evidence for ranking C1b electrodes on bulk P_sigma alone.
- Re-checked: S0247 Duan et al. 2026 (MetalMat perspective, abstract re-read): electrode polarization is momentum-, orbital-, symmetry- and interface-resolved; reproducible thermally stable behaviour at realistic interfaces is the open challenge.
- Re-checked: S0095 Bhat et al. 2025 (abstract): atomic order lowers damping and enhances half-metallicity in off-stoichiometric CFGG films; S0106 Barwal et al. 2025 and S0041 Taparia et al. 2024: CFGG/CoFe bilayer CPP-GMR electrodes; S0288 Barwal et al. 2023: CoxFe1-x composition-gradient CPP films.
- New this block (registered at decisions 270-273): S0361 Li et al. 2018 (Ag-doped Co2FeSi films: better order, 1.2x CPP-GMR, Ag segregates), S0362 Chen et al. 2017 (Ti substitution lowers the L21 ordering temperature of Co2FeSi).
- Conflicting: S0048 Hasnip et al. 2014 (supercell DFT: Co-Fe/Mn swaps reduce spin polarization in CFMS) vs the campaign's CPA finding that Fe/Co antisites raise P_sigma in 30-e Co2FeSi - unresolved, different quantities (P_DOS of supercells vs Kubo transport).
Primary research from independent groups: Du 2015, Wen 2017, S0215, S0095, S0106, S0288, S0361, S0362, S0048 (nine). Recent (<= 24 months): S0247 (2026), S0095 (2025), S0106 (2025), S0041 (2024).

## 3. Problem -> evidence -> gap -> implication
Problem: the final ranking must recommend electrodes that experimentalists can realise; the campaign's bulk 0 K P_sigma front (0.99-0.996) is far above measured device-level asymmetries, and the leading B2 filters are limited by Co_B defects (T141) and metastable solutes. Evidence: device outputs are dominated by spacer/interface (Du 2015, Wen 2017) and temperature (MR drops 3x from 10 K to RT in Du 2015); half-metallic NiMnSb gives only 8% CPP-GMR (S0215); order improves CFGG films (S0095). Gap: the campaign has not used its remaining capacity to test (a) whether its leading electrode families keep their advantage in composition ranges that real films adopt (Co-rich sputtered CoFe, B2-ordered CFGG/CFMS), or (b) electrode families whose bulk advantage is less defect-sensitive - for example Heusler members where E_F sits mid-gap with a wide gap (robust to the same Co antisites), which CPA can test. Implication: the next decisions should (1) leave the B2 solute/defect line (rules T131-T141 are complete), (2) prioritise robustness tests on families with wide minority gaps that may tolerate Co antisites (Co-based Heuslers with 4d Y elements or quaternary LiMgPdSn-type compounds at high Tc), and (3) keep bulk P_sigma claims explicitly as screening indicators (S0247, S0215). A spacer-side calculation is not informative in CPA without interfaces.

## 4. Conflicting / negative evidence
- S0215: a bulk half-metal (NiMnSb) gives small CPP-GMR; bulk P_sigma is not a device figure of merit on its own.
- S0048 vs 170/T47: antisite effects on spin polarization differ between supercell DFT and CPA transport.
- T141 and the paired order test show that the B2 filters' advantage shrinks at S = 0.8 to P_sigma about 0.975-0.982, comparable to good Heusler points, so the B2 front advantage depends on achieving high B2 order.

## 5. Coverage
Searches Q884-Q900 (decisions 270-274) plus this refresh (Q901: 2026 Heusler electrode CPP-GMR read sensor - CFGG/AgZn device reported (summary) and patents; Q902: 2025-2026 B2 FeCo films atomic order and spin-dependent transport - S0095 re-found, CoFe on topological insulators (not relevant); Q903: Crossref verification of the CFGG/AgZn work (Du 2015), dual Ag-Mg spacer (Wen 2017) and NiMnSb CPP-GMR (S0215)). Access limits: DOAJ 403, repo.qst.go.jp certificate error (decision 270). AkaiKKR CPA can test bulk P_sigma, rho, Tc and defect/order sensitivity; it cannot address spacer/interface asymmetry, temperature-dependent scattering or phase stability.
