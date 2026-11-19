# trend_review_018 - family/application change: tetragonal D022 Mn3Z ferrimagnets for perpendicular STT-MRAM (2026-09-30)

Trigger (Section 6.1): change of structural family (cubic Heusler/bcc -> tetragonal D022), target application
(in-plane MTJ/CPP-GMR electrode -> perpendicular STT-MRAM free/reference layer) and mechanism (Slater-Pauling
half-metal -> ferrimagnetic Mn(2b)/Mn(4d) compensation with Delta1-type polarization). Also motivated by 065, which showed
the Co2(Mn,Fe)Si design space is saturated on this method's scale (Z-site Fe: +14 K Tc only).
Searches: Q188-Q194 (WebSearch, Crossref API, arXiv abstract page; AIP publisher pages 403, two mirrors failed with
certificate errors). New verified sources S0075-S0081.

## What was re-checked from trend_review_017
The validated Pareto set (010/009, 028, 032, C1b 061/045/062) and the CFAS benchmark (064: P 0.957) are unchanged; 065 adds
that the Mn-rich L21 Tc is set by the Y site. Closed directions T13-T16 remain closed. This review does not replace 017 for
cubic families; it opens a new direction.

## Trend T17: tetragonal Mn3Z (Z = Ga, Ge) for perpendicular STT-MRAM
- Problem: pMTJ free layers need high uniaxial anisotropy, low Ms (low switching current), high spin polarization and
  high Tc; CoFeB/MgO relies on interface anisotropy that does not scale well below ~10 nm.
- Evidence (foundational): Mn3Ga D022 is a partially compensated ferrimagnet, ~0.25 muB/atom, Tc > 730 K (decomposition
  onset), calculated P_DOS 88% (S0075, 2007). Epitaxial Mn3Ga films: Ms 0.11 MA/m, Ku 0.89 MJ/m3, PCAR 58% (S0080, 2011).
  Mn3-xGa keeps D022 for 0 <= x <= 1.15 with a ~constant and c growing (S0079, 2008; lattice a = 3.904, c = 7.091 A from a
  search snippet quoting it). Mn3Ge D022 films: Ms 73 kA/m, Ku 0.91 MJ/m3, PCAR 46%, DFT anisotropic polarization (S0076, 2012).
- Evidence (recent, 24 months): Cr on the 2b site of Mn3Ga reduces M (antiparallel Cr) and gives a ~780 K magneto-structural
  transition (S0078, 2025). Mn3Ge research has partly moved to the hexagonal non-collinear antiferromagnetic phase for
  anomalous-Hall devices (S0081, 2024), i.e. phase control between D022 and D019 is an active issue.
- Evidence (method-specific): KKR-CPA has been used on Mn3-xYxGe (Y = Ni, Pd, Pt) to design compensated D022 states with high
  spin polarization near x ~ 0.3 (S0077, 2017). KKR-CPA is therefore an established tool in this family.
- Unresolved gap: the mixed Z-site solid solution Mn3(Ga1-yGey) - electron-count tuning between the two D022 end members
  with the Mn sublattices intact - was not found in the documented search scope. Nor was a same-method comparison of P_sigma,
  rho and Tc across the Ga/Ge series.
- What AkaiKKR can and cannot evaluate: moments, compensation, P_DOS, P_sigma (Kubo, bulk), rho, Jij/Tc (mean field) are
  accessible. MAE/Ku, damping and Delta1-symmetry tunnelling filtering are NOT calculated (SRA, no SOC) and remain
  literature-based inferences. PCAR/tunnelling polarization are not P_sigma.
- Implication for the next calculation: a D022 benchmark-like point with Z-site CPA (Ga/Ge) tests electron-count control of
  the compensation and polarization; Pd/Pt substitution (S0077) is constrained by Section 5 (<= 10%) and is prior art.

## Conflicting/negative findings
- Measured PCAR (46-58%) is far below the calculated DOS polarization (88%); bulk calculations over-rate device polarization.
- Mn3Ge D022 is metastable/competes with D019 at high temperature; Mn3Ga decomposes above ~730-770 K, so any Tc above that
  is a mean-field order scale, not an accessible Curie point.

## Method risks registered for this family
- New Bravais lattice (bct, c/a ~1.86) and new 4-site mesh: realized geometry must be checked from the output.
- Lattice from experiment interpolation; volume scan at fixed c/a (c/a not relaxed).
- Ferrimagnetic ground state must be verified from site moment signs (seed/release if parallel alignment converges).
