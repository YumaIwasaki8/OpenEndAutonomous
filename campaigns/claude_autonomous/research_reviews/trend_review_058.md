# trend_review_058 - Structural-family change within the 18-electron compensated class: quaternary (Y, LiMgPdSn) CrVTiAl spin-filter / spin-gapless phases and configurational disorder (2026-10-05)

## Trigger
The structural family changes from inverse XA (Ti2MnAl, 174) to quaternary Y (LiMgPdSn), and the 174 result challenges the starting T49 picture (Section 6.1). Ti/Mn antisites in Ti2MnAl filled the gap and decompensated the cell (P_DOS -0.88 -> +0.08; M 0.007 -> 0.072 muB/atom), but they did not quench the local moments (Mn 1.94 -> 2.20 muB). trend_review_057 remains the record for Ti2MnAl. The ten-material refresh is still due by 184.

## Re-checked / unchanged
- Small-net-moment policy: j/tc are skipped for compensated states. An assumed-order transition scale needs a frozen justification and must be labelled; the canonical Tc stays NA.
- Ordered-cell transport is diagnostic only.
- f_rho is not transferable to near-gapped compounds.
- The fcc 4-site mesh protocol is unchanged.

## Problem -> evidence -> gap -> implication

**Problem.** Fully compensated ferrimagnetic (FCF) spin filters / spin-gapless semiconductors (SGS) are attractive for room-temperature spin injection without stray fields. In the 18-electron class, which electronic phase is realised depends on atomic order. 174 showed that in Ti2MnAl a modest antisite level destroys the gap and the compensation.

**Evidence.**
- **S0265 (Venkateswara 2018, PRB 97 054407; abstract):**
  - CrVTiAl crystallises in the LiMgPdSn (Y) structure with a = 6.14 A;
  - ferrimagnetic transition near 710 K, very low moment, FCF;
  - Al-Cr/V antisite disorder; negative TCR without exponential activation (gapless/SGS-like);
  - DFT gaps of 0.58 eV (up) and 0.30 eV (down);
  - three configurations within 1 mRy/atom, implying a disordered mixture at finite T.
- **S0266 (Stephen 2019, PRB 99 224207; abstract):**
  - thin films show two-channel conduction: one disordered gapless channel plus one gapped channel (activation 0.1-0.2 eV);
  - the (111) stacking sequence decides the phase: Cr-V-Al-Ti is metallic, Cr-V-Ti-Al is spin-gapless, Cr-Ti-V-Al is spin-filtering;
  - the effect of substitutional disorder on the SGS phase was assessed (no numbers read).
- **S0267 (Winter 2020, arXiv 2011.01389; abstract):** in CrMNAl equiatomic quaternaries, CrTiNbAl and CrTiTaAl keep spin-asymmetric gaps (~0.1 eV) across atomic arrangements, i.e. they are disorder-robust spin filters (computational).
- **S0264 (Philip 2025):** A2-disordered Cr3Al keeps the FCF-SGS state with Tc 773 K.
- **S0268 (Kumar & Gupta 2025 review, abstract):** SGS and near-zero-moment Heuslers are an active growth/characterisation topic.
- **U0128 (snippet, unverified):** predicted Tc above 2000 K; bulk samples are a B2/A2/minor-Y mixture; the A2 and B2 phases are metallic.

**Gap.**
- The configurations were compared only as ordered cells (S0265, S0266). A partially exchanged configuration has not been modelled with CPA.
- With the Al sublattice fixed, the three Y configurations differ only in which of Ti/V/Cr sits on 4a (the site opposite Al). A Ti(4a)/Cr(4d) exchange therefore interpolates continuously between the spin-filter (Ti on 4a, sequence Cr-Ti-V-Al) and the metallic (Cr on 4a, sequence Cr-V-Al-Ti) arrangements.
- Whether such mixing closes only ONE spin channel, reproducing the measured two-channel behaviour of S0266, or both channels (174-like), is untested. KKR-CPA can test it.

**Implication for 175.** CrVTiAl in the Y structure, with Al on 4b.
1. Screen the three ordered configurations at the experimental lattice. This tests the S0265 energy near-degeneracy and the S0266 phase assignment.
2. Do a lattice scan of the spin-filter configuration.
3. Do one registered internal run with 25% Ti(4a)/Cr(4d) exchange.
4. Add a labelled assumed-order j/tc of the compensated state, benchmarked against the measured transition near 710 K (S0265). This rests on a frozen justification: experimental transition data exist for this very compound.

## Coverage
- Q542-Q546 (arXiv abstract pages, WebSearch).
- New sources: S0265 (2018), S0266 (2019), S0267 (2020), S0268 (2025).
- Reused: S0264 (2025), S0142.
- Unverified: U0128.
- Independent primary studies: S0265, S0266, S0267, S0264. Recent: S0264 and S0268 (both 2025).
