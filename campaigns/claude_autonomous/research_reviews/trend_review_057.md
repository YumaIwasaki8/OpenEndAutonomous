# trend_review_057 - Family change: Ti-based inverse Heuslers / fully compensated ferrimagnetic spin-gapless semiconductors (FCF-SGS) and the role of chemical disorder (2026-10-05)

Trigger (Section 6.1): the alloy family and mechanism change. The campaign leaves the Co2FeZ antisite line (T47 saturated, T48 closed by the 150 reopening) for a Ti-based inverse (XA, Hg2CuTi-type) Heusler with an 18-electron, fully compensated configuration. The next ten-material refresh is still due by 184. trend_review_056 remains the record for the Co-Fe-Z Heusler front, and nothing in it is superseded.

## Re-checked / unchanged
- **Calibrations.** f_rho 0.88-0.94 (from Co/Fe transition-metal alloys) is NOT assumed transferable to a Ti-based near-gapless compound. Any rho here is reported uncalibrated.
- **Mesh protocol.** The fcc 4-site protocol (go 8, dos 12, j/tc 8, cnd 35, with a cnd 45 check) is retained.
- **Small-net-moment branch (Section 9).** A fully compensated state triggers the branch: j/tc are skipped unless separately justified. Earlier campaign compensated targets met two problems:
  - Mn2Ru0.5Ga (107) failed through a vacancy-CPA convergence stall;
  - the Mn3(Al,Z) D03 materials (052/053) needed seed-and-release runs because the default start converged to a parallel metastable state.
- **Seeding rule.** Seeds remain diagnostic; selected properties come from the zero-field state only.

## Problem -> evidence -> gap -> implication

**Problem.** FCF-SGS Heuslers promise zero stray field, fast (THz-range) dynamics and a 100% spin-polarized gapless channel, which suits STT/SOT memory and oscillator layers. However, the predicted compounds are ordered (XA) structures, and real samples are often heavily disordered. Two experiments on the same compound disagree:
- Ti2MnAl films were reported as SGS-like with high Tc and low magnetization (S0259, 2015).
- A 2024 bulk study reports a disordered cubic phase that is Pauli-paramagnetic, with superparamagnetic clusters and a negative TCR (S0261 bibliographic record; the abstract claims are only from a search snippet and are logged as unverified, U0126).

**Evidence.**
- **S0263 (Skaftouros 2013):** generalized Slater-Pauling behaviour of inverse Heuslers. With Z_t = 18 (Ti2MnAl: 2x4 + 7 + 3), M = 0.
- **S0260 (Ozdogan & Galanakis 2021):** Ti2MnAl is SGS only in the inverse (XA) structure. Its L21 ground state is an ordinary metal, and it stays cubic and compensated, unlike tetragonal-prone Ti2CoSi and Ti2VAs.
- **S0262 (Yang 2018):** the XA FCF state of Ti2MnAl survives up to 30 GPa, and the SGS character is lost and restored under pressure, so it is sensitive to band shifts.
- **S0264 (Philip 2025, Adv. Funct. Mater.):** Cr3Al is fully A2-disordered, yet it keeps compensated ferrimagnetism (0.1 muB/f.u., Tc 773 K) and SGS transport. Chemical disorder does not necessarily destroy FCF order.
- **S0142 (Galanakis 2007):** design principle of half-metallic fully compensated ferrimagnets (Cr2MnZ).

**Gap.**
- Whether Ti/Mn antisite disorder in Ti2MnAl destroys the local moments (which would explain the Pauli paramagnetism) or preserves an FCF state (as in Cr3Al) has not been tested with a disorder-explicit method within the documented scope.
- KKR-CPA is suited to this: it treats random site mixing on the XA sublattices (4a/4d Ti/Mn exchange interpolates XA -> L21b-type disorder) and gives local moments, DOS polarization and residual resistivity.

**Implication for 174.** Ti2MnAl XA (Ti 4a, 4c; Al 4b; Mn 4d).
1. Ordered-XA lattice scan: does PBE-KKR reproduce the FCF state (M about 0, |m_Mn| >= 1 muB, Ti antiparallel) and a near-gapless spin channel?
2. Internal occupancy run with 25% Ti(4a)/Mn(4d) exchange at the same lattice. If m_Mn collapses (by 50% or more) or |P_DOS| drops below 0.5, disorder explains the paramagnetic bulk report. If the moments and polarization survive, the disorder robustness is Cr3Al-like, and the paramagnetic report would need another cause (e.g. Ti/Al mixing or off-stoichiometry).

## Coverage
- Q534-Q541: WebSearch, Crossref, Europe PMC, APS abstract page, arXiv abstract pages.
- New sources: S0259 (2015), S0260 (2021), S0261 (2024, database record), S0262 (2018), S0263 (2013), S0264 (2025).
- Reused: S0142.
- Recent evidence: S0264 (Dec 2025) and S0261 (2024). S0261's abstract could not be opened (ScienceDirect 403), so its paramagnetism claim is unverified (U0126).
- No verified quantitative lattice constant or Tc of Ti2MnAl was read; S0259 states only "high Curie temperature".
