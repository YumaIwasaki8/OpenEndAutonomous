# trend_review_003 — 10-material refresh and application change (2026-09-28)

Trigger: Section 6.1 (>= 10 completed iterations: materials 001-010) and planned change of target application
(half-metal electrodes -> high-moment soft-magnetic alloys). Written new; trend_review_001/002 remain the records
for iterations 001-010.

## Part A. What the first ten materials established (re-check of T1-T5)
- T1 electron counting (re-checked, strengthened): in L21 Co2(Mn,Fe)Z the calculated P_DOS falls
  0.87 -> 0.81 -> 0.55 -> 0.17 for 29.0 / 29.1 / 29.25 / 29.5 e/f.u. (materials 004/009, 010, 005, 001), and
  mean-field Tc rises 851 -> 959 -> 991 -> 1099 K. Literature basis unchanged (S0005, S0006 2025, S0011).
- T3 disorder (re-checked, quantified): residual CPA resistivity is set by the chemical/magnetic contrast of the
  disordered species, and is strongly nonlinear in valence contrast: 50% Si/Ge 6.3 < 10% Fe (Y) 7.3 < 50% Mn/Fe
  8.6 < 10% Fe + 10% Al 10.3 < 25% Ga 13.7 < 50% Al 19.0 < 25% Cr 42 < quenched Mn_Co 68 < tetrahedral Fe/Co
  swap (Y-type) 129 uOhm cm. Literature: Mn_Co benign / Co_Mn harmful (S0017, S0018); FeRuCrSi random TM
  disorder destroys polarization (S0003, 2024/2026); CoFeMnSi PCAR 0.64 with disorder (S0019).
- T2 device need (re-checked): record Heusler TMR from Mn-rich, lightly Fe-doped Co2(Mn,Fe)Si (S0023, 2016);
  CFGG lowers STT critical current (S0002, 2025); ultralow damping in Co2MnZ (S0020). The campaign's best
  balanced electrode candidate (material_010, Co2Mn0.9Fe0.1Si) sits in that experimental optimum region.
- Unchanged gap: interface TMR, damping and antisite energetics cannot be computed here.
- Decision implication: the Co2(Mn,Fe)Z front is mapped; further local steps give changes comparable to the
  method's systematic uncertainty (PBE gap placement, unrelaxed lattice). A different application can reuse the
  quantified scattering rules.

## Part B. New trend T6: high-moment, high-resistivity soft-magnetic alloys for high-frequency cores
- Research problem: high-frequency inductors/motors need large saturation magnetization Ms (to shrink cores),
  high Tc (thermal robustness) and HIGH electrical resistivity (eddy-current suppression). FeCo alloys have the
  highest Ms of bulk crystalline alloys but low resistivity; all solute additions reduce Ms (search record for
  FeCo reviews; unverified detail U0011).
- Recent evidence: ML-guided design of Fe-based soft magnets predicts Ms 1.54-2.09 T across Fe-Si-B-based
  compositions and aims at Co/Ni-free alternatives (S0024, 2025 preprint). A 2026 study adds Cr to Fe70Co30 for
  corrosion and reports Cr-driven Ms dilution (U0012, abstract not accessible). FeCoNi(AlSi)x high-entropy alloys
  reach rho 69.5 uOhm cm at Ms 1.15 T for x = 0.2 (FCC) and ~100 uOhm cm for BCC x = 0.8 but Ms drops to 0.46 T
  (S0025, full text) - an explicit Ms-vs-rho trade-off measured in a multi-component solid solution.
- Method evidence: KKR-CPA and Wannier-CPA reproduce Fe-based alloy moments (Slater-Pauling behaviour) and
  can deliver Kubo residual resistivity (S0026 abstract; high-throughput KKR-CPA claims in search records).
- Unresolved gap: which additive gives the largest resistivity per unit loss of moment in bcc FeCo, and whether
  the campaign's "valence-contrast impurities scatter strongly" rule translates into a design principle for
  soft magnets (maximize rho per unit Ms loss) is not established in the verified sources.
- Implication for the next calculations: AkaiKKR-CPA can compute M, Tc (mean-field) and residual rho of
  bcc/B2 Fe-Co-X alloys directly. Coercivity, magnetostriction, anisotropy and core loss cannot be computed and
  must stay inferred/unverified. Residual CPA rho is a lower bound to room-temperature rho (phonons/magnons
  excluded) but ranks additives by intrinsic alloy scattering.

## Conflicts / cautions
- Industrial FeCo-2V relies on ordering/ductility control not captured by CPA; B2 ordering of FeCo lowers rho.
- Al/Si in Fe promote D03/B2 order at higher contents; A2 CPA represents the quenched disordered state only.

## Recent-coverage statement
Recent (<= 24 months) verified: S0024 (2025), S0002 (2025), S0006 (2025), S0009 (2025), S0003 (2024/2026).
The 2026 FeCoCr and 2025 FeCo nanocrystalline records were not accessible (recorded as unverified leads).

## Sources (stable IDs)
S0002, S0003, S0005, S0006, S0017, S0018, S0019, S0020, S0023, S0024 (new), S0025 (new), S0026 (new).
