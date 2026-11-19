# Frozen candidate proposals - CANDSET_WEB300_v1

Campaign AKKR_WEB300_20261008, specification AkaiKKR_AI_agent_v4_4_web_300_materials.md (v4.4). 300 proposals, queue order = listing order. Generated 2026-10-08T09:19:56Z before any AkaiKKR invocation.

## 001. material_001 - Co2MnSi (L21)

- key: `Co0.50000000Mn0.25000000Si0.25000000|L21`; folder: `material_001_Co2MnSi_L21`; role: benchmark; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7170 bohr (5.6712 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=1 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_073;material_087;material_019; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 002. material_002 - Co2FeSi (L21)

- key: `Co0.50000000Fe0.25000000Si0.25000000|L21`; folder: `material_002_Co2FeSi_L21`; role: benchmark; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6738 bohr (5.6483 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=1 (Zt=30.000 e/f.u., VEC=7.500 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 6.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=6.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_075;material_088;material_027; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 003. material_003 - Co2FeAl (B2)

- key: `Al0.25000000Co0.50000000Fe0.25000000|B2`; folder: `material_003_Co2FeAl_B2`; role: benchmark; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Fe": 0.5}, "type": "B"}]
- a = 5.4185 bohr (2.8674 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2FeAl, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2FeAl).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_020;material_089;material_075;material_076; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 004. material_004 - Fe2MnSi (D03)

- key: `Fe0.50000000Mn0.25000000Si0.25000000|D03`; folder: `material_004_Fe2MnSi_D03`; role: benchmark; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.8025 bohr (5.7164 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=1: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point reproduces that benchmark trend.
- hypothesis: P_DOS >= +0.8 and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_094;material_095; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: known_prior_art
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 005. material_005 - CoMn2Al (XA)

- key: `Al0.25000000Co0.25000000Mn0.50000000|XA`; folder: `material_005_CoMn2Al_XA`; role: benchmark; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9621 bohr (5.8009 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2CoAl, Zt=26.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how the reference itself is reproduced by the local CPA set-up.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_112; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: web_verified (S005;S019;S022;S024); novelty: known_prior_art
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 006. material_006 - CoFeMnSi (Y)

- key: `Co0.25000000Fe0.25000000Mn0.25000000Si0.25000000|Y`; folder: `material_006_CoFeMnSi_Y`; role: benchmark; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7599 bohr (5.6939 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeMnSi), Zt=28.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=4.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_124; literature: S014 (CoFeMnSi)
- evidence: web_verified (S003;S014); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 007. material_007 - NiMnSb (C1B)

- key: `Mn0.33333333Ni0.33333333Sb0.33333333|C1B`; folder: `material_007_NiMnSb_C1B`; role: benchmark; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1877 bohr (5.9203 A), Vegard estimate +-2%
- rationale: Half-Heusler NiMnSb (C1b with an empty 4d site), Zt=22.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (none substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=4.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_136; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: known_prior_art
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 008. material_008 - Co49Fe49V2 (A2)

- key: `Co0.49000000Fe0.49000000V0.02000000|A2`; folder: `material_008_Co49Fe49V2_A2`; role: benchmark; group: G20_FeCo_V
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "V": 0.02}, "type": "XX"}]
- a = 5.3630 bohr (2.8380 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49V2: V additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by V.
- hypothesis: Moment per atom decreases with V content (dilution, with possible antiparallel V) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_155; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 009. material_009 - Co25Ni25Fe25Cr25 (A1)

- key: `Co0.25000000Cr0.25000000Fe0.25000000Ni0.25000000|A1`; folder: `material_009_Co25Ni25Fe25Cr25_A1`; role: benchmark; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.25, "Cr": 0.25, "Fe": 0.25, "Ni": 0.25}, "type": "XX"}]
- a = 6.7538 bohr (3.5739 A), Vegard estimate +-2%
- rationale: fcc A1 Co25Cr25Fe25Ni25: CoCrFeNi: weakly magnetic HEA reference (Tc near 100 K per search lead, unverified). Average VEC=8.250 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_212;material_213; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 010. material_010 - Ni79Fe17Mo4 (A1)

- key: `Fe0.17000000Mo0.04000000Ni0.79000000|A1`; folder: `material_010_Ni79Fe17Mo4_A1`; role: benchmark; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.17, "Mo": 0.04, "Ni": 0.79}, "type": "XX"}]
- a = 6.7140 bohr (3.5529 A), Vegard estimate +-2%
- rationale: fcc A1 Ni79Fe17Mo4: Ni79Fe17Mo4 (Mo-permalloy; S015). Average VEC=9.500 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_237;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 011. material_011 - Ni2MnGa (L21)

