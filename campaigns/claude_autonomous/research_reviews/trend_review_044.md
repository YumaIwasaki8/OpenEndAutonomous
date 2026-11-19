# trend_review_044 - family change: C1b Ni-rich defect test closed (135 not converged); T38 Co-free high-Tc quaternary (Y-type) Heusler NiCrMnSi opened (2026-10-04)

Trigger (Section 6.1):
- 135 (Ni1.3MnSb) failed numerically: no SCF convergence after 5 retries (residual-noise floor of the 30% Ni / 70%
  vacancy CPA on the C1b 4d site). The C1b defect line is not pursued further. Method lesson: avoid high-fraction
  TM/vacancy CPA.
- The front families are calibrated (132/133) and mapped (134). The remaining device-relevant gap is cost/criticality:
  every calibrated front point with Tc >= 1000 K contains 50% Co (L21 Co2(Mn,Fe)Z).

## Research problem -> evidence -> gap -> implication
Problem: MTJ/CPP-GMR electrodes need half-metals with Tc well above room temperature (surface depolarization at RT,
S0211). The best ones are Co-rich. Machine-learning screening programmes are now proposing multi-element, Co-free
Heusler candidates (S0217), but most are metastable.

Evidence:
- S0216 Onodera et al. 2020 JJAP 59, 073003 (abstract): first principles predicts a Tc of 1200 K for NiCrMnSi,
  comparable to Co2MnSi, without Co. Sputtered films on MgO show that the NiCrMnSi Heusler phase is metastable;
  templates are suggested.
- S0217 Hirohata et al. 2025 npj Spintronics 3, 32 (perspective, full text via PMC12310533):
  - ML screening for MTJ materials;
  - Y-NiCrMnSi is not thermodynamically stable and must be obtained as a metastable form (MBE on templates);
  - co-sputtered films (Ni:Cr:Mn:Si = 25.9:29.5:23.0:21.6) form multiple phases above 700 C;
  - CoIrMnAl, CoCrMnSi and Fe2CoAl are other candidates discussed.
- Campaign context:
  - Y-type quaternaries computed so far are CoFeMnSi (007: P_sigma 0.92, Tc 517 K), CoFeMnGe (102) and
    CoFeCr(Al,Si) (118/119: P_sigma 0.999, Tc about 490 K).
  - All are Co-containing with Tc < 520 K.
  - The refined substitution rule (130/131): low d-level contrast and mid-gap E_F are needed for disorder-tolerant
    transport.

Gap: the site configuration of NiCrMnSi (which Y-type variant is lowest) is not stated in the verified abstracts. No
verified calculation of its transport polarization, resistivity or disorder tolerance was found. Metastability makes
antisite disorder likely in real films.

Implication: T38 starts with NiCrMnSi (equiatomic, Y-type).
- Internal runs: the three Y-type site configurations at a common lattice, to identify the lowest; then a lattice
  scan; then a registered Cr/Mn (or tetrahedral-pair) antisite-disorder run, giving physical rho/P_sigma for a
  metastable film-like state.
- Calibration: L21 f = 0.92 (133) is the closest family factor for a Co-free full-Heusler-derived structure, used as
  an approximate guide only.
- Stay in T38 if calibrated Tc >= 1000 K and P_sigma >= 0.99 survive 10% antisite disorder with rho <= 30. Leave if
  the lowest configuration is not half-metallic or Tc collapses.

Sources: S0216, S0217 (new); S0211 (reused); campaign 007, 102, 118, 119, 130, 133.
