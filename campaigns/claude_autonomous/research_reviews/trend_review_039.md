# trend_review_039 - family change: T34 closed (Ni-Co-Mn-In austenite); T35 Co-substituted Fe4N antiperovskite (negative-polarization nitride electrodes) opened (2026-10-04)

Trigger (Section 6.1): T34 closed after its three materials (126-128). The search returns to the campaign's spintronic
targets (|P_sigma|, Tc, rho), but in a family not yet sampled:
- family: Ni-Mn-In metamagnetic Heusler -> gamma'-Fe4N-type antiperovskite nitride (E21);
- target: austenite Tc -> bulk transport spin polarization of a negative-polarization ferromagnet;
- mechanism: Co-Mn exchange / Mn-Mn frustration -> how substitutional (CPA) disorder affects a minority-dominated
  Fermi surface and the campaign's DOS-vs-transport decoupling.
The ten-material refresh (120-129) is due after material 129; it will be written as trend_review_040.

## T34 closure (126-128)
- 127 Ni50Mn35In15 benchmark: Tc_tc 370 K vs 324 K measured (S0185), +14%.
- 126 vs 127: Co doubles the X-Mn exchange (Co-Mn 12.5-13.7 vs Ni-Mn 5.9-6.7 meV), raises Tc_tc by about 60 K and
  enlarges the parallel-over-antiparallel Mn(Z) margin from 0.63 to 2.44 mRy/cell.
- 128 B2 Y/Z disorder at the 126 composition: Tc_tc 432 -> 337 K, through antiferromagnetic Mn-Mn second neighbours
  (-5.45 meV). This reproduces the experimental direction (S0182).
- Open but outside method: the ferrimagnetic Mn(Z) tendency (needs DLM / non-collinear treatment).
- Method lesson: an fcc 4-site cell with identical Y/Z types breaks the j-stage pair search (apairs symmetry error).
  A B2 limit must be computed in the primitive sc 2-site cell (128 run_004 cross-check: 0.08 mRy/cell, Tc -0.7%).

## Research problem -> recent evidence -> gap -> implication (T35)
Problem: negative-spin-polarization ferromagnets enable inverse/sign-reversible TMR and spin injectors. Fe4N is the
prototype: a cheap, rare-earth-free nitride with a Kubo transport polarization predicted near -1 (S0193).

Evidence (verified this step):
- S0193 Kokado et al. 2006 PRB 73, 172410 (abstract): tight-binding Kubo analysis fitted to first principles;
  |P_sigma| almost 1.0 near E_F for bulk Fe4N; N increases |P| relative to fcc Fe.
- S0194 Monachesi et al. 2013 PRB 88, 054420 (abstract): GGA reproduces the Fe4N moment and volume; Fe(I) about
  3 muB, Fe(II) close to bcc Fe. Mn prefers Fe(II) (AFM there), Ni prefers Fe(I), and Co shows no strong site
  preference and couples ferromagnetically. This justifies random Co on both Fe sublattices in CPA.
- S0195 Meinert 2016 JPCM 28, 056006 (abstract): exchange + Monte Carlo Tc. Fe4N 668 K, Co4N 827 K, Mn4N 710 K.
  The Fe(II)-Fe(II) intra-sublattice coupling in Fe4N is strongly negative and reduces Tc.
- S0196 Ma et al. 2023 ACS Appl. Electron. Mater. 5, 5954 (abstract): Fe/MgAlOx/Fe4N MTJ shows -26.7% TMR at room
  temperature with bias-controlled sign reversal. This is the current device use of negative-polarization Fe4N.
- S0197 Ito et al. 2025 Commun. Mater. 6 (abstract): Co or Mn partially replacing Fe tunes the magnetostriction of
  Fe4N from -121 ppm (Fe4N) to +46 ppm (Fe2.3Co1.7N). The DOS at E_F controls lambda_100 and the intrinsic damping.
- S0198 Yu et al. 2026 arXiv 2609.28864 (abstract, preprint): Fe4-xCoxN films grown across x. First principles finds
  E_F on a pronounced minority-spin DOS peak at x = 0.8, and results that depend strongly on how atomic disorder is
  treated (smearing).
- S0199 Dainone et al. 2024 JAP 136 (abstract): epitaxial Fe4N/MgO on GaAs as a spin injector; ferromagnetic down
  to 1 nm.
- Snippet-only (U0104): experimental Fe4N lattice parameter about 3.79-3.80 A; Ms about 890 emu/cc.

Gap: the transport polarization of Co-substituted Fe4N with real substitutional disorder has not been reported within
the documented scope. S0193 treats ordered Fe4N only. S0198 flags disorder treatment as decisive at x = 0.8, where E_F
meets a minority peak. Whether that peak carries current is exactly the DOS-vs-Kubo question the campaign resolved for
Co2MnSi (124/125: in-gap DOS, no current). CPA treats the disorder directly; Kubo-Greenwood gives sigma_up/down.

Method risks (from 122):
- Nitrides need ewidth of about 2 Ry (N 2s).
- Small-MT transition-metal(II) spheres can leak 3p core charge and corrupt E(a) scans.
- The scan must therefore be checked for an implausible monotonic slope. If it appears, properties will be taken at
  an estimated lattice as conditional predictions.

Implication: start T35 with Fe3.2Co0.8N (x = 0.8, random Co on Fe(I) and Fe(II)), with three questions:
- Does CPA place E_F on a minority peak?
- Does P_sigma stay strongly negative?
- Does Co raise the mean-field Tc by weakening the negative Fe(II)-Fe(II) coupling?
Stay in T35 if |P_sigma| >= 0.7 with Tc_tc >= 700 K. Leave if Co disorder destroys the negative transport
polarization, or if the E(a) scan is method-invalid and the properties stay too conditional.

Sources: S0193-S0199 (new); S0174-S0176 (122 nitride context); U0104.