- key: `Ga0.25000000Mn0.25000000Ni0.50000000|L21`; folder: `material_011_Ni2MnGa_L21`; role: benchmark; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8715 bohr (5.7529 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2MnGa in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_260; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: known_prior_art
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 012. material_012 - Co2MnAl (L21)

- key: `Al0.25000000Co0.50000000Mn0.25000000|L21`; folder: `material_012_Co2MnAl_L21`; role: preplanned_comparison; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8791 bohr (5.7570 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0 (Zt=28.000 e/f.u., VEC=7.000 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_074;material_090;material_013;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 013. material_013 - Co2MnAl0.875Si0.125 (L21)

- key: `Al0.21875000Co0.50000000Mn0.25000000Si0.03125000|L21`; folder: `material_013_Co2MnAl0p875Si0p125_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.875, "Si": 0.125}, "type": "Z"}]
- a = 10.8591 bohr (5.7464 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.125 (Zt=28.125 e/f.u., VEC=7.031 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.12 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.12 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_012;material_014;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 014. material_014 - Co2MnAl0.75Si0.25 (L21)

- key: `Al0.18750000Co0.50000000Mn0.25000000Si0.06250000|L21`; folder: `material_014_Co2MnAl0p75Si0p25_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Si": 0.25}, "type": "Z"}]
- a = 10.8390 bohr (5.7358 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.25 (Zt=28.250 e/f.u., VEC=7.062 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_013;material_015;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 015. material_015 - Co2MnAl0.625Si0.375 (L21)

- key: `Al0.15625000Co0.50000000Mn0.25000000Si0.09375000|L21`; folder: `material_015_Co2MnAl0p625Si0p375_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.625, "Si": 0.375}, "type": "Z"}]
- a = 10.8189 bohr (5.7251 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.375 (Zt=28.375 e/f.u., VEC=7.094 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.38 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.38 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_014;material_016;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 016. material_016 - Co2MnAl0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Mn0.25000000Si0.12500000|L21`; folder: `material_016_Co2MnAl0p5Si0p5_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7986 bohr (5.7144 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.5 (Zt=28.500 e/f.u., VEC=7.125 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_077;material_015;material_017;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 017. material_017 - Co2MnAl0.375Si0.625 (L21)

- key: `Al0.09375000Co0.50000000Mn0.25000000Si0.15625000|L21`; folder: `material_017_Co2MnAl0p375Si0p625_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.375, "Si": 0.625}, "type": "Z"}]
- a = 10.7784 bohr (5.7037 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.625 (Zt=28.625 e/f.u., VEC=7.156 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.62 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.62 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_016;material_018;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 018. material_018 - Co2MnAl0.25Si0.75 (L21)

- key: `Al0.06250000Co0.50000000Mn0.25000000Si0.18750000|L21`; folder: `material_018_Co2MnAl0p25Si0p75_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Si": 0.75}, "type": "Z"}]
- a = 10.7580 bohr (5.6929 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.75 (Zt=28.750 e/f.u., VEC=7.188 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_017;material_019;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 019. material_019 - Co2MnAl0.125Si0.875 (L21)

- key: `Al0.03125000Co0.50000000Mn0.25000000Si0.21875000|L21`; folder: `material_019_Co2MnAl0p125Si0p875_L21`; role: discovery; group: G01_Co2Mn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.125, "Si": 0.875}, "type": "Z"}]
- a = 10.7375 bohr (5.6821 A), Vegard estimate +-2%
- rationale: Co2Mn(Al1-xSix) series point x=0.875 (Zt=28.875 e/f.u., VEC=7.219 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.88 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.88 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_018;material_001; literature: S017 (Co2MnSi half-metal, Co2MnAl not half-metallic)
- evidence: limited (S003;S007;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 020. material_020 - Co2FeAl (L21)

- key: `Al0.25000000Co0.50000000Fe0.25000000|L21`; folder: `material_020_Co2FeAl_L21`; role: preplanned_comparison; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8371 bohr (5.7347 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_003;material_089;material_021;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 021. material_021 - Co2FeAl0.875Si0.125 (L21)

- key: `Al0.21875000Co0.50000000Fe0.25000000Si0.03125000|L21`; folder: `material_021_Co2FeAl0p875Si0p125_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.875, "Si": 0.125}, "type": "Z"}]
- a = 10.8169 bohr (5.7241 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.125 (Zt=29.125 e/f.u., VEC=7.281 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.12 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.12 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_020;material_022;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 022. material_022 - Co2FeAl0.75Si0.25 (L21)

- key: `Al0.18750000Co0.50000000Fe0.25000000Si0.06250000|L21`; folder: `material_022_Co2FeAl0p75Si0p25_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Si": 0.25}, "type": "Z"}]
- a = 10.7967 bohr (5.7134 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.25 (Zt=29.250 e/f.u., VEC=7.312 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_021;material_023;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 023. material_023 - Co2FeAl0.625Si0.375 (L21)

- key: `Al0.15625000Co0.50000000Fe0.25000000Si0.09375000|L21`; folder: `material_023_Co2FeAl0p625Si0p375_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.625, "Si": 0.375}, "type": "Z"}]
- a = 10.7764 bohr (5.7026 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.375 (Zt=29.375 e/f.u., VEC=7.344 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.38 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.38 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_022;material_024;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 024. material_024 - Co2FeAl0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Fe0.25000000Si0.12500000|L21`; folder: `material_024_Co2FeAl0p5Si0p5_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7560 bohr (5.6919 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.5 (Zt=29.500 e/f.u., VEC=7.375 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_076;material_091;material_023;material_025;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 025. material_025 - Co2FeAl0.375Si0.625 (L21)

- key: `Al0.09375000Co0.50000000Fe0.25000000Si0.15625000|L21`; folder: `material_025_Co2FeAl0p375Si0p625_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.375, "Si": 0.625}, "type": "Z"}]
- a = 10.7356 bohr (5.6810 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.625 (Zt=29.625 e/f.u., VEC=7.406 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.62 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.62 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_024;material_026;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 026. material_026 - Co2FeAl0.25Si0.75 (L21)

- key: `Al0.06250000Co0.50000000Fe0.25000000Si0.18750000|L21`; folder: `material_026_Co2FeAl0p25Si0p75_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Si": 0.75}, "type": "Z"}]
- a = 10.7151 bohr (5.6702 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.75 (Zt=29.750 e/f.u., VEC=7.438 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_025;material_027;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 027. material_027 - Co2FeAl0.125Si0.875 (L21)

- key: `Al0.03125000Co0.50000000Fe0.25000000Si0.21875000|L21`; folder: `material_027_Co2FeAl0p125Si0p875_L21`; role: discovery; group: G02_Co2Fe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.125, "Si": 0.875}, "type": "Z"}]
- a = 10.6944 bohr (5.6593 A), Vegard estimate +-2%
- rationale: Co2Fe(Al1-xSix) series point x=0.875 (Zt=29.875 e/f.u., VEC=7.469 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.88 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.88 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_026;material_002; literature: S013/S016 (Co2FeSi 6 muB, Tc 1100 K; Co2FeAl/Co2FeSi SP magnetization)
- evidence: limited (S003;S013;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 028. material_028 - Co2Fe0.125Mn0.875Si (L21)

- key: `Co0.50000000Fe0.03125000Mn0.21875000Si0.25000000|L21`; folder: `material_028_Co2Fe0p125Mn0p875Si_L21`; role: preplanned_comparison; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.125, "Mn": 0.875}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7116 bohr (5.6683 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.125 (Zt=29.125 e/f.u., VEC=7.281 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.12 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.12 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_029; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 029. material_029 - Co2Fe0.25Mn0.75Si (L21)

- key: `Co0.50000000Fe0.06250000Mn0.18750000Si0.25000000|L21`; folder: `material_029_Co2Fe0p25Mn0p75Si_L21`; role: discovery; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7062 bohr (5.6655 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.25 (Zt=29.250 e/f.u., VEC=7.312 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_028;material_030; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 030. material_030 - Co2Fe0.375Mn0.625Si (L21)

- key: `Co0.50000000Fe0.09375000Mn0.15625000Si0.25000000|L21`; folder: `material_030_Co2Fe0p375Mn0p625Si_L21`; role: discovery; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.375, "Mn": 0.625}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7008 bohr (5.6626 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.375 (Zt=29.375 e/f.u., VEC=7.344 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.38 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.38 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_029;material_031; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 031. material_031 - Co2Fe0.5Mn0.5Si (L21)

- key: `Co0.50000000Fe0.12500000Mn0.12500000Si0.25000000|L21`; folder: `material_031_Co2Fe0p5Mn0p5Si_L21`; role: discovery; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6954 bohr (5.6598 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.5 (Zt=29.500 e/f.u., VEC=7.375 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_078;material_030;material_032; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 032. material_032 - Co2Fe0.625Mn0.375Si (L21)

- key: `Co0.50000000Fe0.15625000Mn0.09375000Si0.25000000|L21`; folder: `material_032_Co2Fe0p625Mn0p375Si_L21`; role: discovery; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.625, "Mn": 0.375}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6900 bohr (5.6569 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.625 (Zt=29.625 e/f.u., VEC=7.406 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.62 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.62 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_031;material_033; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 033. material_033 - Co2Fe0.75Mn0.25Si (L21)

- key: `Co0.50000000Fe0.18750000Mn0.06250000Si0.25000000|L21`; folder: `material_033_Co2Fe0p75Mn0p25Si_L21`; role: discovery; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6846 bohr (5.6540 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.75 (Zt=29.750 e/f.u., VEC=7.438 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_032;material_034; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 034. material_034 - Co2Fe0.875Mn0.125Si (L21)

- key: `Co0.50000000Fe0.21875000Mn0.03125000Si0.25000000|L21`; folder: `material_034_Co2Fe0p875Mn0p125Si_L21`; role: preplanned_comparison; group: G03_Co2MnFe_Si
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.875, "Mn": 0.125}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6792 bohr (5.6512 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Si series point x=0.875 (Zt=29.875 e/f.u., VEC=7.469 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.88 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.88 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_033; literature: S004 (Co2Mn1-xFexSi L21 series, SP magnetization, best near 50% Fe)
- evidence: web_verified (S003;S004); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 035. material_035 - Co2Fe0.125Mn0.875Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.03125000Mn0.21875000|L21`; folder: `material_035_Co2Fe0p125Mn0p875Al_L21`; role: preplanned_comparison; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.125, "Mn": 0.875}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8738 bohr (5.7542 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.125 (Zt=28.125 e/f.u., VEC=7.031 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.12 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.12 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_036; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 036. material_036 - Co2Fe0.25Mn0.75Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.06250000Mn0.18750000|L21`; folder: `material_036_Co2Fe0p25Mn0p75Al_L21`; role: discovery; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8686 bohr (5.7514 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.25 (Zt=28.250 e/f.u., VEC=7.062 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_035;material_037; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 037. material_037 - Co2Fe0.375Mn0.625Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.09375000Mn0.15625000|L21`; folder: `material_037_Co2Fe0p375Mn0p625Al_L21`; role: discovery; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.375, "Mn": 0.625}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8634 bohr (5.7486 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.375 (Zt=28.375 e/f.u., VEC=7.094 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.38 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.38 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_036;material_038; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 038. material_038 - Co2Fe0.5Mn0.5Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.12500000Mn0.12500000|L21`; folder: `material_038_Co2Fe0p5Mn0p5Al_L21`; role: discovery; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8581 bohr (5.7459 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.5 (Zt=28.500 e/f.u., VEC=7.125 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_086;material_037;material_039; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 039. material_039 - Co2Fe0.625Mn0.375Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.15625000Mn0.09375000|L21`; folder: `material_039_Co2Fe0p625Mn0p375Al_L21`; role: discovery; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.625, "Mn": 0.375}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8529 bohr (5.7431 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.625 (Zt=28.625 e/f.u., VEC=7.156 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.62 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.62 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_038;material_040; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 040. material_040 - Co2Fe0.75Mn0.25Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.18750000Mn0.06250000|L21`; folder: `material_040_Co2Fe0p75Mn0p25Al_L21`; role: discovery; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8476 bohr (5.7403 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.75 (Zt=28.750 e/f.u., VEC=7.188 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_039;material_041; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 041. material_041 - Co2Fe0.875Mn0.125Al (L21)

- key: `Al0.25000000Co0.50000000Fe0.21875000Mn0.03125000|L21`; folder: `material_041_Co2Fe0p875Mn0p125Al_L21`; role: preplanned_comparison; group: G04_Co2MnFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.875, "Mn": 0.125}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8424 bohr (5.7375 A), Vegard estimate +-2%
- rationale: Co2(Mn1-xFex)Al series point x=0.875 (Zt=28.875 e/f.u., VEC=7.219 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.88 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.88 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_040; literature: S017/S016 endpoint compounds only
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 042. material_042 - Co2MnGa (L21)

- key: `Co0.50000000Ga0.25000000Mn0.25000000|L21`; folder: `material_042_Co2MnGa_L21`; role: preplanned_comparison; group: G05_Co2Mn_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.9018 bohr (5.7690 A), Vegard estimate +-2%
- rationale: Co2Mn(Ga1-xGex) series point x=0 (Zt=28.000 e/f.u., VEC=7.000 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_079;material_043; literature: S017 (Co2MnGa antisite-governed; Co2MnGe ordinary ferromagnet)
- evidence: limited (S003;S017); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 043. material_043 - Co2MnGa0.75Ge0.25 (L21)

- key: `Co0.50000000Ga0.18750000Ge0.06250000Mn0.25000000|L21`; folder: `material_043_Co2MnGa0p75Ge0p25_L21`; role: discovery; group: G05_Co2Mn_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.75, "Ge": 0.25}, "type": "Z"}]
- a = 10.8905 bohr (5.7630 A), Vegard estimate +-2%
- rationale: Co2Mn(Ga1-xGex) series point x=0.25 (Zt=28.250 e/f.u., VEC=7.062 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_042;material_044; literature: S017 (Co2MnGa antisite-governed; Co2MnGe ordinary ferromagnet)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 044. material_044 - Co2MnGa0.5Ge0.5 (L21)

- key: `Co0.50000000Ga0.12500000Ge0.12500000Mn0.25000000|L21`; folder: `material_044_Co2MnGa0p5Ge0p5_L21`; role: discovery; group: G05_Co2Mn_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.5, "Ge": 0.5}, "type": "Z"}]
- a = 10.8791 bohr (5.7570 A), Vegard estimate +-2%
- rationale: Co2Mn(Ga1-xGex) series point x=0.5 (Zt=28.500 e/f.u., VEC=7.125 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_043;material_045; literature: S017 (Co2MnGa antisite-governed; Co2MnGe ordinary ferromagnet)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 045. material_045 - Co2MnGa0.25Ge0.75 (L21)

- key: `Co0.50000000Ga0.06250000Ge0.18750000Mn0.25000000|L21`; folder: `material_045_Co2MnGa0p25Ge0p75_L21`; role: discovery; group: G05_Co2Mn_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.25, "Ge": 0.75}, "type": "Z"}]
- a = 10.8677 bohr (5.7509 A), Vegard estimate +-2%
- rationale: Co2Mn(Ga1-xGex) series point x=0.75 (Zt=28.750 e/f.u., VEC=7.188 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_044;material_046; literature: S017 (Co2MnGa antisite-governed; Co2MnGe ordinary ferromagnet)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 046. material_046 - Co2MnGe (L21)

- key: `Co0.50000000Ge0.25000000Mn0.25000000|L21`; folder: `material_046_Co2MnGe_L21`; role: preplanned_comparison; group: G05_Co2Mn_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 1.0}, "type": "Z"}]
- a = 10.8562 bohr (5.7449 A), Vegard estimate +-2%
- rationale: Co2Mn(Ga1-xGex) series point x=1 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_080;material_045; literature: S017 (Co2MnGa antisite-governed; Co2MnGe ordinary ferromagnet)
- evidence: limited (S003;S017); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 047. material_047 - Co2FeGa (L21)

- key: `Co0.50000000Fe0.25000000Ga0.25000000|L21`; folder: `material_047_Co2FeGa_L21`; role: preplanned_comparison; group: G06_Co2Fe_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8600 bohr (5.7469 A), Vegard estimate +-2%
- rationale: Co2Fe(Ga1-xGex) series point x=0 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_081;material_048; literature: S016 (Co2FeGa/Co2FeGe transport and magnetization)
- evidence: limited (S003;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 048. material_048 - Co2FeGa0.75Ge0.25 (L21)

- key: `Co0.50000000Fe0.25000000Ga0.18750000Ge0.06250000|L21`; folder: `material_048_Co2FeGa0p75Ge0p25_L21`; role: discovery; group: G06_Co2Fe_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.75, "Ge": 0.25}, "type": "Z"}]
- a = 10.8486 bohr (5.7408 A), Vegard estimate +-2%
- rationale: Co2Fe(Ga1-xGex) series point x=0.25 (Zt=29.250 e/f.u., VEC=7.312 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.25 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.25 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_047;material_049; literature: S016 (Co2FeGa/Co2FeGe transport and magnetization)
- evidence: limited (S003;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 049. material_049 - Co2FeGa0.5Ge0.5 (L21)

- key: `Co0.50000000Fe0.25000000Ga0.12500000Ge0.12500000|L21`; folder: `material_049_Co2FeGa0p5Ge0p5_L21`; role: discovery; group: G06_Co2Fe_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.5, "Ge": 0.5}, "type": "Z"}]
- a = 10.8371 bohr (5.7347 A), Vegard estimate +-2%
- rationale: Co2Fe(Ga1-xGex) series point x=0.5 (Zt=29.500 e/f.u., VEC=7.375 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.50 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.50 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_085;material_048;material_050; literature: S016 (Co2FeGa/Co2FeGe transport and magnetization)
- evidence: limited (S003;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 050. material_050 - Co2FeGa0.25Ge0.75 (L21)

- key: `Co0.50000000Fe0.25000000Ga0.06250000Ge0.18750000|L21`; folder: `material_050_Co2FeGa0p25Ge0p75_L21`; role: discovery; group: G06_Co2Fe_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.25, "Ge": 0.75}, "type": "Z"}]
- a = 10.8256 bohr (5.7287 A), Vegard estimate +-2%
- rationale: Co2Fe(Ga1-xGex) series point x=0.75 (Zt=29.750 e/f.u., VEC=7.438 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.75 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.75 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_049;material_051; literature: S016 (Co2FeGa/Co2FeGe transport and magnetization)
- evidence: limited (S003;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 051. material_051 - Co2FeGe (L21)

- key: `Co0.50000000Fe0.25000000Ge0.25000000|L21`; folder: `material_051_Co2FeGe_L21`; role: preplanned_comparison; group: G06_Co2Fe_GaGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 1.0}, "type": "Z"}]
- a = 10.8141 bohr (5.7226 A), Vegard estimate +-2%
- rationale: Co2Fe(Ga1-xGex) series point x=1 (Zt=30.000 e/f.u., VEC=7.500 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 6.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=6.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_082;material_050; literature: S016 (Co2FeGa/Co2FeGe transport and magnetization)
- evidence: limited (S003;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 052. material_052 - Co2CrAl (L21)

- key: `Al0.25000000Co0.50000000Cr0.25000000|L21`; folder: `material_052_Co2CrAl_L21`; role: preplanned_comparison; group: G07_Co2CrFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8638 bohr (5.7489 A), Vegard estimate +-2%
- rationale: Co2(Cr1-xFex)Al series point x=0 (Zt=27.000 e/f.u., VEC=6.750 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 3.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=3.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_083;material_053; literature: S010 (Co2CrxFe1-xAl films, Tc up to 630 K, 37% TMR)
- evidence: limited (S003;S010); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 053. material_053 - Co2Fe0.2Cr0.8Al (L21)

- key: `Al0.25000000Co0.50000000Cr0.20000000Fe0.05000000|L21`; folder: `material_053_Co2Fe0p2Cr0p8Al_L21`; role: discovery; group: G07_Co2CrFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.8, "Fe": 0.2}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8585 bohr (5.7461 A), Vegard estimate +-2%
- rationale: Co2(Cr1-xFex)Al series point x=0.2 (Zt=27.400 e/f.u., VEC=6.850 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 3.40 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=3.40 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_052;material_054; literature: S010 (Co2CrxFe1-xAl films, Tc up to 630 K, 37% TMR)
- evidence: limited (S003;S010); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 054. material_054 - Co2Fe0.4Cr0.6Al (L21)

- key: `Al0.25000000Co0.50000000Cr0.15000000Fe0.10000000|L21`; folder: `material_054_Co2Fe0p4Cr0p6Al_L21`; role: discovery; group: G07_Co2CrFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.6, "Fe": 0.4}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8532 bohr (5.7432 A), Vegard estimate +-2%
- rationale: Co2(Cr1-xFex)Al series point x=0.4 (Zt=27.800 e/f.u., VEC=6.950 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 3.80 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=3.80 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_084;material_053;material_055; literature: S010 (Co2CrxFe1-xAl films, Tc up to 630 K, 37% TMR)
- evidence: limited (S003;S010); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 055. material_055 - Co2Fe0.6Cr0.4Al (L21)

- key: `Al0.25000000Co0.50000000Cr0.10000000Fe0.15000000|L21`; folder: `material_055_Co2Fe0p6Cr0p4Al_L21`; role: discovery; group: G07_Co2CrFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.4, "Fe": 0.6}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8478 bohr (5.7404 A), Vegard estimate +-2%
- rationale: Co2(Cr1-xFex)Al series point x=0.6 (Zt=28.200 e/f.u., VEC=7.050 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.20 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.20 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_054;material_056; literature: S010 (Co2CrxFe1-xAl films, Tc up to 630 K, 37% TMR)
- evidence: limited (S003;S010); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 056. material_056 - Co2Fe0.8Cr0.2Al (L21)

- key: `Al0.25000000Co0.50000000Cr0.05000000Fe0.20000000|L21`; folder: `material_056_Co2Fe0p8Cr0p2Al_L21`; role: preplanned_comparison; group: G07_Co2CrFe_Al
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.2, "Fe": 0.8}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8425 bohr (5.7376 A), Vegard estimate +-2%
- rationale: Co2(Cr1-xFex)Al series point x=0.8 (Zt=28.600 e/f.u., VEC=7.150 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 4.60 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=4.60 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_055; literature: S010 (Co2CrxFe1-xAl films, Tc up to 630 K, 37% TMR)
- evidence: limited (S003;S010); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 057. material_057 - Co2Mn0.5Cr0.5Al0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Cr0.12500000Mn0.12500000Si0.12500000|L21`; folder: `material_057_Co2Mn0p5Cr0p5Al0p5Si0p5_L21`; role: discovery; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7909 bohr (5.7103 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr0.5Mn0.5)(Al0.5Si0.5): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=28.00.
- hypothesis: CPA moment equals Zt-24=4.00 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_058; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 058. material_058 - Co2Mn0.25Cr0.75Al0.25Si0.75 (L21)

- key: `Al0.06250000Co0.50000000Cr0.18750000Mn0.06250000Si0.18750000|L21`; folder: `material_058_Co2Mn0p25Cr0p75Al0p25Si0p75_L21`; role: discovery; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.75, "Mn": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Si": 0.75}, "type": "Z"}]
- a = 10.7463 bohr (5.6867 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr0.75Mn0.25)(Al0.25Si0.75): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=28.00.
- hypothesis: CPA moment equals Zt-24=4.00 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_057;material_059; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 059. material_059 - Co2Mn0.75Cr0.25Al0.75Si0.25 (L21)

- key: `Al0.18750000Co0.50000000Cr0.06250000Mn0.18750000Si0.06250000|L21`; folder: `material_059_Co2Mn0p75Cr0p25Al0p75Si0p25_L21`; role: discovery; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Si": 0.25}, "type": "Z"}]
- a = 10.8352 bohr (5.7337 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr0.25Mn0.75)(Al0.75Si0.25): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=28.00.
- hypothesis: CPA moment equals Zt-24=4.00 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_058;material_060; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 060. material_060 - Co2CrAl0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Cr0.25000000Si0.12500000|L21`; folder: `material_060_Co2CrAl0p5Si0p5_L21`; role: preplanned_comparison; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7832 bohr (5.7062 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr1Mn0)(Al0.5Si0.5): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=27.50.
- hypothesis: CPA moment equals Zt-24=3.50 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_059;material_061; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 061. material_061 - Co2Mn0.5Cr0.5Al (L21)

- key: `Al0.25000000Co0.50000000Cr0.12500000Mn0.12500000|L21`; folder: `material_061_Co2Mn0p5Cr0p5Al_L21`; role: discovery; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8715 bohr (5.7529 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr0.5Mn0.5)(Al1Si0): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=27.50.
- hypothesis: CPA moment equals Zt-24=3.50 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_060;material_062; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 062. material_062 - Co2Mn0.5Cr0.5Si (L21)

- key: `Co0.50000000Cr0.12500000Mn0.12500000Si0.25000000|L21`; folder: `material_062_Co2Mn0p5Cr0p5Si_L21`; role: discovery; group: G08_Co2CrMn_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7092 bohr (5.6671 A), Vegard estimate +-2%
- rationale: Quinternary Co2(Cr0.5Mn0.5)(Al0Si1): S007 reports CPA half-metallicity across this family with EF near mid-gap for Si/Cr-rich members; this point maps the two-axis (low-valent TM vs sp) tuning at Zt=28.50.
- hypothesis: CPA moment equals Zt-24=4.50 muB and P_DOS>=0.9; Si-rich, Cr-rich points place EF nearest mid-gap (S007).
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_061; literature: S007 (CPA/VCA/supercell quinternary Co2[Cr,Mn][Al,Si])
- evidence: web_verified (S003;S007); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Cr-containing Heuslers show reduced measured Tc and Cr/Co disorder (S010); GGA EF placement uncertainty

## 063. material_063 - Co2MnSi0.75Ge0.25 (L21)

- key: `Co0.50000000Ge0.06250000Mn0.25000000Si0.18750000|L21`; folder: `material_063_Co2MnSi0p75Ge0p25_L21`; role: preplanned_comparison; group: G09_Co2Mn_SiGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 0.25, "Si": 0.75}, "type": "Z"}]
- a = 10.7522 bohr (5.6898 A), Vegard estimate +-2%
- rationale: Co2Mn(Si1-xGex) series point x=0.25 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_064; literature: S017 endpoints (Co2MnSi half-metal, Co2MnGe not)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 064. material_064 - Co2MnSi0.5Ge0.5 (L21)

- key: `Co0.50000000Ge0.12500000Mn0.25000000Si0.12500000|L21`; folder: `material_064_Co2MnSi0p5Ge0p5_L21`; role: discovery; group: G09_Co2Mn_SiGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7871 bohr (5.7083 A), Vegard estimate +-2%
- rationale: Co2Mn(Si1-xGex) series point x=0.5 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_063;material_065; literature: S017 endpoints (Co2MnSi half-metal, Co2MnGe not)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 065. material_065 - Co2MnSi0.25Ge0.75 (L21)

- key: `Co0.50000000Ge0.18750000Mn0.25000000Si0.06250000|L21`; folder: `material_065_Co2MnSi0p25Ge0p75_L21`; role: preplanned_comparison; group: G09_Co2Mn_SiGe
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 0.75, "Si": 0.25}, "type": "Z"}]
- a = 10.8217 bohr (5.7266 A), Vegard estimate +-2%
- rationale: Co2Mn(Si1-xGex) series point x=0.75 (Zt=29.000 e/f.u., VEC=7.250 e/atom). The series rigidly raises the electron count in steps so that EF moves through the Co-derived minority gap; this point tests whether EF sits inside the gap at Slater-Pauling moment 5.00 muB/f.u. while CPA scattering on the mixed sublattice stays weak.
- hypothesis: In ordered L21 with CPA only on the substituted sublattice, the total moment follows Zt-24=5.00 muB/cell and P_DOS stays >=0.9 because the minority gap is set by Co-Co hybridization (S003); deviation indicates EF leaving the gap.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_064; literature: S017 endpoints (Co2MnSi half-metal, Co2MnGe not)
- evidence: limited (S003;S017); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: estimated (unrelaxed) lattice; GGA without U may misplace EF relative to the gap (S004, S013); real films show antisite disorder lowering P (S023)

## 066. material_066 - Co1.9Mn1.1Si (L21)

- key: `Co0.47500000Mn0.27500000Si0.25000000|L21`; folder: `material_066_Co1p9Mn1p1Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.95, "Mn": 0.05}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7256 bohr (5.6758 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2MnSi, Mn-rich (excess Mn on Co sublattice, d=0.1). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Mn excess on Co sites keeps a gap at Zt=28.80 while Co-on-Mn antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 4.80 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_067; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 067. material_067 - Co1.8Mn1.2Si (L21)

- key: `Co0.45000000Mn0.30000000Si0.25000000|L21`; folder: `material_067_Co1p8Mn1p2Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.9, "Mn": 0.1}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7342 bohr (5.6803 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2MnSi, Mn-rich (excess Mn on Co sublattice, d=0.2). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Mn excess on Co sites keeps a gap at Zt=28.60 while Co-on-Mn antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 4.60 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_066;material_068; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 068. material_068 - Co1.7Mn1.3Si (L21)

- key: `Co0.42500000Mn0.32500000Si0.25000000|L21`; folder: `material_068_Co1p7Mn1p3Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.85, "Mn": 0.15}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7428 bohr (5.6848 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2MnSi, Mn-rich (excess Mn on Co sublattice, d=0.3). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Mn excess on Co sites keeps a gap at Zt=28.40 while Co-on-Mn antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 4.40 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_067;material_069; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 069. material_069 - Co2.1Mn0.9Si (L21)

- key: `Co0.52500000Mn0.22500000Si0.25000000|L21`; folder: `material_069_Co2p1Mn0p9Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Co": 0.1, "Mn": 0.9}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7084 bohr (5.6666 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2MnSi, Co-rich (Co antisite on Mn sublattice, d=0.1). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Mn excess on Co sites keeps a gap at Zt=29.20 while Co-on-Mn antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 5.20 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_068;material_070; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 070. material_070 - Co2.2Mn0.8Si (L21)

- key: `Co0.55000000Mn0.20000000Si0.25000000|L21`; folder: `material_070_Co2p2Mn0p8Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Co": 0.2, "Mn": 0.8}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6998 bohr (5.6621 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2MnSi, Co-rich (Co antisite on Mn sublattice, d=0.2). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Mn excess on Co sites keeps a gap at Zt=29.40 while Co-on-Mn antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 5.40 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_069;material_071; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 071. material_071 - Co1.9Fe1.1Si (L21)

- key: `Co0.47500000Fe0.27500000Si0.25000000|L21`; folder: `material_071_Co1p9Fe1p1Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.95, "Fe": 0.05}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6781 bohr (5.6506 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2FeSi, Fe-rich (excess Fe on Co sublattice, d=0.1). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Fe excess on Co sites keeps a gap at Zt=29.90 while Co-on-Fe antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 5.90 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_070;material_072; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 072. material_072 - Co1.8Fe1.2Si (L21)

- key: `Co0.45000000Fe0.30000000Si0.25000000|L21`; folder: `material_072_Co1p8Fe1p2Si_L21`; role: discovery; group: G10_offstoich_Co2YSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.9, "Fe": 0.1}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6824 bohr (5.6529 A), Vegard estimate +-2%
- rationale: Off-stoichiometric Co2FeSi, Fe-rich (excess Fe on Co sublattice, d=0.2). Antisites at the Co site are known to place states in the minority gap (S021 for impurities); this point tests whether Fe excess on Co sites keeps a gap at Zt=29.80 while Co-on-Fe antisites (d<0) introduce gap states.
- hypothesis: For d>0 the Slater-Pauling moment 5.80 muB and P_DOS>=0.9 survive; for d<0 Co antisites reduce P_DOS below the stoichiometric parent.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_071; literature: S021 (site-dependent impurity states in Co2MnSi)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: CPA without local relaxation; antisite moment orientation may need a non-collinear/DLM treatment

## 073. material_073 - Co2MnSi (B2)

- key: `Co0.50000000Mn0.25000000Si0.25000000|B2`; folder: `material_073_Co2MnSi_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Mn": 0.5, "Si": 0.5}, "type": "B"}]
- a = 5.3585 bohr (2.8356 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2MnSi, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2MnSi).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_001;material_087;material_074;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 074. material_074 - Co2MnAl (B2)

- key: `Al0.25000000Co0.50000000Mn0.25000000|B2`; folder: `material_074_Co2MnAl_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Mn": 0.5}, "type": "B"}]
- a = 5.4395 bohr (2.8785 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2MnAl, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2MnAl).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_012;material_090;material_073;material_075;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 075. material_075 - Co2FeSi (B2)

- key: `Co0.50000000Fe0.25000000Si0.25000000|B2`; folder: `material_075_Co2FeSi_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Si": 0.5}, "type": "B"}]
- a = 5.3369 bohr (2.8242 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2FeSi, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2FeSi).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_002;material_088;material_074;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 076. material_076 - Co2FeAl0.5Si0.5 (B2)

- key: `Al0.12500000Co0.50000000Fe0.25000000Si0.12500000|B2`; folder: `material_076_Co2FeAl0p5Si0p5_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Fe": 0.5, "Si": 0.25}, "type": "B"}]
- a = 5.3780 bohr (2.8459 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2Fe(Al0.5Si0.5), the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2Fe(Al0.5Si0.5)).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_024;material_091;material_003;material_077; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 077. material_077 - Co2MnAl0.5Si0.5 (B2)

- key: `Al0.12500000Co0.50000000Mn0.25000000Si0.12500000|B2`; folder: `material_077_Co2MnAl0p5Si0p5_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Mn": 0.5, "Si": 0.25}, "type": "B"}]
- a = 5.3993 bohr (2.8572 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2Mn(Al0.5Si0.5), the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2Mn(Al0.5Si0.5)).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_016;material_076;material_078;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 078. material_078 - Co2Fe0.5Mn0.5Si (B2)

- key: `Co0.50000000Fe0.12500000Mn0.12500000Si0.25000000|B2`; folder: `material_078_Co2Fe0p5Mn0p5Si_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.25, "Si": 0.5}, "type": "B"}]
- a = 5.3477 bohr (2.8299 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2(Mn0.5Fe0.5)Si, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2(Mn0.5Fe0.5)Si).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_031;material_077;material_079;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 079. material_079 - Co2MnGa (B2)

- key: `Co0.50000000Ga0.25000000Mn0.25000000|B2`; folder: `material_079_Co2MnGa_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Ga": 0.5, "Mn": 0.5}, "type": "B"}]
- a = 5.4509 bohr (2.8845 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2MnGa, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2MnGa).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_042;material_078;material_080;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 080. material_080 - Co2MnGe (B2)

- key: `Co0.50000000Ge0.25000000Mn0.25000000|B2`; folder: `material_080_Co2MnGe_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Ge": 0.5, "Mn": 0.5}, "type": "B"}]
- a = 5.4281 bohr (2.8724 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2MnGe, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2MnGe).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_046;material_079;material_081;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 081. material_081 - Co2FeGa (B2)

- key: `Co0.50000000Fe0.25000000Ga0.25000000|B2`; folder: `material_081_Co2FeGa_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Ga": 0.5}, "type": "B"}]
- a = 5.4300 bohr (2.8734 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2FeGa, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2FeGa).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_047;material_080;material_082;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 082. material_082 - Co2FeGe (B2)

- key: `Co0.50000000Fe0.25000000Ge0.25000000|B2`; folder: `material_082_Co2FeGe_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Ge": 0.5}, "type": "B"}]
- a = 5.4070 bohr (2.8613 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2FeGe, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2FeGe).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_051;material_081;material_083;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 083. material_083 - Co2CrAl (B2)

- key: `Al0.25000000Co0.50000000Cr0.25000000|B2`; folder: `material_083_Co2CrAl_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Cr": 0.5}, "type": "B"}]
- a = 5.4319 bohr (2.8744 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2CrAl, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2CrAl).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_052;material_082;material_084;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 084. material_084 - Co2Fe0.4Cr0.6Al (B2)

- key: `Al0.25000000Co0.50000000Cr0.15000000Fe0.10000000|B2`; folder: `material_084_Co2Fe0p4Cr0p6Al_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Cr": 0.3, "Fe": 0.2}, "type": "B"}]
- a = 5.4266 bohr (2.8716 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2(Cr0.6Fe0.4)Al, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2(Cr0.6Fe0.4)Al).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_054;material_083;material_085;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 085. material_085 - Co2FeGa0.5Ge0.5 (B2)

- key: `Co0.50000000Fe0.25000000Ga0.12500000Ge0.12500000|B2`; folder: `material_085_Co2FeGa0p5Ge0p5_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Ga": 0.25, "Ge": 0.25}, "type": "B"}]
- a = 5.4185 bohr (2.8674 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2Fe(Ga0.5Ge0.5), the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2Fe(Ga0.5Ge0.5)).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_049;material_084;material_086;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 086. material_086 - Co2Fe0.5Mn0.5Al (B2)

- key: `Al0.25000000Co0.50000000Fe0.12500000Mn0.12500000|B2`; folder: `material_086_Co2Fe0p5Mn0p5Al_B2`; role: preplanned_comparison; group: G11_B2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Fe": 0.25, "Mn": 0.25}, "type": "B"}]
- a = 5.4291 bohr (2.8729 A), Vegard estimate +-2%
- rationale: Isocompositional B2 (Y/Z-sublattice disordered) model of Co2(Mn0.5Fe0.5)Al, the most common partial order in sputtered films. Paired with the L21 member of the same composition to quantify how Y-Z swap disorder alone changes moment, P_DOS, P_sigma and resistivity.
- hypothesis: Y-Z disorder preserves the Co-Co minority gap to first order, so the B2 moment stays within 0.3 muB of the L21 value and P_DOS decreases by <0.2 relative to L21 (Co2(Mn0.5Fe0.5)Al).
- test: supported if |M_B2-M_L21|<=0.3 muB and P_DOS(B2)>=P_DOS(L21)-0.2; partially_supported if only one holds; not_supported if neither; inconclusive if either partner fails
- comparators: material_038;material_085;material_003; literature: no verified quantitative comparator for B2 CPA of this exact composition in inspected sources
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer (as-deposited partially ordered film model); risks: B2 CPA neglects short-range order; lattice estimate shared with L21 partner

## 087. material_087 - Co2MnSi (A2)

- key: `Co0.50000000Mn0.25000000Si0.25000000|A2`; folder: `material_087_Co2MnSi_A2`; role: preplanned_comparison; group: G12_A2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.5, "Mn": 0.25, "Si": 0.25}, "type": "XX"}]
- a = 5.3585 bohr (2.8356 A), Vegard estimate +-2%
- rationale: Fully disordered A2 model of Co2MnSi: the limiting case of complete chemical disorder. Completes the L21/B2/A2 triad so the sequence of P_DOS and resistivity losses with disorder can be ranked.
- hypothesis: Full A2 disorder closes the half-metallic gap: P_DOS(A2) < P_DOS(B2) and resistivity(A2) > resistivity(B2) for the same composition.
- test: supported if both inequalities hold against the B2 partner; partially_supported if one holds; not_supported if neither; inconclusive if a partner failed
- comparators: material_001;material_073;material_088; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003;S017); novelty: not_assessed
- intended role: reference only (fully disordered film limit); no device recommendation expected; risks: A2 bcc single-site CPA at a=a_L21/2 equivalent volume

## 088. material_088 - Co2FeSi (A2)

- key: `Co0.50000000Fe0.25000000Si0.25000000|A2`; folder: `material_088_Co2FeSi_A2`; role: preplanned_comparison; group: G12_A2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.5, "Fe": 0.25, "Si": 0.25}, "type": "XX"}]
- a = 5.3369 bohr (2.8242 A), Vegard estimate +-2%
- rationale: Fully disordered A2 model of Co2FeSi: the limiting case of complete chemical disorder. Completes the L21/B2/A2 triad so the sequence of P_DOS and resistivity losses with disorder can be ranked.
- hypothesis: Full A2 disorder closes the half-metallic gap: P_DOS(A2) < P_DOS(B2) and resistivity(A2) > resistivity(B2) for the same composition.
- test: supported if both inequalities hold against the B2 partner; partially_supported if one holds; not_supported if neither; inconclusive if a partner failed
- comparators: material_002;material_075;material_087;material_089; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003;S017); novelty: not_assessed
- intended role: reference only (fully disordered film limit); no device recommendation expected; risks: A2 bcc single-site CPA at a=a_L21/2 equivalent volume

## 089. material_089 - Co2FeAl (A2)

- key: `Al0.25000000Co0.50000000Fe0.25000000|A2`; folder: `material_089_Co2FeAl_A2`; role: preplanned_comparison; group: G12_A2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.25, "Co": 0.5, "Fe": 0.25}, "type": "XX"}]
- a = 5.4185 bohr (2.8674 A), Vegard estimate +-2%
- rationale: Fully disordered A2 model of Co2FeAl: the limiting case of complete chemical disorder. Completes the L21/B2/A2 triad so the sequence of P_DOS and resistivity losses with disorder can be ranked.
- hypothesis: Full A2 disorder closes the half-metallic gap: P_DOS(A2) < P_DOS(B2) and resistivity(A2) > resistivity(B2) for the same composition.
- test: supported if both inequalities hold against the B2 partner; partially_supported if one holds; not_supported if neither; inconclusive if a partner failed
- comparators: material_003;material_020;material_088;material_090; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003;S017); novelty: not_assessed
- intended role: reference only (fully disordered film limit); no device recommendation expected; risks: A2 bcc single-site CPA at a=a_L21/2 equivalent volume

## 090. material_090 - Co2MnAl (A2)

- key: `Al0.25000000Co0.50000000Mn0.25000000|A2`; folder: `material_090_Co2MnAl_A2`; role: preplanned_comparison; group: G12_A2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.25, "Co": 0.5, "Mn": 0.25}, "type": "XX"}]
- a = 5.4395 bohr (2.8785 A), Vegard estimate +-2%
- rationale: Fully disordered A2 model of Co2MnAl: the limiting case of complete chemical disorder. Completes the L21/B2/A2 triad so the sequence of P_DOS and resistivity losses with disorder can be ranked.
- hypothesis: Full A2 disorder closes the half-metallic gap: P_DOS(A2) < P_DOS(B2) and resistivity(A2) > resistivity(B2) for the same composition.
- test: supported if both inequalities hold against the B2 partner; partially_supported if one holds; not_supported if neither; inconclusive if a partner failed
- comparators: material_012;material_074;material_089;material_091; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003;S017); novelty: not_assessed
- intended role: reference only (fully disordered film limit); no device recommendation expected; risks: A2 bcc single-site CPA at a=a_L21/2 equivalent volume

## 091. material_091 - Co2FeAl0.5Si0.5 (A2)

- key: `Al0.12500000Co0.50000000Fe0.25000000Si0.12500000|A2`; folder: `material_091_Co2FeAl0p5Si0p5_A2`; role: preplanned_comparison; group: G12_A2_vs_L21
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.125, "Co": 0.5, "Fe": 0.25, "Si": 0.125}, "type": "XX"}]
- a = 5.3780 bohr (2.8459 A), Vegard estimate +-2%
- rationale: Fully disordered A2 model of Co2Fe(Al0.5Si0.5): the limiting case of complete chemical disorder. Completes the L21/B2/A2 triad so the sequence of P_DOS and resistivity losses with disorder can be ranked.
- hypothesis: Full A2 disorder closes the half-metallic gap: P_DOS(A2) < P_DOS(B2) and resistivity(A2) > resistivity(B2) for the same composition.
- test: supported if both inequalities hold against the B2 partner; partially_supported if one holds; not_supported if neither; inconclusive if a partner failed
- comparators: material_024;material_076;material_090; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003;S017); novelty: not_assessed
- intended role: reference only (fully disordered film limit); no device recommendation expected; risks: A2 bcc single-site CPA at a=a_L21/2 equivalent volume

## 092. material_092 - Fe2.75Mn0.25Si (D03)

- key: `Fe0.68750000Mn0.06250000Si0.25000000|D03`; folder: `material_092_Fe2p75Mn0p25Si_D03`; role: preplanned_comparison; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7706 bohr (5.6996 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=0.25: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point reproduces that benchmark trend.
- hypothesis: P_DOS near 0 (|P|<0.3) and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_093;material_004; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: known_prior_art
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 093. material_093 - Fe2.5Mn0.5Si (D03)

- key: `Fe0.62500000Mn0.12500000Si0.25000000|D03`; folder: `material_093_Fe2p5Mn0p5Si_D03`; role: preplanned_comparison; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7813 bohr (5.7052 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=0.5: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point reproduces that benchmark trend.
- hypothesis: P_DOS near 0 (|P|<0.3) and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_092;material_094;material_004; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: known_prior_art
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 094. material_094 - Fe2.25Mn0.75Si (D03)

- key: `Fe0.56250000Mn0.18750000Si0.25000000|D03`; folder: `material_094_Fe2p25Mn0p75Si_D03`; role: discovery; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7919 bohr (5.7108 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=0.75: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point reproduces that benchmark trend.
- hypothesis: P_DOS >= +0.8 and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_093;material_004; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: known_prior_art
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 095. material_095 - Fe1.75Mn1.25Si (D03)

- key: `Fe0.43750000Mn0.31250000Si0.25000000|D03`; folder: `material_095_Fe1p75Mn1p25Si_D03`; role: discovery; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 0.875, "Mn": 0.125}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.8131 bohr (5.7220 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=1.25: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point extends Mn onto the A/C sites beyond the S006 range.
- hypothesis: P_DOS >= +0.8 and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_004;material_096; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: not_assessed
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 096. material_096 - Fe1.5Mn1.5Si (D03)

- key: `Fe0.37500000Mn0.37500000Si0.25000000|D03`; folder: `material_096_Fe1p5Mn1p5Si_D03`; role: discovery; group: G13_Fe3-xMnxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.8237 bohr (5.7276 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Si with x=1.5: S006 (KKR-CPA) reports P(EF) rising from -0.3 (x=0) through 0 at x=0.28 to +1 for x>0.75 with Mn on the B (FeB) site; this point extends Mn onto the A/C sites beyond the S006 range.
- hypothesis: P_DOS >= +0.8 and moment decreasing with x (Mn couples ferromagnetically, S006); Tc decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_095;material_004; literature: S006 (Fe3-xMnxSi KKR-CPA; Fe3Si a=5.653 A)
- evidence: web_verified (S006); novelty: not_assessed
- intended role: spin-injector / MTJ electrode compatible with Si/Ge semiconductor epitaxy (design intent); risks: low Tc at high Mn (S006 exp. 200 K at x=1) limits room-temperature use

## 097. material_097 - Fe2.75Mn0.25Al (D03)

- key: `Al0.25000000Fe0.68750000Mn0.06250000|D03`; folder: `material_097_Fe2p75Mn0p25Al_D03`; role: discovery; group: G14_Fe3-xMnxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.9311 bohr (5.7845 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Al x=0.25: Al analogue of the S006 Si series with one fewer valence electron per f.u.; tests whether the Mn-driven P(EF) sign change persists when EF is lowered.
- hypothesis: P_DOS at fixed x is lower than in the Si partner (one fewer electron moves EF away from the minority-gap edge) and moment decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_098; literature: S006 Si analogue only
- evidence: limited (S006); novelty: not_assessed
- intended role: spin-injector electrode for semiconductor spintronics (design intent only); risks: Fe3Al-type ordering/phase competition; Al-based D03 phases have B2 tendencies

## 098. material_098 - Fe2.5Mn0.5Al (D03)

- key: `Al0.25000000Fe0.62500000Mn0.12500000|D03`; folder: `material_098_Fe2p5Mn0p5Al_D03`; role: discovery; group: G14_Fe3-xMnxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.9414 bohr (5.7900 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Al x=0.5: Al analogue of the S006 Si series with one fewer valence electron per f.u.; tests whether the Mn-driven P(EF) sign change persists when EF is lowered.
- hypothesis: P_DOS at fixed x is lower than in the Si partner (one fewer electron moves EF away from the minority-gap edge) and moment decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_097;material_099; literature: S006 Si analogue only
- evidence: limited (S006); novelty: not_assessed
- intended role: spin-injector electrode for semiconductor spintronics (design intent only); risks: Fe3Al-type ordering/phase competition; Al-based D03 phases have B2 tendencies

## 099. material_099 - Fe2.25Mn0.75Al (D03)

- key: `Al0.25000000Fe0.56250000Mn0.18750000|D03`; folder: `material_099_Fe2p25Mn0p75Al_D03`; role: discovery; group: G14_Fe3-xMnxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.9518 bohr (5.7954 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Al x=0.75: Al analogue of the S006 Si series with one fewer valence electron per f.u.; tests whether the Mn-driven P(EF) sign change persists when EF is lowered.
- hypothesis: P_DOS at fixed x is lower than in the Si partner (one fewer electron moves EF away from the minority-gap edge) and moment decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_098;material_100; literature: S006 Si analogue only
- evidence: limited (S006); novelty: not_assessed
- intended role: spin-injector electrode for semiconductor spintronics (design intent only); risks: Fe3Al-type ordering/phase competition; Al-based D03 phases have B2 tendencies

## 100. material_100 - Fe2MnAl (D03)

- key: `Al0.25000000Fe0.50000000Mn0.25000000|D03`; folder: `material_100_Fe2MnAl_D03`; role: discovery; group: G14_Fe3-xMnxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.9621 bohr (5.8009 A), Vegard estimate +-2%
- rationale: Fe(3-x)Mn(x)Al x=1: Al analogue of the S006 Si series with one fewer valence electron per f.u.; tests whether the Mn-driven P(EF) sign change persists when EF is lowered.
- hypothesis: P_DOS at fixed x is lower than in the Si partner (one fewer electron moves EF away from the minority-gap edge) and moment decreases with x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_099; literature: S006 Si analogue only
- evidence: limited (S006); novelty: not_assessed
- intended role: spin-injector electrode for semiconductor spintronics (design intent only); risks: Fe3Al-type ordering/phase competition; Al-based D03 phases have B2 tendencies

## 101. material_101 - Co0.25Fe2.75Si (D03)

- key: `Co0.06250000Fe0.68750000Si0.25000000|D03`; folder: `material_101_Co0p25Fe2p75Si_D03`; role: discovery; group: G15_Fe3-xCoxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.125, "Fe": 0.875}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7492 bohr (5.6882 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Si x=0.25 with Co on the A/C (8c) sublattice (Co2FeSi-like site preference, theory assumption): bridges Fe3Si and Co2FeSi (S013, 6 muB, Tc 1100 K).
- hypothesis: Moment and mean-field Tc increase monotonically with x toward Co2FeSi, and P_DOS changes sign from negative (Fe3Si-like) to positive.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_102; literature: S006 (Fe3Si), S013 (Co2FeSi)
- evidence: limited (S006;S013); novelty: not_assessed
- intended role: high-Tc electrode / high-moment soft layer (design intent); risks: Co 8c site preference is an assumption, not verified; estimated lattice; collinear CPA

## 102. material_102 - Co0.5Fe2.5Si (D03)

- key: `Co0.12500000Fe0.62500000Si0.25000000|D03`; folder: `material_102_Co0p5Fe2p5Si_D03`; role: discovery; group: G15_Fe3-xCoxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.25, "Fe": 0.75}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7385 bohr (5.6826 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Si x=0.5 with Co on the A/C (8c) sublattice (Co2FeSi-like site preference, theory assumption): bridges Fe3Si and Co2FeSi (S013, 6 muB, Tc 1100 K).
- hypothesis: Moment and mean-field Tc increase monotonically with x toward Co2FeSi, and P_DOS changes sign from negative (Fe3Si-like) to positive.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_101;material_103; literature: S006 (Fe3Si), S013 (Co2FeSi)
- evidence: limited (S006;S013); novelty: not_assessed
- intended role: high-Tc electrode / high-moment soft layer (design intent); risks: Co 8c site preference is an assumption, not verified; estimated lattice; collinear CPA

## 103. material_103 - Co0.75Fe2.25Si (D03)

- key: `Co0.18750000Fe0.56250000Si0.25000000|D03`; folder: `material_103_Co0p75Fe2p25Si_D03`; role: discovery; group: G15_Fe3-xCoxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.375, "Fe": 0.625}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7278 bohr (5.6769 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Si x=0.75 with Co on the A/C (8c) sublattice (Co2FeSi-like site preference, theory assumption): bridges Fe3Si and Co2FeSi (S013, 6 muB, Tc 1100 K).
- hypothesis: Moment and mean-field Tc increase monotonically with x toward Co2FeSi, and P_DOS changes sign from negative (Fe3Si-like) to positive.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_102;material_104; literature: S006 (Fe3Si), S013 (Co2FeSi)
- evidence: limited (S006;S013); novelty: not_assessed
- intended role: high-Tc electrode / high-moment soft layer (design intent); risks: Co 8c site preference is an assumption, not verified; estimated lattice; collinear CPA

## 104. material_104 - Co1.5Fe1.5Si (D03)

- key: `Co0.37500000Fe0.37500000Si0.25000000|D03`; folder: `material_104_Co1p5Fe1p5Si_D03`; role: discovery; group: G15_Fe3-xCoxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.75, "Fe": 0.25}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.6954 bohr (5.6598 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Si x=1.5 with Co on the A/C (8c) sublattice (Co2FeSi-like site preference, theory assumption): bridges Fe3Si and Co2FeSi (S013, 6 muB, Tc 1100 K).
- hypothesis: Moment and mean-field Tc increase monotonically with x toward Co2FeSi, and P_DOS changes sign from negative (Fe3Si-like) to positive.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_103; literature: S006 (Fe3Si), S013 (Co2FeSi)
- evidence: limited (S006;S013); novelty: not_assessed
- intended role: high-Tc electrode / high-moment soft layer (design intent); risks: Co 8c site preference is an assumption, not verified; estimated lattice; collinear CPA

## 105. material_105 - Co0.5Fe2.5Al (D03)

- key: `Al0.25000000Co0.12500000Fe0.62500000|D03`; folder: `material_105_Co0p5Fe2p5Al_D03`; role: discovery; group: G16_Fe3-xCoxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.25, "Fe": 0.75}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.8999 bohr (5.7680 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Al x=0.5: Al counterpart of the Fe3-xCoxSi series (Co on 8c, assumed).
- hypothesis: Moment increases with x and P_DOS remains below the Si counterpart at the same x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_106; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: soft magnetic / high-moment layer for inductive devices (design intent only); risks: Al-based Fe3Al-type ordering competition (B2/D03) not computed; Co site preference assumed

## 106. material_106 - Co0.75Fe2.25Al (D03)

- key: `Al0.25000000Co0.18750000Fe0.56250000|D03`; folder: `material_106_Co0p75Fe2p25Al_D03`; role: discovery; group: G16_Fe3-xCoxAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Co": 0.375, "Fe": 0.625}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B4b"}]
- a = 10.8895 bohr (5.7625 A), Vegard estimate +-2%
- rationale: Fe(3-x)Co(x)Al x=0.75: Al counterpart of the Fe3-xCoxSi series (Co on 8c, assumed).
- hypothesis: Moment increases with x and P_DOS remains below the Si counterpart at the same x.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_105; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: soft magnetic / high-moment layer for inductive devices (design intent only); risks: Al-based Fe3Al-type ordering competition (B2/D03) not computed; Co site preference assumed

## 107. material_107 - Fe2.75Cr0.25Si (D03)

- key: `Cr0.06250000Fe0.68750000Si0.25000000|D03`; folder: `material_107_Fe2p75Cr0p25Si_D03`; role: discovery; group: G16_Fe3-xCrxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Cr": 0.25, "Fe": 0.75}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7667 bohr (5.6975 A), Vegard estimate +-2%
- rationale: Fe(3-x)Cr(x)Si x=0.25: Cr on the B site removes two electrons per substituted atom relative to Fe; contrast with the Mn series to separate electron count from local-moment effects.
- hypothesis: Cr couples antiparallel or carries a small moment, reducing the total moment faster than Mn at equal x, with P_DOS lower than the Mn partner.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_108; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: hypothesis only (electron-count contrast); risks: possible compensated Cr moments; collinear CPA only

## 108. material_108 - Fe2.5Cr0.5Si (D03)

- key: `Cr0.12500000Fe0.62500000Si0.25000000|D03`; folder: `material_108_Fe2p5Cr0p5Si_D03`; role: discovery; group: G16_Fe3-xCrxSi
- occupancy: [{"multiplicity": 1, "occupancy": {"Cr": 0.5, "Fe": 0.5}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "B4b"}]
- a = 10.7735 bohr (5.7011 A), Vegard estimate +-2%
- rationale: Fe(3-x)Cr(x)Si x=0.5: Cr on the B site removes two electrons per substituted atom relative to Fe; contrast with the Mn series to separate electron count from local-moment effects.
- hypothesis: Cr couples antiparallel or carries a small moment, reducing the total moment faster than Mn at equal x, with P_DOS lower than the Mn partner.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_107; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: hypothesis only (electron-count contrast); risks: possible compensated Cr moments; collinear CPA only

## 109. material_109 - Fe3Al0.25Si0.75 (D03)

- key: `Al0.06250000Fe0.75000000Si0.18750000|D03`; folder: `material_109_Fe3Al0p25Si0p75_D03`; role: discovery; group: G16_Fe3SiAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Si": 0.75}, "type": "B4b"}]
- a = 10.8006 bohr (5.7154 A), Vegard estimate +-2%
- rationale: Fe3(Si(1-x)Al(x)) x=0.25: sp-sublattice electron-count tuning of D03 Fe3Si (Sendust-related chemistry) at fixed Fe content.
- hypothesis: Moment increases slightly and P_DOS becomes more negative as Al replaces Si (EF lowered); resistivity rises from sp-site CPA scattering.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_110; literature: S006 (Fe3Si endpoint)
- evidence: limited (S006); novelty: not_assessed
- intended role: high-frequency soft magnetic core / sensor layer (design intent); risks: Fe3Al-Fe3Si miscibility and ordering not computed

## 110. material_110 - Fe3Al0.5Si0.5 (D03)

- key: `Al0.12500000Fe0.75000000Si0.12500000|D03`; folder: `material_110_Fe3Al0p5Si0p5_D03`; role: discovery; group: G16_Fe3SiAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "B4b"}]
- a = 10.8409 bohr (5.7368 A), Vegard estimate +-2%
- rationale: Fe3(Si(1-x)Al(x)) x=0.5: sp-sublattice electron-count tuning of D03 Fe3Si (Sendust-related chemistry) at fixed Fe content.
- hypothesis: Moment increases slightly and P_DOS becomes more negative as Al replaces Si (EF lowered); resistivity rises from sp-site CPA scattering.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_109;material_111; literature: S006 (Fe3Si endpoint)
- evidence: limited (S006); novelty: not_assessed
- intended role: high-frequency soft magnetic core / sensor layer (design intent); risks: Fe3Al-Fe3Si miscibility and ordering not computed

## 111. material_111 - Fe3Al0.75Si0.25 (D03)

- key: `Al0.18750000Fe0.75000000Si0.06250000|D03`; folder: `material_111_Fe3Al0p75Si0p25_D03`; role: discovery; group: G16_Fe3SiAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A4a"}, {"multiplicity": 2, "occupancy": {"Fe": 1.0}, "type": "A8c"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Si": 0.25}, "type": "B4b"}]
- a = 10.8810 bohr (5.7580 A), Vegard estimate +-2%
- rationale: Fe3(Si(1-x)Al(x)) x=0.75: sp-sublattice electron-count tuning of D03 Fe3Si (Sendust-related chemistry) at fixed Fe content.
- hypothesis: Moment increases slightly and P_DOS becomes more negative as Al replaces Si (EF lowered); resistivity rises from sp-site CPA scattering.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_110; literature: S006 (Fe3Si endpoint)
- evidence: limited (S006); novelty: not_assessed
- intended role: high-frequency soft magnetic core / sensor layer (design intent); risks: Fe3Al-Fe3Si miscibility and ordering not computed

## 112. material_112 - CoMn2Ga (XA)

- key: `Co0.25000000Ga0.25000000Mn0.50000000|XA`; folder: `material_112_CoMn2Ga_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.9845 bohr (5.8127 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2CoGa, Zt=26.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_005;material_113; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 113. material_113 - CoMn2Si (XA)

- key: `Co0.25000000Mn0.50000000Si0.25000000|XA`; folder: `material_113_CoMn2Si_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.8025 bohr (5.7164 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2CoSi, Zt=27.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=3.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_112;material_114;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 114. material_114 - CoMn2Ge (XA)

- key: `Co0.25000000Ge0.25000000Mn0.50000000|XA`; folder: `material_114_CoMn2Ge_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 1.0}, "type": "Z"}]
- a = 10.9395 bohr (5.7890 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2CoGe, Zt=27.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=3.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_113;material_115;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 115. material_115 - CoMn2Al0.5Ga0.5 (XA)

- key: `Al0.12500000Co0.25000000Ga0.12500000Mn0.50000000|XA`; folder: `material_115_CoMn2Al0p5Ga0p5_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Ga": 0.5}, "type": "Z"}]
- a = 10.9733 bohr (5.8068 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2Co(Al0.5Ga0.5), Zt=26.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_114;material_116;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 116. material_116 - CoMn2Al0.75Si0.25 (XA)

- key: `Al0.18750000Co0.25000000Mn0.50000000Si0.06250000|XA`; folder: `material_116_CoMn2Al0p75Si0p25_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Si": 0.25}, "type": "Z"}]
- a = 10.9226 bohr (5.7800 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2Co(Al0.75Si0.25), Zt=26.25. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.25 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_115;material_117;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 117. material_117 - CoMn2Al0.5Si0.5 (XA)

- key: `Al0.12500000Co0.25000000Mn0.50000000Si0.12500000|XA`; folder: `material_117_CoMn2Al0p5Si0p5_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.8829 bohr (5.7590 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2Co(Al0.5Si0.5), Zt=26.50. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.50 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_116;material_118;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 118. material_118 - Co0.75Fe0.25Mn2Al (XA)

- key: `Al0.25000000Co0.18750000Fe0.06250000Mn0.50000000|XA`; folder: `material_118_Co0p75Fe0p25Mn2Al_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 0.75, "Fe": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9723 bohr (5.8063 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2(Co0.75Fe0.25)Al, Zt=25.75. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=1.75 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_117;material_119;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 119. material_119 - Co0.5Fe0.5Mn2Al (XA)

- key: `Al0.25000000Co0.12500000Fe0.12500000Mn0.50000000|XA`; folder: `material_119_Co0p5Fe0p5Mn2Al_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 0.5, "Fe": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9826 bohr (5.8117 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Mn2(Co0.5Fe0.5)Al, Zt=25.50. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=1.50 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_118;material_120;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 120. material_120 - CoFe0.25Mn1.75Al (XA)

- key: `Al0.25000000Co0.25000000Fe0.06250000Mn0.43750000|XA`; folder: `material_120_CoFe0p25Mn1p75Al_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9518 bohr (5.7954 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) (Mn0.75Fe0.25)MnCoAl, Zt=26.25. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.25 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_119;material_121;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 121. material_121 - CoFe0.5Mn1.5Al (XA)

- key: `Al0.25000000Co0.25000000Fe0.12500000Mn0.37500000|XA`; folder: `material_121_CoFe0p5Mn1p5Al_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9414 bohr (5.7900 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) (Mn0.5Fe0.5)MnCoAl, Zt=26.50. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=2.50 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_120;material_122;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 122. material_122 - CoFe2Si (XA)

- key: `Co0.25000000Fe0.50000000Si0.25000000|XA`; folder: `material_122_CoFe2Si_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7170 bohr (5.6712 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Fe2CoSi, Zt=29.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=5.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_210;material_121;material_123;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 123. material_123 - CoFe2Al (XA)

- key: `Al0.25000000Co0.25000000Fe0.50000000|XA`; folder: `material_123_CoFe2Al_XA`; role: discovery; group: G17_inverse_XA
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "X1"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "X2"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8791 bohr (5.7570 A), Vegard estimate +-2%
- rationale: Inverse (XA, Hg2CuTi-type) Fe2CoAl, Zt=28.00. Mn2CoAl is the verified spin-gapless reference (S005, S024: a=5.798 A, 2 muB, Tc 720 K); this member tests how sp/TM substitution shifts EF relative to the SGS/half-metal gaps.
- hypothesis: Ferrimagnetic Mn-Mn coupling (S022) with total moment |Zt-24|=4.00 muB and high |P_DOS| (>=0.8) persists.
- test: supported if converged SCF yields antiparallel Mn(X1)/Mn(X2) moments with |M_cell-(Zt-24)|<=0.2 muB and |P_DOS|>=0.8; partially_supported if ferrimagnetic order holds but |P_DOS|<0.8 or SP deviation >0.2; not_supported if a ferromagnetic or collapsed state results; inconclusive if SCF fails
- comparators: material_209;material_122;material_005; literature: S005/S024 (Mn2CoAl a=5.798 A, 2 muB, Tc 720 K)
- evidence: limited (S005;S019;S022;S024); novelty: not_assessed
- intended role: low-moment electrode / spin-filter or STO reference layer exploiting low magnetization (design intent); risks: ferrimagnetic state requires the initial potential to fall into antiparallel order; collinear zero-field start may converge to another state

## 124. material_124 - CoFeMnAl (Y)

- key: `Al0.25000000Co0.25000000Fe0.25000000Mn0.25000000|Y`; folder: `material_124_CoFeMnAl_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9207 bohr (5.7790 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeMnAl), Zt=27.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_278;material_006;material_125; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 125. material_125 - CoFeCrAl (Y)

- key: `Al0.25000000Co0.25000000Cr0.25000000Fe0.25000000|Y`; folder: `material_125_CoFeCrAl_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9056 bohr (5.7710 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeCrAl), Zt=26.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=2.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_277;material_124;material_126;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 126. material_126 - CoFeCrSi (Y)

- key: `Co0.25000000Cr0.25000000Fe0.25000000Si0.25000000|Y`; folder: `material_126_CoFeCrSi_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7444 bohr (5.6857 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeCrSi), Zt=27.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_125;material_127;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 127. material_127 - CoFeVSi (Y)

- key: `Co0.25000000Fe0.25000000Si0.25000000V0.25000000|Y`; folder: `material_127_CoFeVSi_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"V": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.9018 bohr (5.7690 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeVSi), Zt=26.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=2.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_126;material_128;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 128. material_128 - CoMnCrSi (Y)

- key: `Co0.25000000Cr0.25000000Mn0.25000000Si0.25000000|Y`; folder: `material_128_CoMnCrSi_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7871 bohr (5.7083 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoMnCrSi), Zt=26.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=2.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_127;material_129;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 129. material_129 - CoFeMnGe (Y)

- key: `Co0.25000000Fe0.25000000Ge0.25000000Mn0.25000000|Y`; folder: `material_129_CoFeMnGe_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Ge": 1.0}, "type": "Z"}]
- a = 10.8980 bohr (5.7670 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeMnGe), Zt=28.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=4.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_128;material_130;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 130. material_130 - CoFeMnGa (Y)

- key: `Co0.25000000Fe0.25000000Ga0.25000000Mn0.25000000|Y`; folder: `material_130_CoFeMnGa_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.9433 bohr (5.7909 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeMnGa), Zt=27.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_129;material_131;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 131. material_131 - CoFeMn0.5Cr0.5Si (Y)

- key: `Co0.25000000Cr0.12500000Fe0.25000000Mn0.12500000Si0.25000000|Y`; folder: `material_131_CoFeMn0p5Cr0p5Si_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7522 bohr (5.6898 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFe(Mn0.5Cr0.5)Si), Zt=27.50. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.50 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_130;material_132;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 132. material_132 - CoFeMnAl0.5Si0.5 (Y)

- key: `Al0.12500000Co0.25000000Fe0.25000000Mn0.25000000Si0.12500000|Y`; folder: `material_132_CoFeMnAl0p5Si0p5_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.8409 bohr (5.7368 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeMn(Al0.5Si0.5)), Zt=27.50. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.50 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_131;material_133;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 133. material_133 - CoFeMn0.5V0.5Si (Y)

- key: `Co0.25000000Fe0.25000000Mn0.12500000Si0.25000000V0.12500000|Y`; folder: `material_133_CoFeMn0p5V0p5Si_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 0.5, "V": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.8313 bohr (5.7317 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFe(Mn0.5V0.5)Si), Zt=27.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=3.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_132;material_134;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 134. material_134 - CoFeCrAl0.5Si0.5 (Y)

- key: `Al0.12500000Co0.25000000Cr0.25000000Fe0.25000000Si0.12500000|Y`; folder: `material_134_CoFeCrAl0p5Si0p5_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.8256 bohr (5.7287 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeCr(Al0.5Si0.5)), Zt=26.50. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=2.50 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_133;material_135;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 135. material_135 - CoFeTiSi (Y)

- key: `Co0.25000000Fe0.25000000Si0.25000000Ti0.25000000|Y`; folder: `material_135_CoFeTiSi_Y`; role: discovery; group: G18_quaternary_Y
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Ti": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Xp"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 11.1207 bohr (5.8848 A), Vegard estimate +-2%
- rationale: Equiatomic-type quaternary (LiMgPdSn / Y-type I: Co and Fe on the two X-type sites, CoFeTiSi), Zt=25.00. CoFeMnSi is the verified reference (S014: 3.7 muB/f.u., Tc 620 K, PCAR 0.64); Zt=26/28 members are SGS candidates by the Zt rule reported in the search lead (unverified), here tested directly.
- hypothesis: Total moment |M|=|Zt-24|=1.00 muB with |P_DOS|>=0.8 in the ordered Y-type arrangement.
- test: supported if converged SCF gives ||M_cell|-|Zt-24||<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_134;material_006; literature: S014 (CoFeMnSi)
- evidence: limited (S003;S014); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: Y-type site assignment (type I) is an assumption; S014 notes partial disorder; Ti member may be non-magnetic

## 136. material_136 - CoMnSb (C1B)

- key: `Co0.33333333Mn0.33333333Sb0.33333333|C1B`; folder: `material_136_CoMnSb_C1B`; role: preplanned_comparison; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2065 bohr (5.9302 A), Vegard estimate +-2%
- rationale: Half-Heusler CoMnSb (C1b with an empty 4d site), Zt=21.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (none substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_007;material_137; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: known_prior_art
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 137. material_137 - FeMnSb (C1B)

- key: `Fe0.33333333Mn0.33333333Sb0.33333333|C1B`; folder: `material_137_FeMnSb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2579 bohr (5.9574 A), Vegard estimate +-2%
- rationale: Half-Heusler FeMnSb (C1b with an empty 4d site), Zt=20.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (none substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=2.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_136;material_138;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 138. material_138 - Co0.25Ni0.75MnSb (C1B)

- key: `Co0.08333333Mn0.33333333Ni0.25000000Sb0.33333333|C1B`; folder: `material_138_Co0p25Ni0p75MnSb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.25, "Ni": 0.75}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1924 bohr (5.9228 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.75Co0.25)MnSb (C1b with an empty 4d site), Zt=21.75. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.75 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_137;material_139;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 139. material_139 - Co0.5Ni0.5MnSb (C1B)

- key: `Co0.16666667Mn0.33333333Ni0.16666667Sb0.33333333|C1B`; folder: `material_139_Co0p5Ni0p5MnSb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.5, "Ni": 0.5}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1971 bohr (5.9253 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.5Co0.5)MnSb (C1b with an empty 4d site), Zt=21.50. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.50 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_138;material_140;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 140. material_140 - Co0.75Ni0.25MnSb (C1B)

- key: `Co0.25000000Mn0.33333333Ni0.08333333Sb0.33333333|C1B`; folder: `material_140_Co0p75Ni0p25MnSb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.75, "Ni": 0.25}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2018 bohr (5.9277 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.25Co0.75)MnSb (C1b with an empty 4d site), Zt=21.25. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.25 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_139;material_141;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 141. material_141 - Ni0.5Fe0.5MnSb (C1B)

- key: `Fe0.16666667Mn0.33333333Ni0.16666667Sb0.33333333|C1B`; folder: `material_141_Ni0p5Fe0p5MnSb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.5, "Ni": 0.5}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2229 bohr (5.9389 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.5Fe0.5)MnSb (C1b with an empty 4d site), Zt=21.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_140;material_142;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 142. material_142 - NiFe0.25Mn0.75Sb (C1B)

- key: `Fe0.08333333Mn0.25000000Ni0.33333333Sb0.33333333|C1B`; folder: `material_142_NiFe0p25Mn0p75Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1747 bohr (5.9134 A), Vegard estimate +-2%
- rationale: Half-Heusler Ni(Mn0.75Fe0.25)Sb (C1b with an empty 4d site), Zt=22.25. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=4.25 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_141;material_143;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 143. material_143 - NiMn0.75Cr0.25Sb (C1B)

- key: `Cr0.08333333Mn0.25000000Ni0.33333333Sb0.33333333|C1B`; folder: `material_143_NiMn0p75Cr0p25Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1830 bohr (5.9178 A), Vegard estimate +-2%
- rationale: Half-Heusler Ni(Mn0.75Cr0.25)Sb (C1b with an empty 4d site), Zt=21.75. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.75 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_142;material_144;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 144. material_144 - NiMn0.75V0.25Sb (C1B)

- key: `Mn0.25000000Ni0.33333333Sb0.33333333V0.08333333|C1B`; folder: `material_144_NiMn0p75V0p25Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 0.75, "V": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2311 bohr (5.9432 A), Vegard estimate +-2%
- rationale: Half-Heusler Ni(Mn0.75V0.25)Sb (C1b with an empty 4d site), Zt=21.50. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.50 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_143;material_145;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 145. material_145 - NiMnSn0.25Sb0.75 (C1B)

- key: `Mn0.33333333Ni0.33333333Sb0.25000000Sn0.08333333|C1B`; folder: `material_145_NiMnSn0p25Sb0p75_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 0.75, "Sn": 0.25}, "type": "Z"}]
- a = 11.1877 bohr (5.9203 A), Vegard estimate +-2%
- rationale: Half-Heusler NiMn(Sb0.75Sn0.25) (C1b with an empty 4d site), Zt=21.75. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (sp-site substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.75 muB; P_DOS>=0.9 is lost (rigid shift) for sizeable sp substitution (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_144;material_146;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 146. material_146 - NiMnSn0.5Sb0.5 (C1B)

- key: `Mn0.33333333Ni0.33333333Sb0.16666667Sn0.16666667|C1B`; folder: `material_146_NiMnSn0p5Sb0p5_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 0.5, "Sn": 0.5}, "type": "Z"}]
- a = 11.1877 bohr (5.9203 A), Vegard estimate +-2%
- rationale: Half-Heusler NiMn(Sb0.5Sn0.5) (C1b with an empty 4d site), Zt=21.50. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (sp-site substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.50 muB; P_DOS>=0.9 is lost (rigid shift) for sizeable sp substitution (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_145;material_147;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 147. material_147 - NiMnSn0.75Sb0.25 (C1B)

- key: `Mn0.33333333Ni0.33333333Sb0.08333333Sn0.25000000|C1B`; folder: `material_147_NiMnSn0p75Sb0p25_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 0.25, "Sn": 0.75}, "type": "Z"}]
- a = 11.1877 bohr (5.9203 A), Vegard estimate +-2%
- rationale: Half-Heusler NiMn(Sb0.25Sn0.75) (C1b with an empty 4d site), Zt=21.25. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (sp-site substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.25 muB; P_DOS>=0.9 is lost (rigid shift) for sizeable sp substitution (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_146;material_148;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 148. material_148 - NiMnGe0.25Sb0.75 (C1B)

- key: `Ge0.08333333Mn0.33333333Ni0.33333333Sb0.25000000|C1B`; folder: `material_148_NiMnGe0p25Sb0p75_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Ge": 0.25, "Sb": 0.75}, "type": "Z"}]
- a = 11.1047 bohr (5.8763 A), Vegard estimate +-2%
- rationale: Half-Heusler NiMn(Sb0.75Ge0.25) (C1b with an empty 4d site), Zt=21.75. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (sp-site substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.75 muB; P_DOS>=0.9 is lost (rigid shift) for sizeable sp substitution (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_147;material_149;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 149. material_149 - Ni0.75MnPt0.25Sb (C1B)

- key: `Mn0.33333333Ni0.25000000Pt0.08333333Sb0.33333333|C1B`; folder: `material_149_Ni0p75MnPt0p25Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 0.75, "Pt": 0.25}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2827 bohr (5.9706 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.75Pt0.25)MnSb (C1b with an empty 4d site), Zt=22.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=4.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_148;material_150;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 150. material_150 - Ni0.75MnPd0.25Sb (C1B)

- key: `Mn0.33333333Ni0.25000000Pd0.08333333Sb0.33333333|C1B`; folder: `material_150_Ni0p75MnPd0p25Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 0.75, "Pd": 0.25}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2688 bohr (5.9632 A), Vegard estimate +-2%
- rationale: Half-Heusler (Ni0.75Pd0.25)MnSb (C1b with an empty 4d site), Zt=22.00. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=4.00 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_149;material_151;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 151. material_151 - Co0.75MnPt0.25Sb (C1B)

- key: `Co0.25000000Mn0.33333333Pt0.08333333Sb0.33333333|C1B`; folder: `material_151_Co0p75MnPt0p25Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.75, "Pt": 0.25}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.2966 bohr (5.9779 A), Vegard estimate +-2%
- rationale: Half-Heusler (Co0.75Pt0.25)MnSb (C1b with an empty 4d site), Zt=21.25. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.25 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_150;material_152;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 152. material_152 - CoFe0.25Mn0.75Sb (C1B)

