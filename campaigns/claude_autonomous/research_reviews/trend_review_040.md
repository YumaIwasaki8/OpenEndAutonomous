# trend_review_040 - ten-material refresh (materials 120-129) and family choice for 130: T35 closed; T36 InAs-lattice-matched Co2(Ti,Mn)Sn half-metals opened (2026-10-04)

Trigger (Section 6.1):
- Mandatory ten-material refresh after material 129.
- T35 closes after one material (method-limited, below).
- The next decision changes family again.

What was re-checked: the spintronic Pareto front (tools/pareto.R spin, 2026-10-04) and the recent-literature probe
below (OpenAlex, from 2024-10).
What stays unchanged:
- The front is still led by the C1b NiMnSb series: 045 P_sigma 0.99997, Tc 880 K, rho 8.4; 047 0.99995, 1249 K, 14.0.
- The Co2MnSi L21 series follows: 010 0.9998, 959 K, 7.3; 004 0.9988, 851 K, 6.3.
- No material in 120-129 entered the front.

## Block summary 120-129 (what each family taught)

| Family | Materials | Result | Lesson |
| --- | --- | --- | --- |
| T30 low-Ms Y-type / Fe2(Cr,Co)Si | 120 | P_sigma 0.565 | TM disorder on the gap-carrying tetrahedral sites kills the gap |
| T31 Fe3-xMnxSi | 121 | P_sigma 0.81, Tc 186 K | Fe/Mn B-site disorder fills a shallow gap |
| T32 Mn4N | 122 | Collinear CPA fails | Method limit; ewidth 2.0 is needed for N 2s; 3p leakage |
| T33 Co2MnSi defect map | 123-125 | Every defect keeps P_sigma >= 0.99 | Co_Mn fills the DOS gap but not the conducting channel (DOS vs Kubo decoupling) |
| T34 Ni-Co-Mn-In austenite | 126-128 | Benchmark Tc +14% | Co doubles the X-Mn exchange; B2 order lowers Tc 95 K |
| T35 (Fe,Co)4N | 129 | P_DOS -0.53 but P_sigma +0.54 | E(a) invalid from Fe(II) 3p leakage; Tc inflated (1400 K vs 668 K MC); ewidth 5.0 diverges |

Additional detail:
- 121: Tc 186 K.
- 123 (X-site Fe): rho 57, Tc 718 K.
- 126-128 are not spintronic front points (P_sigma 0.69-0.79).
- 129: the T35 family is closed for this numerical setup.

## Method-map additions (120-129)
1. Antiperovskite TM(II) face-centre spheres (Mn4N, Fe4N types) leak 3p core charge at ewidth 2.0. This invalidates
   E(a) and biases exchange; semicore-in-valence contours (ewidth 5.0) diverge. The E21 family is method-limited.
2. Identical-type B2 limits written in the fcc 4-site cell break the j pair search; use the primitive sc 2-site cell
   (128).
3. DOS polarization and Kubo P_sigma decouple whenever the states at E_F are heavy, disorder-damped d states.
   Examples: 112 V_Mn; 124/125 Co_Mn (P_sigma stays +0.99); 129 Co in Fe4N (P_DOS -0.53 but P_sigma +0.54).
   Tunneling-type and bulk-diffusive polarizations must be assessed separately.
4. Mean-field Tc is reliable for ferromagnetic Ni-Mn and Co-based Heuslers (105: -2%, 127: +14%). It is not
   reliable for frustrated Mn ferrimagnets or leaked-core nitrides.

## Recent research / device-need probe (2024-10 to 2026-10)
- S0202 Barwal et al. 2024 APL Mater. (abstract): combinatorial Co2MnxFe1-xGe films in CPP-GMR devices; composition
  optimisation for large MR and STT efficiency. Composition-gradient Heusler optimisation is the device-side
  counterpart of the campaign's composition scans; the campaign's 098/103 (Co2(Mn,Fe)Ge) lie in this window.
- S0106 Barwal et al. 2025 Sci. Rep. (record, reused): low damping and spin-scattering asymmetry of CFGG reduce STT
  critical current.
- S0203 Simalaotao et al. 2025 J. Phys. D (abstract): first-principles search for Cu-X spacers for CFGG CPP-GMR;
  B2-CuZn is predicted best, from majority-spin interface conductance.
- S0204 Saenphum et al. 2024 Sci. Rep. (abstract): temperature dependence of CFAS/Cu/CFAS CPP-GMR; spin
  polarization vanishes at the critical temperature. A high Tc is therefore a device requirement for room-temperature
  MR.
- S0200 Cai et al. 2026 arXiv 2602.20621 (abstract, preprint): QSGW and DFT+U(BO) for four Co-based and two Ni-based
  Heuslers lattice-matched to InAs. Spin polarization at E_F, and even the dominant channel, is strongly method
  dependent. Co2TiSn and Co2ZrAl are the most likely half-metals.
- S0201 Rahman et al. 2019 PRB 100, 214419 (abstract): bulk Co2TiSn Tc = 358 K (critical-exponent analysis,
  mean-field-like exponents).
- S0205 Zhang et al. 2005 JPCM 17, 6653 (abstract): Co2Mn1-xFexSn is single-phase L21 for x <= 0.5;
  Slater-Pauling behaviour describes the Fe/Cr substitution for Mn.
- Snippet-only lead U0105: Co2Mn1-xTixSn is half-metallic for all x in DFT, and Tc falls with Ti.

## Gap and implication (T36)
Research problem: spin injection into narrow-gap III-V semiconductors (InAs) needs a lattice-matched half-metal with a
room-temperature-safe Tc.
- Recent evidence: Co2TiSn is the most robust lattice-matched half-metal across methods (S0200), but its Tc of 358 K
  (S0201) is marginal. S0204 shows that device MR collapses as T approaches Tc.
- Unresolved gap: whether Mn on the Ti site raises Tc substantially while keeping half-metallic bulk transport and
  the InAs lattice match. No verified CPA transport study of Co2(Ti,Mn)Sn was found (U0105 is DOS-level and
  unverified).
- Implication: open T36 with Co2(Ti1-xMnx)Sn in L21. KKR-CPA measures directly:
  - whether the minority gap survives Ti/Mn disorder (the 123/124 rule predicts Y-site disorder is tolerated);
  - the Kubo P_sigma and rho;
  - the Tc_tc rise per Mn.
- Exit rule: leave T36 if Y-site Ti/Mn disorder fills the gap (P_sigma < 0.95) or if Tc_tc stays below 500 K at
  x = 0.5.
- Not modelled: interface states and the InAs band offset.

Sources: S0200-S0205 (new), S0106 (reused); U0105; campaign comparators 004, 010, 045, 098, 103, 123-125, 129.
