# trend_review_088 - Mechanism/application change: heavy-element (Pt) functionalisation of the NiMnSb half-metal for spin-orbit-torque layers (2026-10-08 UTC)

Trigger (Section 6.1): application and mechanism change. T102 saturated the B2 Co-Fe front (235); T101 (corrected) saturated electron-count/site tuning of C1b NiMnSb (234). A different question remains open on the C1b front: what is the transport/Tc cost of introducing a heavy, spin-orbit-active element isoelectronically - the route by which a half-metal could gain SOT or orbital functionality (allowed for Pt <= 10% by Section 5).

## 1. Re-checked campaign evidence
- 132 NiMnSb: P_sigma 0.99998, Tc 983 K, rho 6.06 (anchored 11.155 bohr).
- Dopant rho is additive per dopant (T101 corrected; 062): Cu on Ni +2.3 (045), Co on Ni +4.6 (234), Si/Sn on Sb +4.6 (228/061); Tc follows electron count only.
- An isoelectronic X-site substitution (Pt for Ni, both 10 valence electrons) should therefore leave Tc nearly unchanged if the T101 rule holds; its rho cost is unknown and depends on how far the Pt 5d states lie from E_F in the majority channel.

## 2. External evidence
- S0337 Nishihaya et al. (arXiv 2412.11770, Dec 2024; abstract): epitaxial PtMnSb(001) films on GaSb show a near-half-metallic state with both spin bands crossing E_F and spin polarization above 90% (QSGW + ARPES); PtMnSb was among the first predicted half-metals.
- S0338 Freimuth, Bluegel, Mokrousov (PRB 103, 224414, 2021; arXiv abstract): first-principles SOTs in strained PtMnSb - field-like SOT depends strongly and linearly on strain, antidamping SOT moderately on shear strain.
- S0325 (registry): room-temperature SOT in NiMnSb; S0059: tunable damping in NiMnSb films.
- Summary-level (not verified): XMnSb (X = Ni, Pd, Pt, Co) have Tc 500-700 K experimentally; PtMnSb Tc about 560-582 K (U0189).
- Conflict: PtMnSb is described as only near-/pseudo-half-metallic (SOC-split Pt-derived bands at E_F, S0337), while NiMnSb is a true half-metal; scalar-relativistic CPA cannot capture SOC gap closure, a key limitation.

## 3. Problem -> evidence -> gap -> implication
Problem: add SOC-active Pt to a half-metal for SOT/orbital functionality without losing P, Tc or low rho. Evidence: PtMnSb and NiMnSb are isoelectronic half-Heuslers; SOT in both (S0325, S0338). Gap: Ni1-xPtxMnSb at small x not computed; cost of 5d disorder on the X site unknown. Implication: compute C1b Ni0.9Pt0.1MnSb (Pt 3.3 at.%) at the anchored lattice; test Tc invariance (T101) and the Pt impurity resistivity; SOC effects remain outside the method.

## 4. Coverage
Searches Q776-Q779 (WebSearch, arXiv abstracts). New sources S0337, S0338. Unverified U0189. Re-used S0325, S0059, S0022.

## Addendum (2026-10-08T05:35:54 UTC, after material 236) - T103: 5d (Pt) substitution in NiMnSb is method-limited
- 236 C1b Ni0.9Pt0.1MnSb (anchored 11.211): unique zero-field state (seed/release checked) with Pt -1.40 muB antiparallel, M 3.80 < SP 4.0, minority gap destroyed (minority DOS 18.9), P_sigma 0.770, rho 71.8, Tc_tc 527 K. Contradicts the near-half-metallic PtMnSb end member (S0337); attributed to ASA/single-site/no-SOC limitations. Heavy-element functionalisation is outside the method's reliable range; not pursued further.