- key: `Co0.33333333Fe0.08333333Mn0.25000000Sb0.33333333|C1B`; folder: `material_152_CoFe0p25Mn0p75Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1936 bohr (5.9234 A), Vegard estimate +-2%
- rationale: Half-Heusler Co(Mn0.75Fe0.25)Sb (C1b with an empty 4d site), Zt=21.25. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=3.25 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_151;material_153;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 153. material_153 - CoMnSn0.25Sb0.75 (C1B)

- key: `Co0.33333333Mn0.33333333Sb0.25000000Sn0.08333333|C1B`; folder: `material_153_CoMnSn0p25Sb0p75_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 0.75, "Sn": 0.25}, "type": "Z"}]
- a = 11.2065 bohr (5.9302 A), Vegard estimate +-2%
- rationale: Half-Heusler CoMn(Sb0.75Sn0.25) (C1b with an empty 4d site), Zt=20.75. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (sp-site substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=2.75 muB; P_DOS>=0.9 is lost (rigid shift) for sizeable sp substitution (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_152;material_154;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 154. material_154 - NiFe0.1Mn0.9Sb (C1B)

- key: `Fe0.03333333Mn0.30000000Ni0.33333333Sb0.33333333|C1B`; folder: `material_154_NiFe0p1Mn0p9Sb_C1B`; role: discovery; group: G19_halfHeusler_C1b
- occupancy: [{"multiplicity": 1, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.1, "Mn": 0.9}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Vc": 1.0}, "type": "Vc"}, {"multiplicity": 1, "occupancy": {"Sb": 1.0}, "type": "Z"}]
- a = 11.1825 bohr (5.9175 A), Vegard estimate +-2%
- rationale: Half-Heusler Ni(Mn0.9Fe0.1)Sb (C1b with an empty 4d site), Zt=22.10. S009 states TM substitution preserves the C1b gap whereas sp-site substitution shifts bands nearly rigidly and destroys half-metallicity; this member (transition-metal substitution) tests that statement under CPA.
- hypothesis: Moment follows Zt-18=4.10 muB; P_DOS>=0.9 is retained (S009).
- test: supported if converged SCF gives |M_cell-(Zt-18)|<=0.15 muB and P_DOS>=0.90; partially_supported if one condition holds; not_supported if neither; inconclusive if SCF/DOS missing
- comparators: material_153;material_007; literature: S009 (C1b gap origin and substitution rules)
- evidence: limited (S009); novelty: not_assessed
- intended role: MTJ / spin-valve electrode; Pt/Pd variants as SOT-adjacent electrode (design intent); risks: Sb toxicity handling; vacancy-site occupancy disorder not modeled; Pt/Pd cost

## 155. material_155 - Co47Fe47V6 (A2)

- key: `Co0.47000000Fe0.47000000V0.06000000|A2`; folder: `material_155_Co47Fe47V6_A2`; role: discovery; group: G20_FeCo_V
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "V": 0.06}, "type": "XX"}]
- a = 5.3797 bohr (2.8468 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47V6: V additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by V.
- hypothesis: Moment per atom decreases with V content (dilution, with possible antiparallel V) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 156. material_156 - Co49Fe49Cr2 (A2)

- key: `Co0.49000000Cr0.02000000Fe0.49000000|A2`; folder: `material_156_Co49Fe49Cr2_A2`; role: discovery; group: G20_FeCo_Cr
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Cr": 0.02, "Fe": 0.49}, "type": "XX"}]
- a = 5.3565 bohr (2.8346 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Cr2: Cr additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Cr.
- hypothesis: Moment per atom decreases with Cr content (dilution, with possible antiparallel Cr) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_157;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 157. material_157 - Co47Fe47Cr6 (A2)

- key: `Co0.47000000Cr0.06000000Fe0.47000000|A2`; folder: `material_157_Co47Fe47Cr6_A2`; role: discovery; group: G20_FeCo_Cr
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Cr": 0.06, "Fe": 0.47}, "type": "XX"}]
- a = 5.3605 bohr (2.8366 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Cr6: Cr additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Cr.
- hypothesis: Moment per atom decreases with Cr content (dilution, with possible antiparallel Cr) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_156;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 158. material_158 - Co49Fe49Mn2 (A2)

- key: `Co0.49000000Fe0.49000000Mn0.02000000|A2`; folder: `material_158_Co49Fe49Mn2_A2`; role: discovery; group: G20_FeCo_Mn
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Mn": 0.02}, "type": "XX"}]
- a = 5.3572 bohr (2.8349 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Mn2: Mn additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Mn.
- hypothesis: Moment per atom decreases with Mn content (dilution, with possible antiparallel Mn) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_159;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 159. material_159 - Co47Fe47Mn6 (A2)

- key: `Co0.47000000Fe0.47000000Mn0.06000000|A2`; folder: `material_159_Co47Fe47Mn6_A2`; role: discovery; group: G20_FeCo_Mn
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Mn": 0.06}, "type": "XX"}]
- a = 5.3623 bohr (2.8376 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Mn6: Mn additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Mn.
- hypothesis: Moment per atom decreases with Mn content (dilution, with possible antiparallel Mn) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_158;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 160. material_160 - Co49Fe49Al2 (A2)

- key: `Al0.02000000Co0.49000000Fe0.49000000|A2`; folder: `material_160_Co49Fe49Al2_A2`; role: discovery; group: G20_FeCo_Al
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.02, "Co": 0.49, "Fe": 0.49}, "type": "XX"}]
- a = 5.3606 bohr (2.8367 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Al2: Al additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Al.
- hypothesis: Moment per atom decreases with Al content (dilution, weakly polarized Al) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_161;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 161. material_161 - Co47Fe47Al6 (A2)

- key: `Al0.06000000Co0.47000000Fe0.47000000|A2`; folder: `material_161_Co47Fe47Al6_A2`; role: discovery; group: G20_FeCo_Al
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.06, "Co": 0.47, "Fe": 0.47}, "type": "XX"}]
- a = 5.3726 bohr (2.8431 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Al6: Al additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Al.
- hypothesis: Moment per atom decreases with Al content (dilution, weakly polarized Al) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_160;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 162. material_162 - Co49Fe49Si2 (A2)

- key: `Co0.49000000Fe0.49000000Si0.02000000|A2`; folder: `material_162_Co49Fe49Si2_A2`; role: discovery; group: G20_FeCo_Si
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Si": 0.02}, "type": "XX"}]
- a = 5.3540 bohr (2.8332 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Si2: Si additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Si.
- hypothesis: Moment per atom decreases with Si content (dilution, weakly polarized Si) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_163;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 163. material_163 - Co47Fe47Si6 (A2)

- key: `Co0.47000000Fe0.47000000Si0.06000000|A2`; folder: `material_163_Co47Fe47Si6_A2`; role: discovery; group: G20_FeCo_Si
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Si": 0.06}, "type": "XX"}]
- a = 5.3529 bohr (2.8327 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Si6: Si additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Si.
- hypothesis: Moment per atom decreases with Si content (dilution, weakly polarized Si) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_162;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 164. material_164 - Co49Fe49Ni2 (A2)

- key: `Co0.49000000Fe0.49000000Ni0.02000000|A2`; folder: `material_164_Co49Fe49Ni2_A2`; role: discovery; group: G20_FeCo_Ni
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Ni": 0.02}, "type": "XX"}]
- a = 5.3531 bohr (2.8327 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Ni2: Ni additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ni.
- hypothesis: Moment per atom decreases with Ni content (dilution, weakly polarized Ni) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_165;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 165. material_165 - Co47Fe47Ni6 (A2)

- key: `Co0.47000000Fe0.47000000Ni0.06000000|A2`; folder: `material_165_Co47Fe47Ni6_A2`; role: discovery; group: G20_FeCo_Ni
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Ni": 0.06}, "type": "XX"}]
- a = 5.3501 bohr (2.8312 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Ni6: Ni additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ni.
- hypothesis: Moment per atom decreases with Ni content (dilution, weakly polarized Ni) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_164;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 166. material_166 - Co49Fe49Mo2 (A2)

- key: `Co0.49000000Fe0.49000000Mo0.02000000|A2`; folder: `material_166_Co49Fe49Mo2_A2`; role: discovery; group: G20_FeCo_Mo
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Mo": 0.02}, "type": "XX"}]
- a = 5.3675 bohr (2.8404 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Mo2: Mo additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Mo.
- hypothesis: Moment per atom decreases with Mo content (dilution, with possible antiparallel Mo) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_167;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 167. material_167 - Co47Fe47Mo6 (A2)

- key: `Co0.47000000Fe0.47000000Mo0.06000000|A2`; folder: `material_167_Co47Fe47Mo6_A2`; role: discovery; group: G20_FeCo_Mo
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Mo": 0.06}, "type": "XX"}]
- a = 5.3932 bohr (2.8540 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Mo6: Mo additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Mo.
- hypothesis: Moment per atom decreases with Mo content (dilution, with possible antiparallel Mo) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_166;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 168. material_168 - Co49Fe49W2 (A2)

- key: `Co0.49000000Fe0.49000000W0.02000000|A2`; folder: `material_168_Co49Fe49W2_A2`; role: discovery; group: G20_FeCo_W
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "W": 0.02}, "type": "XX"}]
- a = 5.3681 bohr (2.8407 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49W2: W additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by W.
- hypothesis: Moment per atom decreases with W content (dilution, with possible antiparallel W) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_169;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 169. material_169 - Co47Fe47W6 (A2)

- key: `Co0.47000000Fe0.47000000W0.06000000|A2`; folder: `material_169_Co47Fe47W6_A2`; role: discovery; group: G20_FeCo_W
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "W": 0.06}, "type": "XX"}]
- a = 5.3950 bohr (2.8549 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47W6: W additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by W.
- hypothesis: Moment per atom decreases with W content (dilution, with possible antiparallel W) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_168;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 170. material_170 - Co49Fe49Ti2 (A2)

- key: `Co0.49000000Fe0.49000000Ti0.02000000|A2`; folder: `material_170_Co49Fe49Ti2_A2`; role: discovery; group: G20_FeCo_Ti
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Ti": 0.02}, "type": "XX"}]
- a = 5.3722 bohr (2.8428 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Ti2: Ti additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ti.
- hypothesis: Moment per atom decreases with Ti content (dilution, with possible antiparallel Ti) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_171;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 171. material_171 - Co47Fe47Ti6 (A2)

- key: `Co0.47000000Fe0.47000000Ti0.06000000|A2`; folder: `material_171_Co47Fe47Ti6_A2`; role: discovery; group: G20_FeCo_Ti
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Ti": 0.06}, "type": "XX"}]
- a = 5.4070 bohr (2.8613 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Ti6: Ti additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ti.
- hypothesis: Moment per atom decreases with Ti content (dilution, with possible antiparallel Ti) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_170;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 172. material_172 - Co49Fe49Cu2 (A2)

- key: `Co0.49000000Cu0.02000000Fe0.49000000|A2`; folder: `material_172_Co49Fe49Cu2_A2`; role: discovery; group: G20_FeCo_Cu
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Cu": 0.02, "Fe": 0.49}, "type": "XX"}]
- a = 5.3554 bohr (2.8340 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Cu2: Cu additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Cu.
- hypothesis: Moment per atom decreases with Cu content (dilution, weakly polarized Cu) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_173;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 173. material_173 - Co47Fe47Cu6 (A2)

- key: `Co0.47000000Cu0.06000000Fe0.47000000|A2`; folder: `material_173_Co47Fe47Cu6_A2`; role: discovery; group: G20_FeCo_Cu
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Cu": 0.06, "Fe": 0.47}, "type": "XX"}]
- a = 5.3571 bohr (2.8348 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Cu6: Cu additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Cu.
- hypothesis: Moment per atom decreases with Cu content (dilution, weakly polarized Cu) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_172;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 174. material_174 - Co49Fe49Ga2 (A2)

- key: `Co0.49000000Fe0.49000000Ga0.02000000|A2`; folder: `material_174_Co49Fe49Ga2_A2`; role: discovery; group: G20_FeCo_Ga
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Ga": 0.02}, "type": "XX"}]
- a = 5.3616 bohr (2.8372 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Ga2: Ga additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ga.
- hypothesis: Moment per atom decreases with Ga content (dilution, weakly polarized Ga) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_175;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 175. material_175 - Co47Fe47Ga6 (A2)

- key: `Co0.47000000Fe0.47000000Ga0.06000000|A2`; folder: `material_175_Co47Fe47Ga6_A2`; role: discovery; group: G20_FeCo_Ga
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Ga": 0.06}, "type": "XX"}]
- a = 5.3755 bohr (2.8446 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Ga6: Ga additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ga.
- hypothesis: Moment per atom decreases with Ga content (dilution, weakly polarized Ga) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_174;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 176. material_176 - Co49Fe49Ge2 (A2)

- key: `Co0.49000000Fe0.49000000Ge0.02000000|A2`; folder: `material_176_Co49Fe49Ge2_A2`; role: discovery; group: G20_FeCo_Ge
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Ge": 0.02}, "type": "XX"}]
- a = 5.3597 bohr (2.8362 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Ge2: Ge additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ge.
- hypothesis: Moment per atom decreases with Ge content (dilution, weakly polarized Ge) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_177;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 177. material_177 - Co47Fe47Ge6 (A2)

- key: `Co0.47000000Fe0.47000000Ge0.06000000|A2`; folder: `material_177_Co47Fe47Ge6_A2`; role: discovery; group: G20_FeCo_Ge
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Ge": 0.06}, "type": "XX"}]
- a = 5.3698 bohr (2.8416 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Ge6: Ge additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Ge.
- hypothesis: Moment per atom decreases with Ge content (dilution, weakly polarized Ge) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_176;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 178. material_178 - Co49Fe49Pd2 (A2)

- key: `Co0.49000000Fe0.49000000Pd0.02000000|A2`; folder: `material_178_Co49Fe49Pd2_A2`; role: discovery; group: G20_FeCo_Pd
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Pd": 0.02}, "type": "XX"}]
- a = 5.3640 bohr (2.8385 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Pd2: Pd additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Pd.
- hypothesis: Moment per atom decreases with Pd content (dilution, weakly polarized Pd) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_179;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 179. material_179 - Co47Fe47Pd6 (A2)

- key: `Co0.47000000Fe0.47000000Pd0.06000000|A2`; folder: `material_179_Co47Fe47Pd6_A2`; role: discovery; group: G20_FeCo_Pd
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Pd": 0.06}, "type": "XX"}]
- a = 5.3826 bohr (2.8484 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Pd6: Pd additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Pd.
- hypothesis: Moment per atom decreases with Pd content (dilution, weakly polarized Pd) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_178;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 180. material_180 - Co49Fe49Pt2 (A2)

- key: `Co0.49000000Fe0.49000000Pt0.02000000|A2`; folder: `material_180_Co49Fe49Pt2_A2`; role: discovery; group: G20_FeCo_Pt
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.49, "Fe": 0.49, "Pt": 0.02}, "type": "XX"}]
- a = 5.3658 bohr (2.8395 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe49Co49Pt2: Pt additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Pt.
- hypothesis: Moment per atom decreases with Pt content (dilution, weakly polarized Pt) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_181;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 181. material_181 - Co47Fe47Pt6 (A2)

- key: `Co0.47000000Fe0.47000000Pt0.06000000|A2`; folder: `material_181_Co47Fe47Pt6_A2`; role: discovery; group: G20_FeCo_Pt
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.47, "Fe": 0.47, "Pt": 0.06}, "type": "XX"}]
- a = 5.3882 bohr (2.8513 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe47Co47Pt6: Pt additions to equiatomic FeCo are used for ductility/resistivity (V in Hiperco-type alloys, search lead only). Paired y=2/6 points measure the per-at.% moment dilution and the change of CPA residual resistivity caused by Pt.
- hypothesis: Moment per atom decreases with Pt content (dilution, weakly polarized Pt) while resistivity rises; Tc(tc) remains > 1000 K at y=2.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_180;material_008; literature: S018 (CPA disorder in Fe-Co minority channel)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: high-saturation soft-magnetic core / write-head pole / high-frequency inductor layer (design intent); risks: A2 CPA ignores B2 ordering of FeCo; mean-field Tc of FeCo exceeds the bcc-fcc transition so only relative trends are meaningful

## 182. material_182 - Fe68Co28V4 (A2)

- key: `Co0.28000000Fe0.68000000V0.04000000|A2`; folder: `material_182_Fe68Co28V4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "V": 0.04}, "type": "XX"}]
- a = 5.3884 bohr (2.8514 A), Vegard estimate +-2%
- rationale: Fe68Co28V4: addition of V to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47V6/Fe49Co49V2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28V4 exceeds that of the equiatomic Fe47Co47V6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_183;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 183. material_183 - Fe68Co28Cr4 (A2)

- key: `Co0.28000000Cr0.04000000Fe0.68000000|A2`; folder: `material_183_Fe68Co28Cr4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Cr": 0.04, "Fe": 0.68}, "type": "XX"}]
- a = 5.3757 bohr (2.8447 A), Vegard estimate +-2%
- rationale: Fe68Co28Cr4: addition of Cr to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Cr6/Fe49Co49Cr2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Cr4 exceeds that of the equiatomic Fe47Co47Cr6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_182;material_184;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 184. material_184 - Fe68Co28Mn4 (A2)

- key: `Co0.28000000Fe0.68000000Mn0.04000000|A2`; folder: `material_184_Fe68Co28Mn4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "Mn": 0.04}, "type": "XX"}]
- a = 5.3769 bohr (2.8453 A), Vegard estimate +-2%
- rationale: Fe68Co28Mn4: addition of Mn to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Mn6/Fe49Co49Mn2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Mn4 exceeds that of the equiatomic Fe47Co47Mn6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_183;material_185;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 185. material_185 - Fe68Co28Al4 (A2)

- key: `Al0.04000000Co0.28000000Fe0.68000000|A2`; folder: `material_185_Fe68Co28Al4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.04, "Co": 0.28, "Fe": 0.68}, "type": "XX"}]
- a = 5.3838 bohr (2.8490 A), Vegard estimate +-2%
- rationale: Fe68Co28Al4: addition of Al to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Al6/Fe49Co49Al2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Al4 exceeds that of the equiatomic Fe47Co47Al6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_184;material_186;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 186. material_186 - Fe68Co28Si4 (A2)

- key: `Co0.28000000Fe0.68000000Si0.04000000|A2`; folder: `material_186_Fe68Co28Si4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "Si": 0.04}, "type": "XX"}]
- a = 5.3707 bohr (2.8421 A), Vegard estimate +-2%
- rationale: Fe68Co28Si4: addition of Si to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Si6/Fe49Co49Si2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Si4 exceeds that of the equiatomic Fe47Co47Si6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_185;material_187;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 187. material_187 - Fe68Co28Ni4 (A2)

- key: `Co0.28000000Fe0.68000000Ni0.04000000|A2`; folder: `material_187_Fe68Co28Ni4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "Ni": 0.04}, "type": "XX"}]
- a = 5.3688 bohr (2.8411 A), Vegard estimate +-2%
- rationale: Fe68Co28Ni4: addition of Ni to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Ni6/Fe49Co49Ni2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Ni4 exceeds that of the equiatomic Fe47Co47Ni6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_186;material_188;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 188. material_188 - Fe68Co28Pt4 (A2)

- key: `Co0.28000000Fe0.68000000Pt0.04000000|A2`; folder: `material_188_Fe68Co28Pt4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "Pt": 0.04}, "type": "XX"}]
- a = 5.3941 bohr (2.8544 A), Vegard estimate +-2%
- rationale: Fe68Co28Pt4: addition of Pt to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Pt6/Fe49Co49Pt2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Pt4 exceeds that of the equiatomic Fe47Co47Pt6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_187;material_189;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 189. material_189 - Fe68Co28Pd4 (A2)

- key: `Co0.28000000Fe0.68000000Pd0.04000000|A2`; folder: `material_189_Fe68Co28Pd4_A2`; role: discovery; group: G20_Fe70Co30_M
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.28, "Fe": 0.68, "Pd": 0.04}, "type": "XX"}]
- a = 5.3904 bohr (2.8525 A), Vegard estimate +-2%
- rationale: Fe68Co28Pd4: addition of Pd to the Slater-Pauling-maximum region (~30 at.% Co, search lead) rather than to equiatomic FeCo; compared with Fe47Co47Pd6/Fe49Co49Pd2 to check whether the moment maximum survives alloying.
- hypothesis: Moment per atom of Fe68Co28Pd4 exceeds that of the equiatomic Fe47Co47Pd6 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_188;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: highest-moment soft magnetic pole/core material (design intent); risks: SP maximum position is a search lead, not verified

## 190. material_190 - Fe60Co30Ni10 (A2)

- key: `Co0.30000000Fe0.60000000Ni0.10000000|A2`; folder: `material_190_Fe60Co30Ni10_A2`; role: discovery; group: G20_FeCoNi_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.3, "Fe": 0.6, "Ni": 0.1}, "type": "XX"}]
- a = 5.3601 bohr (2.8364 A), Vegard estimate +-2%
- rationale: bcc Fe0.6Co0.3Ni0.1: Ni-containing bcc FeCo (soft magnet with lower magnetostriction expected, unverified) as the bcc counterpart of the fcc FeCoNi family.
- hypothesis: Moment per atom stays >= 2.0 muB and resistivity remains below 15 muOhm cm (weak Ni scattering in the majority channel).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_191;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive or write-head use (design intent only); risks: bcc stability at 10-20% Ni uncertain (fcc competition); A2 random model only

## 191. material_191 - Fe50Co40Ni10 (A2)

- key: `Co0.40000000Fe0.50000000Ni0.10000000|A2`; folder: `material_191_Fe50Co40Ni10_A2`; role: discovery; group: G20_FeCoNi_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.4, "Fe": 0.5, "Ni": 0.1}, "type": "XX"}]
- a = 5.3514 bohr (2.8319 A), Vegard estimate +-2%
- rationale: bcc Fe0.5Co0.4Ni0.1: Ni-containing bcc FeCo (soft magnet with lower magnetostriction expected, unverified) as the bcc counterpart of the fcc FeCoNi family.
- hypothesis: Moment per atom stays >= 2.0 muB and resistivity remains below 15 muOhm cm (weak Ni scattering in the majority channel).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_208;material_190;material_192;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive or write-head use (design intent only); risks: bcc stability at 10-20% Ni uncertain (fcc competition); A2 random model only

## 192. material_192 - Co40Fe40Ni20 (A2)

- key: `Co0.40000000Fe0.40000000Ni0.20000000|A2`; folder: `material_192_Co40Fe40Ni20_A2`; role: discovery; group: G20_FeCoNi_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.4, "Fe": 0.4, "Ni": 0.2}, "type": "XX"}]
- a = 5.3396 bohr (2.8256 A), Vegard estimate +-2%
- rationale: bcc Co0.4Fe0.4Ni0.2: Ni-containing bcc FeCo (soft magnet with lower magnetostriction expected, unverified) as the bcc counterpart of the fcc FeCoNi family.
- hypothesis: Moment per atom stays >= 2.0 muB and resistivity remains below 15 muOhm cm (weak Ni scattering in the majority channel).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_191;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive or write-head use (design intent only); risks: bcc stability at 10-20% Ni uncertain (fcc competition); A2 random model only

## 193. material_193 - Fe85Si10Al5 (A2)

- key: `Al0.05000000Fe0.85000000Si0.10000000|A2`; folder: `material_193_Fe85Si10Al5_A2`; role: discovery; group: G20_FeSiAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.05, "Fe": 0.85, "Si": 0.1}, "type": "XX"}]
- a = 5.4032 bohr (2.8592 A), Vegard estimate +-2%
- rationale: Sendust-like Fe85Si10Al5 (A2 model): high-resistivity Fe-Si-Al soft magnet chemistry modeled in the disordered bcc limit (real Sendust is D03-ordered; ordering not modeled).
- hypothesis: Resistivity exceeds 30 muOhm cm while the moment stays >= 1.8 muB/atom.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_194;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: high-frequency soft magnetic core (design intent); risks: D03 ordering of real Sendust neglected (A2 random model); estimated lattice

## 194. material_194 - Fe80Co10Al5Si5 (A2)

- key: `Al0.05000000Co0.10000000Fe0.80000000Si0.05000000|A2`; folder: `material_194_Fe80Co10Al5Si5_A2`; role: discovery; group: G20_FeSiAl
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.05, "Co": 0.1, "Fe": 0.8, "Si": 0.05}, "type": "XX"}]
- a = 5.3982 bohr (2.8566 A), Vegard estimate +-2%
- rationale: Co-modified Sendust-like Fe80Co10Si5Al5: high-resistivity Fe-Si-Al soft magnet chemistry modeled in the disordered bcc limit (real Sendust is D03-ordered; ordering not modeled).
- hypothesis: Resistivity exceeds 30 muOhm cm while the moment stays >= 1.8 muB/atom.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_193;material_008; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S006); novelty: not_assessed
- intended role: high-frequency soft magnetic core (design intent); risks: D03 ordering of real Sendust neglected (A2 random model); estimated lattice

## 195. material_195 - Fe50Co46V4 (B2)

- key: `Co0.46000000Fe0.50000000V0.04000000|B2`; folder: `material_195_Fe50Co46V4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "V": 0.08}, "type": "B"}]
- a = 5.3730 bohr (2.8433 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by V (Fe50Co46V4): ordered counterpart of the A2 FeCo-V series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46V4 has moment per atom >= the A2 Fe49Co49V2 partner and lower resistivity than the A2 Fe47Co47V6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_196; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 196. material_196 - Fe50Co46Cr4 (B2)

- key: `Co0.46000000Cr0.04000000Fe0.50000000|B2`; folder: `material_196_Fe50Co46Cr4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Cr": 0.08}, "type": "B"}]
- a = 5.3602 bohr (2.8365 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Cr (Fe50Co46Cr4): ordered counterpart of the A2 FeCo-Cr series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Cr4 has moment per atom >= the A2 Fe49Co49Cr2 partner and lower resistivity than the A2 Fe47Co47Cr6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_195;material_197; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 197. material_197 - Fe50Co46Mn4 (B2)

- key: `Co0.46000000Fe0.50000000Mn0.04000000|B2`; folder: `material_197_Fe50Co46Mn4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Mn": 0.08}, "type": "B"}]
- a = 5.3615 bohr (2.8372 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Mn (Fe50Co46Mn4): ordered counterpart of the A2 FeCo-Mn series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Mn4 has moment per atom >= the A2 Fe49Co49Mn2 partner and lower resistivity than the A2 Fe47Co47Mn6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_196;material_198; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 198. material_198 - Fe50Co46Al4 (B2)

- key: `Al0.04000000Co0.46000000Fe0.50000000|B2`; folder: `material_198_Fe50Co46Al4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.08, "Co": 0.92}, "type": "B"}]
- a = 5.3684 bohr (2.8408 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Al (Fe50Co46Al4): ordered counterpart of the A2 FeCo-Al series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Al4 has moment per atom >= the A2 Fe49Co49Al2 partner and lower resistivity than the A2 Fe47Co47Al6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_197;material_199; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 199. material_199 - Fe50Co46Si4 (B2)

- key: `Co0.46000000Fe0.50000000Si0.04000000|B2`; folder: `material_199_Fe50Co46Si4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Si": 0.08}, "type": "B"}]
- a = 5.3552 bohr (2.8339 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Si (Fe50Co46Si4): ordered counterpart of the A2 FeCo-Si series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Si4 has moment per atom >= the A2 Fe49Co49Si2 partner and lower resistivity than the A2 Fe47Co47Si6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_198;material_200; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 200. material_200 - Fe50Co46Ga4 (B2)

- key: `Co0.46000000Fe0.50000000Ga0.04000000|B2`; folder: `material_200_Fe50Co46Ga4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Ga": 0.08}, "type": "B"}]
- a = 5.3702 bohr (2.8418 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Ga (Fe50Co46Ga4): ordered counterpart of the A2 FeCo-Ga series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Ga4 has moment per atom >= the A2 Fe49Co49Ga2 partner and lower resistivity than the A2 Fe47Co47Ga6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_199;material_201; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 201. material_201 - Fe50Co46Ni4 (B2)

- key: `Co0.46000000Fe0.50000000Ni0.04000000|B2`; folder: `material_201_Fe50Co46Ni4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Ni": 0.08}, "type": "B"}]
- a = 5.3533 bohr (2.8329 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Ni (Fe50Co46Ni4): ordered counterpart of the A2 FeCo-Ni series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Ni4 has moment per atom >= the A2 Fe49Co49Ni2 partner and lower resistivity than the A2 Fe47Co47Ni6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_200;material_202; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 202. material_202 - Fe50Co46Pt4 (B2)

- key: `Co0.46000000Fe0.50000000Pt0.04000000|B2`; folder: `material_202_Fe50Co46Pt4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Pt": 0.08}, "type": "B"}]
- a = 5.3788 bohr (2.8463 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Pt (Fe50Co46Pt4): ordered counterpart of the A2 FeCo-Pt series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Pt4 has moment per atom >= the A2 Fe49Co49Pt2 partner and lower resistivity than the A2 Fe47Co47Pt6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_201;material_203; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 203. material_203 - Fe50Co46Pd4 (B2)

- key: `Co0.46000000Fe0.50000000Pd0.04000000|B2`; folder: `material_203_Fe50Co46Pd4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Pd": 0.08}, "type": "B"}]
- a = 5.3750 bohr (2.8443 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Pd (Fe50Co46Pd4): ordered counterpart of the A2 FeCo-Pd series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Pd4 has moment per atom >= the A2 Fe49Co49Pd2 partner and lower resistivity than the A2 Fe47Co47Pd6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_202;material_204; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 204. material_204 - Fe50Co46Ti4 (B2)

- key: `Co0.46000000Fe0.50000000Ti0.04000000|B2`; folder: `material_204_Fe50Co46Ti4_B2`; role: discovery; group: G21_B2_FeCo_M_onCo
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.92, "Ti": 0.08}, "type": "B"}]
- a = 5.3914 bohr (2.8530 A), Vegard estimate +-2%
- rationale: B2-ordered FeCo with 8% of the Co sublattice replaced by Ti (Fe50Co46Ti4): ordered counterpart of the A2 FeCo-Ti series; tests whether site-selective substitution on Co sites keeps the higher B2 moment/polarization.
- hypothesis: B2 Fe50Co46Ti4 has moment per atom >= the A2 Fe49Co49Ti2 partner and lower resistivity than the A2 Fe47Co47Ti6 partner (ordering reduces scattering).
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_203; literature: S018 (CPA, order effects in Fe-Co)
- evidence: limited (S012;S018); novelty: not_assessed
- intended role: soft magnetic / MTJ CoFe-type electrode (design intent); risks: site preference of M on the Co sublattice assumed, not computed; B2 order assumed perfect

## 205. material_205 - Co50Fe46V4 (B2)

- key: `Co0.50000000Fe0.46000000V0.04000000|B2`; folder: `material_205_Co50Fe46V4_B2`; role: discovery; group: G21_B2_FeCo_M_onFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.92, "V": 0.08}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "B"}]
- a = 5.3696 bohr (2.8415 A), Vegard estimate +-2%
- rationale: B2 FeCo with V on the Fe sublattice (Fe46Co50V4): site-preference contrast to the Co-site variant of the same nominal addition.
- hypothesis: Total moment differs by >0.05 muB/atom from the Co-site variant, demonstrating site sensitivity of V.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_206; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive devices (design intent only); risks: energetic site preference not computed (raw energies of different compositions are not compared)

