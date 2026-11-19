# trend_review_075: Family and application change to Fe-Ni-Co Invar alloys (low thermal expansion via magnetovolume coupling), plus the 10-material refresh (2026-10-07 UTC)

**Triggers (Section 6.1):**
- Ten completed materials since review 073 (204-211).
- A change of family and application: from magnetocaloric fcc HEAs to low-thermal-expansion Invar alloys.
- A result that challenges the existing interpretation: 211 showed that Mn-containing fcc HEAs can converge to a metastable parallel-Mn FM reference.

## 1. What was re-checked and what changed
- **Magnetocaloric fcc HEA thread (074; materials 207-211): closed.**
  - FM-reference Tc_tc exceeds experiment by about 300 K (T76).
  - Cr is the dominant, moment-costly Tc reducer, which locks M and Tc onto one line (T77).
  - Mn traps a locally unstable parallel state (T78).
  - The magnetic entropy change itself is not computable.
  - The remaining design space cannot be ranked reliably with this protocol.
- **Re-checked: quaternary Y-type Heuslers (007, 102, 118/119, 136/137, 175).**
  - Fe-containing Y-type compounds suffer quenched Fe and underestimated Tc (102).
  - CoFeCr(Al,Si) gives P_sigma 0.999 but rho 60-71 uOhm cm and Tc_tc about 480-500 K.
  - No new lever was identified; the thread remains closed.
- **Re-checked: Heusler spintronics.**
  - A 2026 review (J. Phys. D, "Vertical spintronic devices based on half-metallic Heusler alloys", search summary) and Surface-specific thermal depolarization (Commun. Phys. 2024, summary) emphasize room-temperature degradation of half-metallicity.
  - The campaign's best cubic half-metals (Co2MnSi-type 010/133: P_sigma 1.000, Tc_tc 908-959 K, rho 6-7; NiMnSb 132: 1.000/983/6.1) are unchanged.
- **New application: Invar / low-thermal-expansion alloys.**
  - Recent work extends super-Invar by multi-element ("high-entropy") doping:
    - S0302: Wang et al. 2026, Scripta Mater. 272, 117047 (Crossref metadata). The search summary (U0160) reports that (Fe64Ni32Co4)96Pt2Pd2 keeps low thermal expansion over 200-589 K.
    - Active-learning discovery of high-entropy Invars with CTE about 2e-6/K (search summary).
  - Mechanism theory:
    - S0303: Khmelevskyi & Steiner 2023, J. Phys. Chem. C 128, 605 (Crossref metadata): bond-repopulation mechanism of anomalous volume magnetostriction in Fe-Ni.
    - S0159: Sahoo 2025, arXiv: anomalies near the Invar composition of Fe-Ni.
  - The classic super-Invar composition is Fe63Ni32Co5 (search summary).

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Precision instruments, aerospace structures and shadow masks need near-zero thermal expansion over a wide temperature range. Invar loses its low CTE near Tc (about 500 K for Invar 36).
- **Evidence.**
  - The anomaly arises from the large spontaneous volume magnetostriction omega_s, which cancels lattice expansion until the moments disorder.
  - Pt/Pd doping reportedly extends the low-CTE range (U0160).
- **Gap.**
  - No systematic first-principles map exists of how dopants change omega_s, the moment-volume slope and Tc in super-Invar at the screening level.
  - KKR-CPA can compute the FM and nonmagnetic (NM) E(a) curves, M(a), and Tc for disordered fcc Fe-Ni-Co-X directly. These quantities give omega_s and d ln M / d ln a.
- **Implication.**
  1. Benchmark Fe63Ni32Co5 (FM and NM lattice scans) to establish the method's omega_s and Tc scale.
  2. Then test dopants (Pt/Pd <= 10% total, or earth-abundant alternatives) for a larger omega_s at a higher Tc.
- **Limitation.** The CTE itself (lattice anharmonicity, spin fluctuations) is not computed; omega_s and dM/dV are proxies.

## 3. Limitations
- Most recent sources are known only from metadata or summaries.
- The NM reference overestimates the volume collapse relative to a paramagnetic DLM state (general knowledge; DLM is not available in the protocol).

## 4. Coverage
- **Searches:** Q672-Q677.
- **New sources:** S0302 (2026), S0303 (2023).
- **Reused sources:** S0159 (2025), S0019, S0001.
- **Unverified:** U0160.
- **Recent sources (24 months):** S0302, S0159, and the J. Phys. D 2026 review (summary only).

## Addendum (2026-10-07 UTC, after material 212) - T79: FM/NM CPA is an unreliable absolute Invar proxy
- 212 A1 Fe63Ni32Co5: FM fit 6.803, NM fit 6.573 bohr -> omega_s 10.5% (about 5x experiment-like values); dlnM/dlna 2.6 (saturated FM); M 1.928; Tc_tc 973 K (about 1.9x the expected about 500 K); rho 4.9; P_sigma 0.88. Not supported.
- Only same-method dopant differences relative to 212 may be informative; otherwise close the family.

## Addendum (2026-10-07 UTC, after material 213) - T80: Pt2Pd2 raises Tc and FM stabilization via Fe-Fe exchange
- 213 A1 (Fe64Ni32Co4)96Pt2Pd2: Tc_tc 1008 K (+35 vs 212), J(Fe-Fe) 11.98 (+9%), E_NM-E_FM 195 (+59 meV/atom), omega_s 9.85% (preserved), M 1.911. Supported (narrow margin). Same sign/mechanism as S0302 (+89 K low-CTE range).
- Caveat: FM/NM lattices 1.2-1.5% larger than 212 (Vegard expects about 0.4%). Next: at most one earth-abundant dopant, then close the Invar thread.

## Addendum (2026-10-07 UTC, after material 214) - T81: Cu5 reproduces the Pt2Pd2 Tc gain at fixed volume; Invar thread closed
- 214 A1 (Fe63Ni32Co5)95Cu5: Tc_tc 1004 K (+31 vs 212), J(Fe-Fe) 12.07 (+9.4%) at unchanged a (6.805), E_NM-E_FM 149, omega_s 9.88%. Supported. Consistent with the Cu-induced +30 K Tc in Fe-Ni (U0163) and the +40 K low-CTE window (U0162).
- Static FM-CPA resolves dopant Tc gains of about +30 K but cannot rank Pt/Pd above Cu. Thread closed; next: trend_review_076 and return to validated spintronic/soft-magnet families.