## 206. material_206 - Co50Fe46Mn4 (B2)

- key: `Co0.50000000Fe0.46000000Mn0.04000000|B2`; folder: `material_206_Co50Fe46Mn4_B2`; role: discovery; group: G21_B2_FeCo_M_onFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.92, "Mn": 0.08}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "B"}]
- a = 5.3580 bohr (2.8354 A), Vegard estimate +-2%
- rationale: B2 FeCo with Mn on the Fe sublattice (Fe46Co50Mn4): site-preference contrast to the Co-site variant of the same nominal addition.
- hypothesis: Total moment differs by >0.05 muB/atom from the Co-site variant, demonstrating site sensitivity of Mn.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_205;material_207; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive devices (design intent only); risks: energetic site preference not computed (raw energies of different compositions are not compared)

## 207. material_207 - Co50Fe46Al4 (B2)

- key: `Al0.04000000Co0.50000000Fe0.46000000|B2`; folder: `material_207_Co50Fe46Al4_B2`; role: discovery; group: G21_B2_FeCo_M_onFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.08, "Fe": 0.92}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 1.0}, "type": "B"}]
- a = 5.3649 bohr (2.8390 A), Vegard estimate +-2%
- rationale: B2 FeCo with Al on the Fe sublattice (Fe46Co50Al4): site-preference contrast to the Co-site variant of the same nominal addition.
- hypothesis: Total moment differs by >0.05 muB/atom from the Co-site variant, demonstrating site sensitivity of Al.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_206; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: soft magnetic layer for inductive devices (design intent only); risks: energetic site preference not computed (raw energies of different compositions are not compared)

## 208. material_208 - Fe50Co40Ni10 (B2)

- key: `Co0.40000000Fe0.50000000Ni0.10000000|B2`; folder: `material_208_Fe50Co40Ni10_B2`; role: preplanned_comparison; group: G21_B2_FeCoNi
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.8, "Ni": 0.2}, "type": "B"}]
- a = 5.3514 bohr (2.8319 A), Vegard estimate +-2%
- rationale: B2 Fe50Co40Ni10 (Ni on Co sublattice): ordered partner of A2 Fe50Co40Ni10.
- hypothesis: B2 ordering raises moment and lowers resistivity relative to the A2 partner.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_191; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S018); novelty: not_assessed
- intended role: soft magnetic layer for inductive devices (design intent only); risks: B2 ordering energetics and Ni site preference not computed

## 209. material_209 - CoFe2Al (B2)

- key: `Al0.25000000Co0.25000000Fe0.50000000|B2`; folder: `material_209_CoFe2Al_B2`; role: discovery; group: G21_B2_Fe_CoM
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Co": 0.5}, "type": "B"}]
- a = 5.4395 bohr (2.8785 A), Vegard estimate +-2%
- rationale: B2 Fe(Co0.5Al0.5) = Fe2CoAl composition in B2 form; Fe-rich Heusler-type sp alloy contrasting with the XA Fe2CoAl member.
- hypothesis: B2 moment per atom is within 0.2 muB/atom of the XA Fe2CoAl partner while P_DOS is lower.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_123;material_210; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: hypothesis only; no device role is intended for this contrast entry; risks: B2 vs XA energetics not computed; estimated lattice; random CPA on mixed site

## 210. material_210 - CoFe2Si (B2)

- key: `Co0.25000000Fe0.50000000Si0.25000000|B2`; folder: `material_210_CoFe2Si_B2`; role: discovery; group: G21_B2_Fe_CoM
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Co": 0.5, "Si": 0.5}, "type": "B"}]
- a = 5.3585 bohr (2.8356 A), Vegard estimate +-2%
- rationale: B2 Fe(Co0.5Si0.5) = Fe2CoSi composition in B2 form; Fe-rich Heusler-type sp alloy contrasting with the XA Fe2CoSi member.
- hypothesis: B2 moment per atom is within 0.2 muB/atom of the XA Fe2CoSi partner while P_DOS is lower.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_122;material_209; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: hypothesis only; no device role is intended for this contrast entry; risks: B2 vs XA energetics not computed; estimated lattice; random CPA on mixed site

## 211. material_211 - Co33.33Ni33.33Fe33.33 (A1)

- key: `Co0.33333333Fe0.33333333Ni0.33333333|A1`; folder: `material_211_Co33p33Ni33p33Fe33p33_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.333333, "Fe": 0.333334, "Ni": 0.333333}, "type": "XX"}]
- a = 6.7149 bohr (3.5534 A), Vegard estimate +-2%
- rationale: fcc A1 Co33.33Fe33.33Ni33.33: equiatomic FeCoNi: magnetic medium-entropy fcc base of the HEA family. Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_212;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 212. material_212 - Co25Ni25Fe25Cu25 (A1)

- key: `Co0.25000000Cu0.25000000Fe0.25000000Ni0.25000000|A1`; folder: `material_212_Co25Ni25Fe25Cu25_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.25, "Cu": 0.25, "Fe": 0.25, "Ni": 0.25}, "type": "XX"}]
- a = 6.7360 bohr (3.5645 A), Vegard estimate +-2%
- rationale: fcc A1 Co25Cu25Fe25Ni25: FeCoNiCu: equiatomic Cu dilution of the FeCoNi base. Average VEC=9.500 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_211;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 213. material_213 - Co25Ni25Fe25Mn25 (A1)

- key: `Co0.25000000Fe0.25000000Mn0.25000000Ni0.25000000|A1`; folder: `material_213_Co25Ni25Fe25Mn25_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.25, "Fe": 0.25, "Mn": 0.25, "Ni": 0.25}, "type": "XX"}]
- a = 6.7636 bohr (3.5791 A), Vegard estimate +-2%
- rationale: fcc A1 Co25Fe25Mn25Ni25: FeCoNiMn: Mn may carry antiparallel moments (search lead on NiCoMn; inaccessible source). Average VEC=8.500 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_009;material_214; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 214. material_214 - Co20Ni20Fe20Mn20Cr20 (A1)

- key: `Co0.20000000Cr0.20000000Fe0.20000000Mn0.20000000Ni0.20000000|A1`; folder: `material_214_Co20Ni20Fe20Mn20Cr20_A1`; role: preplanned_comparison; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.2, "Cr": 0.2, "Fe": 0.2, "Mn": 0.2, "Ni": 0.2}, "type": "XX"}]
- a = 6.7847 bohr (3.5903 A), Vegard estimate +-2%
- rationale: fcc A1 Co20Cr20Fe20Mn20Ni20: CrMnFeCoNi (Cantor alloy): paramagnetic-at-RT HEA reference. Average VEC=8.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_213;material_215;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 215. material_215 - Co20Ni20Fe20Mn20Cu20 (A1)

- key: `Co0.20000000Cu0.20000000Fe0.20000000Mn0.20000000Ni0.20000000|A1`; folder: `material_215_Co20Ni20Fe20Mn20Cu20_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.2, "Cu": 0.2, "Fe": 0.2, "Mn": 0.2, "Ni": 0.2}, "type": "XX"}]
- a = 6.7706 bohr (3.5828 A), Vegard estimate +-2%
- rationale: fcc A1 Co20Cu20Fe20Mn20Ni20: FeCoNiCuMn: high-entropy Cu/Mn co-dilution. Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_214;material_216;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 216. material_216 - Co28.57Ni28.57Fe28.57Cu14.29 (A1)

- key: `Co0.28571429Cu0.14285714Fe0.28571429Ni0.28571429|A1`; folder: `material_216_Co28p57Ni28p57Fe28p57Cu14p29_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.285714, "Cu": 0.142857, "Fe": 0.285715, "Ni": 0.285714}, "type": "XX"}]
- a = 6.7270 bohr (3.5598 A), Vegard estimate +-2%
- rationale: fcc A1 Co28.57Fe28.57Ni28.57Cu14.29: FeCoNiCu0.5: half-dose Cu point. Average VEC=9.286 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_215;material_217;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 217. material_217 - Co28.57Ni28.57Fe28.57Mn14.29 (A1)

- key: `Co0.28571429Fe0.28571429Mn0.14285714Ni0.28571429|A1`; folder: `material_217_Co28p57Ni28p57Fe28p57Mn14p29_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.285714, "Fe": 0.285715, "Mn": 0.142857, "Ni": 0.285714}, "type": "XX"}]
- a = 6.7428 bohr (3.5681 A), Vegard estimate +-2%
- rationale: fcc A1 Co28.57Fe28.57Ni28.57Mn14.29: FeCoNiMn0.5: half-dose Mn point. Average VEC=8.714 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_216;material_218;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 218. material_218 - Co28.57Ni28.57Fe28.57Cr14.29 (A1)

- key: `Co0.28571429Cr0.14285714Fe0.28571429Ni0.28571429|A1`; folder: `material_218_Co28p57Ni28p57Fe28p57Cr14p29_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.285714, "Cr": 0.142857, "Fe": 0.285715, "Ni": 0.285714}, "type": "XX"}]
- a = 6.7372 bohr (3.5652 A), Vegard estimate +-2%
- rationale: fcc A1 Co28.57Fe28.57Ni28.57Cr14.29: FeCoNiCr0.5: half-dose Cr point. Average VEC=8.571 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_217;material_219;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 219. material_219 - Co30.77Ni30.77Fe30.77Al7.69 (A1)

- key: `Al0.07692308Co0.30769231Fe0.30769231Ni0.30769231|A1`; folder: `material_219_Co30p77Ni30p77Fe30p77Al7p69_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.076923, "Co": 0.307692, "Fe": 0.307693, "Ni": 0.307692}, "type": "XX"}]
- a = 6.7467 bohr (3.5702 A), Vegard estimate +-2%
- rationale: fcc A1 Co30.77Fe30.77Ni30.77Al7.69: FeCoNiAl0.25: Al in the fcc stability range (S020: Al drives fcc->bcc). Average VEC=8.538 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_218;material_220;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 220. material_220 - Co28.57Ni28.57Fe28.57Al14.29 (A1)

- key: `Al0.14285714Co0.28571429Fe0.28571429Ni0.28571429|A1`; folder: `material_220_Co28p57Ni28p57Fe28p57Al14p29_A1`; role: preplanned_comparison; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.142857, "Co": 0.285714, "Fe": 0.285715, "Ni": 0.285714}, "type": "XX"}]
- a = 6.7738 bohr (3.5845 A), Vegard estimate +-2%
- rationale: fcc A1 Co28.57Fe28.57Ni28.57Al14.29: FeCoNiAl0.5: Al near the fcc/bcc boundary (S020). Average VEC=8.143 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_219;material_221;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 221. material_221 - Co23.26Ni23.26Fe23.26Cr23.26Al6.98 (A1)

- key: `Al0.06976744Co0.23255814Cr0.23255814Fe0.23255814Ni0.23255814|A1`; folder: `material_221_Co23p26Ni23p26Fe23p26Cr23p26Al6p98_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.069767, "Co": 0.232558, "Cr": 0.232558, "Fe": 0.232559, "Ni": 0.232558}, "type": "XX"}]
- a = 6.7796 bohr (3.5876 A), Vegard estimate +-2%
- rationale: fcc A1 Co23.26Cr23.26Fe23.26Ni23.26Al6.98: CoCrFeNiAl0.3: fcc Al-doped HEA. Average VEC=7.884 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_220;material_222;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 222. material_222 - Co30.77Ni30.77Fe30.77Ga7.69 (A1)

- key: `Co0.30769231Fe0.30769231Ga0.07692308Ni0.30769231|A1`; folder: `material_222_Co30p77Ni30p77Fe30p77Ga7p69_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.307692, "Fe": 0.307693, "Ga": 0.076923, "Ni": 0.307692}, "type": "XX"}]
- a = 6.7513 bohr (3.5726 A), Vegard estimate +-2%
- rationale: fcc A1 Co30.77Fe30.77Ni30.77Ga7.69: FeCoNiGa0.25: Ga analogue of Al dilution. Average VEC=8.538 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_221;material_223;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 223. material_223 - Co32.26Ni32.26Fe32.26Si3.23 (A1)

- key: `Co0.32258065Fe0.32258065Ni0.32258065Si0.03225806|A1`; folder: `material_223_Co32p26Ni32p26Fe32p26Si3p23_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.322581, "Fe": 0.32258, "Ni": 0.322581, "Si": 0.032258}, "type": "XX"}]
- a = 6.7148 bohr (3.5533 A), Vegard estimate +-2%
- rationale: fcc A1 Co32.26Fe32.26Ni32.26Si3.23: FeCoNiSi0.1: small Si addition. Average VEC=8.839 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_222;material_224;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 224. material_224 - Co32.26Ni32.26Fe32.26Mo3.23 (A1)

- key: `Co0.32258065Fe0.32258065Mo0.03225806Ni0.32258065|A1`; folder: `material_224_Co32p26Ni32p26Fe32p26Mo3p23_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.322581, "Fe": 0.32258, "Mo": 0.032258, "Ni": 0.322581}, "type": "XX"}]
- a = 6.7424 bohr (3.5679 A), Vegard estimate +-2%
- rationale: fcc A1 Co32.26Fe32.26Ni32.26Mo3.23: FeCoNiMo0.1: small Mo addition (resistivity enhancer). Average VEC=8.903 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_223;material_225;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 225. material_225 - Co32.26Ni32.26Fe32.26Ti3.23 (A1)

- key: `Co0.32258065Fe0.32258065Ni0.32258065Ti0.03225806|A1`; folder: `material_225_Co32p26Ni32p26Fe32p26Ti3p23_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.322581, "Fe": 0.32258, "Ni": 0.322581, "Ti": 0.032258}, "type": "XX"}]
- a = 6.7519 bohr (3.5730 A), Vegard estimate +-2%
- rationale: fcc A1 Co32.26Fe32.26Ni32.26Ti3.23: FeCoNiTi0.1: small Ti addition. Average VEC=8.839 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_224;material_226;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 226. material_226 - Co30.67Fe30.67Ni30.66Pd8 (A1)

- key: `Co0.30670000Fe0.30670000Ni0.30660000Pd0.08000000|A1`; folder: `material_226_Co30p67Fe30p67Ni30p66Pd8_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.3067, "Fe": 0.3067, "Ni": 0.3066, "Pd": 0.08}, "type": "XX"}]
- a = 6.7649 bohr (3.5798 A), Vegard estimate +-2%
- rationale: fcc A1 Co30.67Fe30.67Ni30.66Pd8: (FeCoNi)92Pd8: minor Pd (<=10%) for enhanced spin-orbit/polarizability. Average VEC=9.080 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_225;material_227;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 227. material_227 - Co30.67Fe30.67Ni30.66Pt8 (A1)

- key: `Co0.30670000Fe0.30670000Ni0.30660000Pt0.08000000|A1`; folder: `material_227_Co30p67Fe30p67Ni30p66Pt8_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.3067, "Fe": 0.3067, "Ni": 0.3066, "Pt": 0.08}, "type": "XX"}]
- a = 6.7743 bohr (3.5848 A), Vegard estimate +-2%
- rationale: fcc A1 Co30.67Fe30.67Ni30.66Pt8: (FeCoNi)92Pt8: minor Pt (<=10%) for spin-orbit-related functionality. Average VEC=9.080 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_226;material_228;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 228. material_228 - Fe40Co30Ni30 (A1)

- key: `Co0.30000000Fe0.40000000Ni0.30000000|A1`; folder: `material_228_Fe40Co30Ni30_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.3, "Fe": 0.4, "Ni": 0.3}, "type": "XX"}]
- a = 6.7235 bohr (3.5579 A), Vegard estimate +-2%
- rationale: fcc A1 Fe40Co30Ni30: Fe40Co30Ni30 (template composition). Average VEC=8.900 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_227;material_229;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 229. material_229 - Co40Ni30Fe30 (A1)

- key: `Co0.40000000Fe0.30000000Ni0.30000000|A1`; folder: `material_229_Co40Ni30Fe30_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.4, "Fe": 0.3, "Ni": 0.3}, "type": "XX"}]
- a = 6.7126 bohr (3.5521 A), Vegard estimate +-2%
- rationale: fcc A1 Co40Fe30Ni30: Fe30Co40Ni30. Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_228;material_230;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 230. material_230 - Ni40Co30Fe30 (A1)

- key: `Co0.30000000Fe0.30000000Ni0.40000000|A1`; folder: `material_230_Ni40Co30Fe30_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.3, "Fe": 0.3, "Ni": 0.4}, "type": "XX"}]
- a = 6.7086 bohr (3.5500 A), Vegard estimate +-2%
- rationale: fcc A1 Ni40Co30Fe30: Fe30Co30Ni40. Average VEC=9.100 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_229;material_231;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 231. material_231 - Ni60Co20Fe20 (A1)

- key: `Co0.20000000Fe0.20000000Ni0.60000000|A1`; folder: `material_231_Ni60Co20Fe20_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.2, "Fe": 0.2, "Ni": 0.6}, "type": "XX"}]
- a = 6.6895 bohr (3.5400 A), Vegard estimate +-2%
- rationale: fcc A1 Ni60Co20Fe20: Fe20Co20Ni60 (Ni-rich). Average VEC=9.400 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_230;material_232;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 232. material_232 - Fe50Co25Ni25 (A1)

- key: `Co0.25000000Fe0.50000000Ni0.25000000|A1`; folder: `material_232_Fe50Co25Ni25_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.25, "Fe": 0.5, "Ni": 0.25}, "type": "XX"}]
- a = 6.7365 bohr (3.5648 A), Vegard estimate +-2%
- rationale: fcc A1 Fe50Co25Ni25: Fe50Co25Ni25 (Fe-rich, near fcc instability). Average VEC=8.750 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_231;material_246;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 233. material_233 - Fe63Ni32Co5 (A1)

- key: `Co0.05000000Fe0.63000000Ni0.32000000|A1`; folder: `material_233_Fe63Ni32Co5_A1`; role: discovery; group: G22_fcc_invar
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.05, "Fe": 0.63, "Ni": 0.32}, "type": "XX"}]
- a = 6.7478 bohr (3.5708 A), Vegard estimate +-2%
- rationale: fcc A1 Fe63Ni32Co5: Fe63Ni32Co5 (superinvar-type). Average VEC=8.690 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_234;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 234. material_234 - Fe54Ni29Co17 (A1)

- key: `Co0.17000000Fe0.54000000Ni0.29000000|A1`; folder: `material_234_Fe54Ni29Co17_A1`; role: discovery; group: G22_fcc_invar
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.17, "Fe": 0.54, "Ni": 0.29}, "type": "XX"}]
- a = 6.7392 bohr (3.5662 A), Vegard estimate +-2%
- rationale: fcc A1 Fe54Ni29Co17: Fe54Ni29Co17 (Kovar-type). Average VEC=8.750 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_233;material_235;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 235. material_235 - Fe60Ni30Co10 (A1)

- key: `Co0.10000000Fe0.60000000Ni0.30000000|A1`; folder: `material_235_Fe60Ni30Co10_A1`; role: discovery; group: G22_fcc_invar
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.1, "Fe": 0.6, "Ni": 0.3}, "type": "XX"}]
- a = 6.7454 bohr (3.5695 A), Vegard estimate +-2%
- rationale: fcc A1 Fe60Ni30Co10: Fe60Ni30Co10 (invar-Kovar bridge). Average VEC=8.700 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_234;material_236;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 236. material_236 - Fe64Ni33Cr3 (A1)

- key: `Cr0.03000000Fe0.64000000Ni0.33000000|A1`; folder: `material_236_Fe64Ni33Cr3_A1`; role: discovery; group: G22_fcc_invar
- occupancy: [{"multiplicity": 1, "occupancy": {"Cr": 0.03, "Fe": 0.64, "Ni": 0.33}, "type": "XX"}]
- a = 6.7539 bohr (3.5740 A), Vegard estimate +-2%
- rationale: fcc A1 Fe64Ni33Cr3: Fe64Ni33Cr3 (Cr-modified invar). Average VEC=8.600 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_235;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 237. material_237 - Ni77Fe14Cu5Mo4 (A1)

- key: `Cu0.05000000Fe0.14000000Mo0.04000000Ni0.77000000|A1`; folder: `material_237_Ni77Fe14Cu5Mo4_A1`; role: preplanned_comparison; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Cu": 0.05, "Fe": 0.14, "Mo": 0.04, "Ni": 0.77}, "type": "XX"}]
- a = 6.7169 bohr (3.5544 A), Vegard estimate +-2%
- rationale: fcc A1 Ni77Fe14Cu5Mo4: Ni77Fe14Cu5Mo4 (mu-metal-type; S015). Average VEC=9.610 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_010;material_238;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 238. material_238 - Ni78Fe17Cu5 (A1)

- key: `Cu0.05000000Fe0.17000000Ni0.78000000|A1`; folder: `material_238_Ni78Fe17Cu5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Cu": 0.05, "Fe": 0.17, "Ni": 0.78}, "type": "XX"}]
- a = 6.6844 bohr (3.5372 A), Vegard estimate +-2%
- rationale: fcc A1 Ni78Fe17Cu5: Ni78Fe17Cu5 (Cu-permalloy; S015). Average VEC=9.710 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_237;material_239;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 239. material_239 - Ni75Fe20Cu5 (A1)

- key: `Cu0.05000000Fe0.20000000Ni0.75000000|A1`; folder: `material_239_Ni75Fe20Cu5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Cu": 0.05, "Fe": 0.2, "Ni": 0.75}, "type": "XX"}]
- a = 6.6889 bohr (3.5396 A), Vegard estimate +-2%
- rationale: fcc A1 Ni75Fe20Cu5: Ni75Fe20Cu5. Average VEC=9.650 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_238;material_240;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 240. material_240 - Ni80Fe15Cr5 (A1)

- key: `Cr0.05000000Fe0.15000000Ni0.80000000|A1`; folder: `material_240_Ni80Fe15Cr5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Cr": 0.05, "Fe": 0.15, "Ni": 0.8}, "type": "XX"}]
- a = 6.6850 bohr (3.5376 A), Vegard estimate +-2%
- rationale: fcc A1 Ni80Fe15Cr5: Ni80Fe15Cr5 (Cr-permalloy, resistivity enhancer). Average VEC=9.500 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_239;material_241;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 241. material_241 - Ni76Fe19Pt5 (A1)

- key: `Fe0.19000000Ni0.76000000Pt0.05000000|A1`; folder: `material_241_Ni76Fe19Pt5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.19, "Ni": 0.76, "Pt": 0.05}, "type": "XX"}]
- a = 6.7208 bohr (3.5565 A), Vegard estimate +-2%
- rationale: fcc A1 Ni76Fe19Pt5: Ni76Fe19Pt5 (Pt-doped permalloy, SOT/damping-related intent). Average VEC=9.620 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_240;material_242;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 242. material_242 - Ni76Fe19Pd5 (A1)

- key: `Fe0.19000000Ni0.76000000Pd0.05000000|A1`; folder: `material_242_Ni76Fe19Pd5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.19, "Ni": 0.76, "Pd": 0.05}, "type": "XX"}]
- a = 6.7148 bohr (3.5533 A), Vegard estimate +-2%
- rationale: fcc A1 Ni76Fe19Pd5: Ni76Fe19Pd5. Average VEC=9.620 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_241;material_243;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 243. material_243 - Ni80Fe15Co5 (A1)

- key: `Co0.05000000Fe0.15000000Ni0.80000000|A1`; folder: `material_243_Ni80Fe15Co5_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.05, "Fe": 0.15, "Ni": 0.8}, "type": "XX"}]
- a = 6.6759 bohr (3.5328 A), Vegard estimate +-2%
- rationale: fcc A1 Ni80Fe15Co5: Ni80Fe15Co5. Average VEC=9.650 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_242;material_244;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 244. material_244 - Ni70Fe20Co10 (A1)

- key: `Co0.10000000Fe0.20000000Ni0.70000000|A1`; folder: `material_244_Ni70Fe20Co10_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.1, "Fe": 0.2, "Ni": 0.7}, "type": "XX"}]
- a = 6.6855 bohr (3.5378 A), Vegard estimate +-2%
- rationale: fcc A1 Ni70Fe20Co10: Ni70Fe20Co10. Average VEC=9.500 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_243;material_245;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 245. material_245 - Ni78Fe18V4 (A1)

- key: `Fe0.18000000Ni0.78000000V0.04000000|A1`; folder: `material_245_Ni78Fe18V4_A1`; role: discovery; group: G22_fcc_permalloy
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.18, "Ni": 0.78, "V": 0.04}, "type": "XX"}]
- a = 6.7038 bohr (3.5475 A), Vegard estimate +-2%
- rationale: fcc A1 Ni78Fe18V4: Ni78Fe18V4. Average VEC=9.440 e/atom places it on the Ni-rich (strong ferromagnet, low moment) side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; permalloy members keep mu_atom ~0.8-1.1 muB with rho 5-25 muOhm cm.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_244;material_009; literature: S015 (permalloy KKR-CPA)
- evidence: limited (S015); novelty: not_assessed
- intended role: GMR/AMR sensor free layer or high-frequency soft magnetic film (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 246. material_246 - Co60Ni20Fe20 (A1)

- key: `Co0.60000000Fe0.20000000Ni0.20000000|A1`; folder: `material_246_Co60Ni20Fe20_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.6, "Fe": 0.2, "Ni": 0.2}, "type": "XX"}]
- a = 6.7056 bohr (3.5484 A), Vegard estimate +-2%
- rationale: fcc A1 Co60Fe20Ni20: Co60Fe20Ni20 (Co-rich fcc). Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_232;material_247;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 247. material_247 - Co80Ni10Fe10 (A1)

- key: `Co0.80000000Fe0.10000000Ni0.10000000|A1`; folder: `material_247_Co80Ni10Fe10_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.8, "Fe": 0.1, "Ni": 0.1}, "type": "XX"}]
- a = 6.6986 bohr (3.5447 A), Vegard estimate +-2%
- rationale: fcc A1 Co80Fe10Ni10: Co80Fe10Ni10. Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_246;material_248;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 248. material_248 - Co40Ni40Mn20 (A1)

- key: `Co0.40000000Mn0.20000000Ni0.40000000|A1`; folder: `material_248_Co40Ni40Mn20_A1`; role: discovery; group: G22_fcc_FeCoNi_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.4, "Mn": 0.2, "Ni": 0.4}, "type": "XX"}]
- a = 6.7196 bohr (3.5558 A), Vegard estimate +-2%
- rationale: fcc A1 Co40Ni40Mn20: Co40Ni40Mn20 (Mn-containing fcc; possible antiparallel Mn). Average VEC=9.000 e/atom places it on the Fe/Co-rich side of the fcc Slater-Pauling curve.
- hypothesis: Moment per atom tracks the average VEC (Slater-Pauling), non-magnetic/antiparallel solutes reduce it super-linearly, and CPA residual resistivity rises with solute contrast; FeCoNi-based members keep mu_atom >= 1.2 muB unless Cr/Mn are present.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_247;material_009; literature: S011/S020 (Fe-Ni KKR, Al-driven fcc-bcc)
- evidence: limited (S011;S015;S020); novelty: not_assessed
- intended role: soft magnetic / magnetocaloric or structural-functional HEA (design intent); risks: MAE/magnetostriction not computed (S015 computes them, we do not); mean-field Tc overestimates (S011)

## 249. material_249 - Co0.3Ni2.7Fe (L12)

- key: `Co0.07500000Fe0.25000000Ni0.67500000|L12`; folder: `material_249_Co0p3Ni2p7Fe_L12`; role: preplanned_comparison; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Co": 0.1, "Ni": 0.9}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "B"}]
- a = 6.6920 bohr (3.5413 A), Vegard estimate +-2%
- rationale: L12-ordered (Ni0.9Co0.1)3Fe: ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_250; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 250. material_250 - Co0.6Ni2.4Fe (L12)

- key: `Co0.15000000Fe0.25000000Ni0.60000000|L12`; folder: `material_250_Co0p6Ni2p4Fe_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Co": 0.2, "Ni": 0.8}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "B"}]
- a = 6.6951 bohr (3.5429 A), Vegard estimate +-2%
- rationale: L12-ordered (Ni0.8Co0.2)3Fe: ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_249;material_251; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 251. material_251 - Ni3Fe0.75Mn0.25 (L12)

- key: `Fe0.18750000Mn0.06250000Ni0.75000000|L12`; folder: `material_251_Ni3Fe0p75Mn0p25_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "B"}]
- a = 6.6959 bohr (3.5433 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.75Mn0.25): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_250;material_252; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 252. material_252 - Ni3Fe0.5Mn0.5 (L12)

- key: `Fe0.12500000Mn0.12500000Ni0.75000000|L12`; folder: `material_252_Ni3Fe0p5Mn0p5_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "B"}]
- a = 6.7028 bohr (3.5470 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.5Mn0.5): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_251;material_253; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 253. material_253 - Ni3Fe0.75Al0.25 (L12)

- key: `Al0.06250000Fe0.18750000Ni0.75000000|L12`; folder: `material_253_Ni3Fe0p75Al0p25_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.25, "Fe": 0.75}, "type": "B"}]
- a = 6.7097 bohr (3.5506 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.75Al0.25): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_252;material_254; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 254. material_254 - Ni3Fe0.5Al0.5 (L12)

- key: `Al0.12500000Fe0.12500000Ni0.75000000|L12`; folder: `material_254_Ni3Fe0p5Al0p5_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Fe": 0.5}, "type": "B"}]
- a = 6.7303 bohr (3.5615 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.5Al0.5): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_253;material_255; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 255. material_255 - Ni3Fe0.25Al0.75 (L12)

- key: `Al0.18750000Fe0.06250000Ni0.75000000|L12`; folder: `material_255_Ni3Fe0p25Al0p75_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.75, "Fe": 0.25}, "type": "B"}]
- a = 6.7507 bohr (3.5723 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.25Al0.75): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_254;material_256; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 256. material_256 - Ni2.7Fe0.3Al (L12)

- key: `Al0.25000000Fe0.07500000Ni0.67500000|L12`; folder: `material_256_Ni2p7Fe0p3Al_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Fe": 0.1, "Ni": 0.9}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "B"}]
- a = 6.7820 bohr (3.5889 A), Vegard estimate +-2%
- rationale: L12-ordered (Ni0.9Fe0.1)3Al: ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_255;material_257; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 257. material_257 - Ni3Fe0.75Pt0.25 (L12)

- key: `Fe0.18750000Ni0.75000000Pt0.06250000|L12`; folder: `material_257_Ni3Fe0p75Pt0p25_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "Pt": 0.25}, "type": "B"}]
- a = 6.7305 bohr (3.5616 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.75Pt0.25): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_256;material_258; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 258. material_258 - Ni3Fe0.75Cr0.25 (L12)

- key: `Cr0.06250000Fe0.18750000Ni0.75000000|L12`; folder: `material_258_Ni3Fe0p75Cr0p25_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Cr": 0.25, "Fe": 0.75}, "type": "B"}]
- a = 6.6934 bohr (3.5420 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.75Cr0.25): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_257;material_259; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 259. material_259 - Ni3Fe0.75V0.25 (L12)

- key: `Fe0.18750000Ni0.75000000V0.06250000|L12`; folder: `material_259_Ni3Fe0p75V0p25_L12`; role: discovery; group: G23_L12_Ni3Fe
- occupancy: [{"multiplicity": 3, "occupancy": {"Ni": 1.0}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "V": 0.25}, "type": "B"}]
- a = 6.7191 bohr (3.5556 A), Vegard estimate +-2%
- rationale: L12-ordered Ni3(Fe0.75V0.25): ordered Ni3Fe-type permalloy derivative (L12 ordering of Ni3Fe is reported below ~500-600 C, search lead). Probes how B-site (corner) substitution controls moment and residual resistivity in an ordered matrix.
- hypothesis: Moment per atom decreases with non-magnetic B-site substitution (Al) roughly in proportion to the Fe removed, while ordered L12 resistivity stays below that of disordered permalloy members.
- test: supported if the converged moment per atom / Tc(tc) / resistivity satisfy the stated direction relative to the comparator; partially_supported if one of two criteria holds; not_supported if none; inconclusive if missing
- comparators: material_258; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S015); novelty: not_assessed
- intended role: low-resistivity ordered soft magnetic/sensor layer (design intent); risks: L12 order kinetics slow; Ni3Al-rich members may be weakly magnetic

## 260. material_260 - Co0.25Ni1.75MnGa (L21)

- key: `Co0.06250000Ga0.25000000Mn0.25000000Ni0.43750000|L21`; folder: `material_260_Co0p25Ni1p75MnGa_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.125, "Ni": 0.875}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8753 bohr (5.7549 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type (Ni0.875Co0.125)2MnGa in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_011;material_261; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 261. material_261 - Co0.5Ni1.5MnGa (L21)

- key: `Co0.12500000Ga0.25000000Mn0.25000000Ni0.37500000|L21`; folder: `material_261_Co0p5Ni1p5MnGa_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.25, "Ni": 0.75}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8791 bohr (5.7570 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type (Ni0.75Co0.25)2MnGa in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_260;material_262;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 262. material_262 - Ni2Fe0.25Mn0.75Ga (L21)

- key: `Fe0.06250000Ga0.25000000Mn0.18750000Ni0.50000000|L21`; folder: `material_262_Ni2Fe0p25Mn0p75Ga_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8610 bohr (5.7474 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2(Mn0.75Fe0.25)Ga in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_261;material_263;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 263. material_263 - Ni2MnSn (L21)

- key: `Mn0.25000000Ni0.50000000Sn0.25000000|L21`; folder: `material_263_Ni2MnSn_L21`; role: preplanned_comparison; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Sn": 1.0}, "type": "Z"}]
- a = 11.0879 bohr (5.8675 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2MnSn in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_262;material_264;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: known_prior_art
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 264. material_264 - Co0.5Ni1.5MnSn (L21)

- key: `Co0.12500000Mn0.25000000Ni0.37500000Sn0.25000000|L21`; folder: `material_264_Co0p5Ni1p5MnSn_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.25, "Ni": 0.75}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Sn": 1.0}, "type": "Z"}]
- a = 11.0952 bohr (5.8713 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type (Ni0.75Co0.25)2MnSn in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_263;material_265;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 265. material_265 - Ni2MnAl0.5Ga0.5 (L21)

- key: `Al0.12500000Ga0.12500000Mn0.25000000Ni0.50000000|L21`; folder: `material_265_Ni2MnAl0p5Ga0p5_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Ga": 0.5}, "type": "Z"}]
- a = 10.8600 bohr (5.7469 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2Mn(Ga0.5Al0.5) in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_264;material_266;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 266. material_266 - Ni2MnIn (L21)

- key: `In0.25000000Mn0.25000000Ni0.50000000|L21`; folder: `material_266_Ni2MnIn_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"In": 1.0}, "type": "Z"}]
- a = 11.0879 bohr (5.8675 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2MnIn in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_265;material_267;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: known_prior_art
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 267. material_267 - Co0.5Ni1.5MnIn (L21)

- key: `Co0.12500000In0.25000000Mn0.25000000Ni0.37500000|L21`; folder: `material_267_Co0p5Ni1p5MnIn_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.25, "Ni": 0.75}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"In": 1.0}, "type": "Z"}]
- a = 11.0952 bohr (5.8713 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type (Ni0.75Co0.25)2MnIn in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_266;material_268;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 268. material_268 - Ni2MnGa0.5Sn0.5 (L21)

- key: `Ga0.12500000Mn0.25000000Ni0.50000000Sn0.12500000|L21`; folder: `material_268_Ni2MnGa0p5Sn0p5_L21`; role: discovery; group: G24_Ni2MnZ
- occupancy: [{"multiplicity": 2, "occupancy": {"Ni": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.5, "Sn": 0.5}, "type": "Z"}]
- a = 10.9807 bohr (5.8108 A), Vegard estimate +-2%
- rationale: Ni2MnZ-type Ni2Mn(Ga0.5Sn0.5) in the cubic austenite (L21) model: Co on Ni sites is reported (search leads, unverified) to raise Tc via stronger Co-Mn exchange; this member tests that exchange mechanism with the j/tc stages.
- hypothesis: Co (Fe) substitution increases the mean-field Tc(tc) relative to the unsubstituted parent with the same Z, with the Mn moment staying ~3.5 muB.
- test: supported if converged moment and P_DOS follow the predicted direction (sign/trend stated in hypothesis) by at least the stated margin; partially_supported if direction holds but margin missed; not_supported if direction opposite; inconclusive if partner/SCF missing
- comparators: material_267;material_011; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S003); novelty: not_assessed
- intended role: magnetic sensor / magnetocaloric active layer (design intent); martensitic behavior not modeled; risks: cubic-only model; martensite and modulated phases not represented; In scarcity

## 269. material_269 - Co70Mn20Fe10 (A2)

- key: `Co0.70000000Fe0.10000000Mn0.20000000|A2`; folder: `material_269_Co70Mn20Fe10_A2`; role: discovery; group: G25_bcc_CoMnFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.7, "Fe": 0.1, "Mn": 0.2}, "type": "XX"}]
- a = 5.3546 bohr (2.8335 A), Vegard estimate +-2%
- rationale: Metastable bcc Co70Mn20Fe10: bcc Co-Mn-based alloys are a search lead for high-TMR electrodes (unverified); tests whether Fe stabilizes a high bcc moment with Mn parallel.
- hypothesis: Mn couples ferromagnetically and moment per atom >= 1.8 muB.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_270; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S018); novelty: not_assessed
- intended role: bcc electrode for MgO-barrier MTJs (design intent only); risks: bcc metastability; Mn moment orientation may be antiparallel; A2 random model

## 270. material_270 - Co60Fe20Mn20 (A2)

- key: `Co0.60000000Fe0.20000000Mn0.20000000|A2`; folder: `material_270_Co60Fe20Mn20_A2`; role: discovery; group: G25_bcc_CoMnFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.6, "Fe": 0.2, "Mn": 0.2}, "type": "XX"}]
- a = 5.3632 bohr (2.8381 A), Vegard estimate +-2%
- rationale: Metastable bcc Co60Mn20Fe20: bcc Co-Mn-based alloys are a search lead for high-TMR electrodes (unverified); tests whether Fe stabilizes a high bcc moment with Mn parallel.
- hypothesis: Mn couples ferromagnetically and moment per atom >= 1.8 muB.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_269;material_271; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S018); novelty: not_assessed
- intended role: bcc electrode for MgO-barrier MTJs (design intent only); risks: bcc metastability; Mn moment orientation may be antiparallel; A2 random model

## 271. material_271 - Co40Fe40Mn20 (A2)

- key: `Co0.40000000Fe0.40000000Mn0.20000000|A2`; folder: `material_271_Co40Fe40Mn20_A2`; role: discovery; group: G25_bcc_CoMnFe
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.4, "Fe": 0.4, "Mn": 0.2}, "type": "XX"}]
- a = 5.3804 bohr (2.8472 A), Vegard estimate +-2%
- rationale: Metastable bcc Co40Fe40Mn20: bcc Co-Mn-based alloys are a search lead for high-TMR electrodes (unverified); tests whether Fe stabilizes a high bcc moment with Mn parallel.
- hypothesis: Mn couples ferromagnetically and moment per atom >= 1.8 muB.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_270; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S018); novelty: not_assessed
- intended role: bcc electrode for MgO-barrier MTJs (design intent only); risks: bcc metastability; Mn moment orientation may be antiparallel; A2 random model

## 272. material_272 - Fe80Ga15Al5 (A2)

- key: `Al0.05000000Fe0.80000000Ga0.15000000|A2`; folder: `material_272_Fe80Ga15Al5_A2`; role: discovery; group: G26_FeGa_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.05, "Fe": 0.8, "Ga": 0.15}, "type": "XX"}]
- a = 5.4547 bohr (2.8865 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe80Ga15Al5 (Galfenol-type chemistry, magnetostriction not computed): screens moment and resistivity of ternary Fe-Ga-X.
- hypothesis: Moment per atom stays >= 1.9 muB and resistivity rises above 20 muOhm cm.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_273; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: magnetostrictive sensor/actuator layer (design intent; magnetostriction not computed); risks: short-range Ga ordering (D03/B2 clusters) neglected; magnetostriction not computed

## 273. material_273 - Fe76Ga19Co5 (A2)

- key: `Co0.05000000Fe0.76000000Ga0.19000000|A2`; folder: `material_273_Fe76Ga19Co5_A2`; role: discovery; group: G26_FeGa_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.05, "Fe": 0.76, "Ga": 0.19}, "type": "XX"}]
- a = 5.4499 bohr (2.8839 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe76Ga19Co5 (Galfenol-type chemistry, magnetostriction not computed): screens moment and resistivity of ternary Fe-Ga-X.
- hypothesis: Moment per atom stays >= 1.9 muB and resistivity rises above 20 muOhm cm.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_272;material_274; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: magnetostrictive sensor/actuator layer (design intent; magnetostriction not computed); risks: short-range Ga ordering (D03/B2 clusters) neglected; magnetostriction not computed

## 274. material_274 - Fe78Ga17Si5 (A2)

- key: `Fe0.78000000Ga0.17000000Si0.05000000|A2`; folder: `material_274_Fe78Ga17Si5_A2`; role: discovery; group: G26_FeGa_bcc
- occupancy: [{"multiplicity": 1, "occupancy": {"Fe": 0.78, "Ga": 0.17, "Si": 0.05}, "type": "XX"}]
- a = 5.4447 bohr (2.8812 A), Vegard estimate +-2%
- rationale: Disordered bcc Fe78Ga17Si5 (Galfenol-type chemistry, magnetostriction not computed): screens moment and resistivity of ternary Fe-Ga-X.
- hypothesis: Moment per atom stays >= 1.9 muB and resistivity rises above 20 muOhm cm.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_273; literature: No verified quantitative comparator was identified in the inspected sources
- evidence: theory_only (S012); novelty: not_assessed
- intended role: magnetostrictive sensor/actuator layer (design intent; magnetostriction not computed); risks: short-range Ga ordering (D03/B2 clusters) neglected; magnetostriction not computed

## 275. material_275 - Co20Ni20Fe20Cr20Al20 (A2)

- key: `Al0.20000000Co0.20000000Cr0.20000000Fe0.20000000Ni0.20000000|A2`; folder: `material_275_Co20Ni20Fe20Cr20Al20_A2`; role: preplanned_comparison; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.2, "Co": 0.2, "Cr": 0.2, "Fe": 0.2, "Ni": 0.2}, "type": "XX"}]
- a = 5.4189 bohr (2.8676 A), Vegard estimate +-2%
- rationale: AlCoCrFeNi A2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_276; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 276. material_276 - Co20Ni20Fe20Cr20Al20 (B2)

- key: `Al0.20000000Co0.20000000Cr0.20000000Fe0.20000000Ni0.20000000|B2`; folder: `material_276_Co20Ni20Fe20Cr20Al20_B2`; role: discovery; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.2, "Cr": 0.4, "Fe": 0.4}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.4, "Co": 0.2, "Ni": 0.4}, "type": "B"}]
- a = 5.4189 bohr (2.8676 A), Vegard estimate +-2%
- rationale: AlCoCrFeNi B2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_275;material_277; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 277. material_277 - Co25Fe25Cr25Al25 (A2)

- key: `Al0.25000000Co0.25000000Cr0.25000000Fe0.25000000|A2`; folder: `material_277_Co25Fe25Cr25Al25_A2`; role: discovery; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.25, "Co": 0.25, "Cr": 0.25, "Fe": 0.25}, "type": "XX"}]
- a = 5.4528 bohr (2.8855 A), Vegard estimate +-2%
- rationale: FeCoCrAl A2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_125;material_276;material_278; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 278. material_278 - Co25Fe25Mn25Al25 (A2)

- key: `Al0.25000000Co0.25000000Fe0.25000000Mn0.25000000|A2`; folder: `material_278_Co25Fe25Mn25Al25_A2`; role: discovery; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.25, "Co": 0.25, "Fe": 0.25, "Mn": 0.25}, "type": "XX"}]
- a = 5.4604 bohr (2.8895 A), Vegard estimate +-2%
- rationale: FeCoMnAl A2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_124;material_277;material_279; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 279. material_279 - Co25Ni25Fe25Al25 (B2)

- key: `Al0.25000000Co0.25000000Fe0.25000000Ni0.25000000|B2`; folder: `material_279_Co25Ni25Fe25Al25_B2`; role: discovery; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Co": 0.5, "Fe": 0.5}, "type": "A"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Ni": 0.5}, "type": "B"}]
- a = 5.4109 bohr (2.8633 A), Vegard estimate +-2%
- rationale: FeCoNiAl B2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_280;material_278; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 280. material_280 - Co25Ni25Fe25Al25 (A2)

- key: `Al0.25000000Co0.25000000Fe0.25000000Ni0.25000000|A2`; folder: `material_280_Co25Ni25Fe25Al25_A2`; role: preplanned_comparison; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.25, "Co": 0.25, "Fe": 0.25, "Ni": 0.25}, "type": "XX"}]
- a = 5.4109 bohr (2.8633 A), Vegard estimate +-2%
- rationale: FeCoNiAl A2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_279;material_281; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 281. material_281 - Co20Ni20Fe20Mn20Al20 (A2)

- key: `Al0.20000000Co0.20000000Fe0.20000000Mn0.20000000Ni0.20000000|A2`; folder: `material_281_Co20Ni20Fe20Mn20Al20_A2`; role: discovery; group: G27_bcc_HEA
- occupancy: [{"multiplicity": 1, "occupancy": {"Al": 0.2, "Co": 0.2, "Fe": 0.2, "Mn": 0.2, "Ni": 0.2}, "type": "XX"}]
- a = 5.4251 bohr (2.8708 A), Vegard estimate +-2%
- rationale: FeCoNiMnAl A2: Al-rich bcc/B2 high-entropy alloy (S020: Al drives fcc->bcc). Paired A2/B2 models isolate the effect of Al-Ni(Co) B2 ordering on magnetism and transport.
- hypothesis: B2 ordering increases moment per atom relative to the A2 model of the same composition and lowers resistivity.
- test: supported if the converged moment per atom and mean-field Tc(tc) satisfy the stated direction/threshold relative to the planned comparator; partially_supported if only moment or Tc criterion holds; not_supported if both fail; inconclusive if SCF/tc missing
- comparators: material_280; literature: S020 (Al-driven fcc-bcc, SRO)
- evidence: limited (S020); novelty: not_assessed
- intended role: soft magnetic structural-functional alloy (design intent); risks: S020 reports SRO not represented by single-site CPA

## 282. material_282 - Co2Fe0.5Mn0.5Ge (L21)

- key: `Co0.50000000Fe0.12500000Ge0.25000000Mn0.12500000|L21`; folder: `material_282_Co2Fe0p5Mn0p5Ge_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 1.0}, "type": "Z"}]
- a = 10.8352 bohr (5.7337 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.5Fe0.5)Ge, Zt=29.50: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.50 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_283; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 283. material_283 - Co2Fe0.5Mn0.5Ga (L21)

- key: `Co0.50000000Fe0.12500000Ga0.25000000Mn0.12500000|L21`; folder: `material_283_Co2Fe0p5Mn0p5Ga_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8810 bohr (5.7580 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.5Fe0.5)Ga, Zt=28.50: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=4.50 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_282;material_284; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 284. material_284 - Co2FeAl0.5Ga0.5 (L21)

- key: `Al0.12500000Co0.50000000Fe0.25000000Ga0.12500000|L21`; folder: `material_284_Co2FeAl0p5Ga0p5_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Ga": 0.5}, "type": "Z"}]
- a = 10.8486 bohr (5.7408 A), Vegard estimate +-2%
- rationale: L21 Co2Fe(Al0.5Ga0.5), Zt=29.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_283;material_285; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 285. material_285 - Co2FeGa0.5Si0.5 (L21)

- key: `Co0.50000000Fe0.25000000Ga0.12500000Si0.12500000|L21`; folder: `material_285_Co2FeGa0p5Si0p5_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7677 bohr (5.6980 A), Vegard estimate +-2%
- rationale: L21 Co2Fe(Si0.5Ga0.5), Zt=29.50: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.50 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_284;material_286; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 286. material_286 - Co2Mn0.5V0.5Al (L21)

- key: `Al0.25000000Co0.50000000Mn0.12500000V0.12500000|L21`; folder: `material_286_Co2Mn0p5V0p5Al_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 0.5, "V": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.9489 bohr (5.7939 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.5V0.5)Al, Zt=27.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=3.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_285;material_287; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 287. material_287 - Co2Mn0.5Ti0.5Si (L21)

- key: `Co0.50000000Mn0.12500000Si0.25000000Ti0.12500000|L21`; folder: `material_287_Co2Mn0p5Ti0p5Si_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 0.5, "Ti": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.9018 bohr (5.7690 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.5Ti0.5)Si, Zt=27.50: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=3.50 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_286;material_294; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 288. material_288 - Co2Fe0.25Mn0.75Al0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Fe0.06250000Mn0.18750000Si0.12500000|L21`; folder: `material_288_Co2Fe0p25Mn0p75Al0p5Si0p5_L21`; role: discovery; group: G29_Co2MnFe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.25, "Mn": 0.75}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7880 bohr (5.7088 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.75Fe0.25)(Al0.5Si0.5), Zt=28.75: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=4.75 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_289; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 289. material_289 - Co2Fe0.5Mn0.5Al0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Fe0.12500000Mn0.12500000Si0.12500000|L21`; folder: `material_289_Co2Fe0p5Mn0p5Al0p5Si0p5_L21`; role: discovery; group: G29_Co2MnFe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.5, "Mn": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7774 bohr (5.7031 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.5Fe0.5)(Al0.5Si0.5), Zt=29.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_288;material_290; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 290. material_290 - Co2Fe0.75Mn0.25Al0.5Si0.5 (L21)

- key: `Al0.12500000Co0.50000000Fe0.18750000Mn0.06250000Si0.12500000|L21`; folder: `material_290_Co2Fe0p75Mn0p25Al0p5Si0p5_L21`; role: discovery; group: G29_Co2MnFe_AlSi
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 0.75, "Mn": 0.25}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7667 bohr (5.6975 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.25Fe0.75)(Al0.5Si0.5), Zt=29.25: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.25 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_289; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 291. material_291 - Co1.8MnPt0.2Si (L21)

- key: `Co0.45000000Mn0.25000000Pt0.05000000Si0.25000000|L21`; folder: `material_291_Co1p8MnPt0p2Si_L21`; role: discovery; group: G30_Co2Heusler_PtPd
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.9, "Pt": 0.1}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7773 bohr (5.7031 A), Vegard estimate +-2%
- rationale: L21 (Co0.9Pt0.1)2MnSi, Zt=29.20: heavy-element (<=10% of Co sites, 5 at.% total) substitution testing whether the half-metallic gap survives Co-site perturbation while adding spin-orbit-active 5d/4d states (S021: Co-site impurities tend to fill the gap).
- hypothesis: Moment follows Zt-24=5.20 muB; P_DOS drops below the unsubstituted parent because Co-site substitution introduces minority gap states.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_292; literature: S021 (Co-site impurity effect)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer with spin-orbit-torque-adjacent functionality (design intent); risks: heavy-element cost; SOC not included (sra)

## 292. material_292 - Co1.8MnPd0.2Si (L21)

- key: `Co0.45000000Mn0.25000000Pd0.05000000Si0.25000000|L21`; folder: `material_292_Co1p8MnPd0p2Si_L21`; role: discovery; group: G30_Co2Heusler_PtPd
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.9, "Pd": 0.1}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7680 bohr (5.6982 A), Vegard estimate +-2%
- rationale: L21 (Co0.9Pd0.1)2MnSi, Zt=29.20: heavy-element (<=10% of Co sites, 5 at.% total) substitution testing whether the half-metallic gap survives Co-site perturbation while adding spin-orbit-active 5d/4d states (S021: Co-site impurities tend to fill the gap).
- hypothesis: Moment follows Zt-24=5.20 muB; P_DOS drops below the unsubstituted parent because Co-site substitution introduces minority gap states.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_291;material_293; literature: S021 (Co-site impurity effect)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer with spin-orbit-torque-adjacent functionality (design intent); risks: heavy-element cost; SOC not included (sra)

## 293. material_293 - Co1.8FePt0.2Al (L21)

- key: `Al0.25000000Co0.45000000Fe0.25000000Pt0.05000000|L21`; folder: `material_293_Co1p8FePt0p2Al_L21`; role: discovery; group: G30_Co2Heusler_PtPd
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 0.9, "Pt": 0.1}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 1.0}, "type": "Z"}]
- a = 10.8961 bohr (5.7660 A), Vegard estimate +-2%
- rationale: L21 (Co0.9Pt0.1)2FeAl, Zt=29.20: heavy-element (<=10% of Co sites, 5 at.% total) substitution testing whether the half-metallic gap survives Co-site perturbation while adding spin-orbit-active 5d/4d states (S021: Co-site impurities tend to fill the gap).
- hypothesis: Moment follows Zt-24=5.20 muB; P_DOS drops below the unsubstituted parent because Co-site substitution introduces minority gap states.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_292; literature: S021 (Co-site impurity effect)
- evidence: limited (S003;S021); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer with spin-orbit-torque-adjacent functionality (design intent); risks: heavy-element cost; SOC not included (sra)

## 294. material_294 - Co2Mn0.8V0.2Si (L21)

- key: `Co0.50000000Mn0.20000000Si0.25000000V0.05000000|L21`; folder: `material_294_Co2Mn0p8V0p2Si_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 0.8, "V": 0.2}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.7459 bohr (5.6865 A), Vegard estimate +-2%
- rationale: L21 Co2(Mn0.8V0.2)Si, Zt=28.60: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=4.60 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_287;material_295; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 295. material_295 - Co2Fe0.5Cr0.5Si (L21)

- key: `Co0.50000000Cr0.12500000Fe0.12500000Si0.25000000|L21`; folder: `material_295_Co2Fe0p5Cr0p5Si_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 0.5, "Fe": 0.5}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Si": 1.0}, "type": "Z"}]
- a = 10.6876 bohr (5.6556 A), Vegard estimate +-2%
- rationale: L21 Co2(Fe0.5Cr0.5)Si, Zt=29.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_294;material_296; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 296. material_296 - Co2CrGa (L21)

- key: `Co0.50000000Cr0.25000000Ga0.25000000|L21`; folder: `material_296_Co2CrGa_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Cr": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ga": 1.0}, "type": "Z"}]
- a = 10.8867 bohr (5.7610 A), Vegard estimate +-2%
- rationale: L21 Co2CrGa, Zt=27.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=3.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_295;material_297; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 297. material_297 - Co2MnSn (L21)

- key: `Co0.50000000Mn0.25000000Sn0.25000000|L21`; folder: `material_297_Co2MnSn_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Sn": 1.0}, "type": "Z"}]
- a = 11.1171 bohr (5.8829 A), Vegard estimate +-2%
- rationale: L21 Co2MnSn, Zt=29.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=5.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_296;material_298; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 298. material_298 - Co2FeSn (L21)

- key: `Co0.50000000Fe0.25000000Sn0.25000000|L21`; folder: `material_298_Co2FeSn_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Sn": 1.0}, "type": "Z"}]
- a = 11.0769 bohr (5.8616 A), Vegard estimate +-2%
- rationale: L21 Co2FeSn, Zt=30.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=6.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_297;material_299; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: known_prior_art
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 299. material_299 - Co2FeSi0.5Ge0.5 (L21)

- key: `Co0.50000000Fe0.25000000Ge0.12500000Si0.12500000|L21`; folder: `material_299_Co2FeSi0p5Ge0p5_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Fe": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Ge": 0.5, "Si": 0.5}, "type": "Z"}]
- a = 10.7444 bohr (5.6857 A), Vegard estimate +-2%
- rationale: L21 Co2Fe(Si0.5Ge0.5), Zt=30.00: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=6.00 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_298;material_300; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

## 300. material_300 - Co2MnAl0.5Sn0.5 (L21)

- key: `Al0.12500000Co0.50000000Mn0.25000000Sn0.12500000|L21`; folder: `material_300_Co2MnAl0p5Sn0p5_L21`; role: discovery; group: G28_Co2MnFe_misc
- occupancy: [{"multiplicity": 2, "occupancy": {"Co": 1.0}, "type": "X"}, {"multiplicity": 1, "occupancy": {"Mn": 1.0}, "type": "Y"}, {"multiplicity": 1, "occupancy": {"Al": 0.5, "Sn": 0.5}, "type": "Z"}]
- a = 10.9994 bohr (5.8206 A), Vegard estimate +-2%
- rationale: L21 Co2Mn(Al0.5Sn0.5), Zt=28.50: complementary Co2-based composition filling a gap in the Zt / sp-element map of the portfolio.
- hypothesis: Moment follows Zt-24=4.50 muB; P_DOS>=0.9 when Zt is between 27.5 and 30.
- test: supported if converged SCF gives |M_cell-(Zt-24)|<=0.15 muB AND P_DOS>=0.90; partially_supported if P_DOS>=0.50 or the Slater-Pauling deviation is <=0.30 muB but not both; not_supported if P_DOS<0.50 and deviation >0.30 muB; inconclusive if SCF or DOS is missing/invalid
- comparators: material_299; literature: S016/S017 related Co2YZ compounds
- evidence: limited (S003;S017;S016); novelty: not_assessed
- intended role: MTJ / CPP-GMR ferromagnetic electrode (free or reference layer) or spin-injector layer; risks: GGA EF placement uncertainty; L21 order assumed perfect; estimated lattice

