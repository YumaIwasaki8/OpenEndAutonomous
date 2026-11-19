# trend_review_031 - family change: T27 closed; T28 rare-earth-free L1_0 Mn-based magnets opened (2026-10-03)

Trigger (Section 6.1): T27 (negative-polarization Mn2VZ electrodes, 110-112) has closed under its stopping rule, and the
search changes family, structure (cubic Heusler to tetragonal L1_0) and application (spintronic electrodes to
rare-earth-free permanent magnets). The next ten-material refresh is due after material 119.

## T27 closure (110-112), antisite map in L21 Mn2VGa (0 K CPA)
| defect | P_DOS | P_sigma | rho (uOhm cm) |
|---|---|---|---|
| none (101 / 111 ordered) | -0.92 / -0.91 | -0.84 | 33.8 |
| 20% Mn on V (110) | -0.90 | -0.57 | 49.1 |
| 10% V/Mn swap (111) | -0.75 | -0.70 | 82.2 |
| 10% V on Mn (112) | -0.60 | -0.84 | 57.5 |

Lessons:
1. Scattering of the conducting (minority) channel on the Y sublattice controls transport polarization.
2. Majority impurity states from V on Mn sites fill the pseudogap in the DOS but carry almost no current.
3. Therefore P_DOS and P_sigma can rank defects in opposite order.
4. The calculation reproduces the experimental moment trend (S0144) but not a transport-level penalty for V_Mn
   (snippet U0085), which points to interface, finite-T or B2 effects in the films.
5. Best T27 point: 101 (P_sigma -0.84, rho 33.8, Tc 622 K).

## T28 - Rare-earth-free tau-MnAl/MnGa (L1_0) permanent magnets

Research problem: high-anisotropy, high-moment magnets without rare earths. tau-MnAl is metastable and Mn-rich in
practice, and its magnetisation is eroded by antisite defects.

Evidence:
- S0146 (Sato et al. 2020, Sci Rep, abstract): perfectly ordered stoichiometric L1_0 MnAl is antiferromagnetic
  (six-fold magnetic superstructure along c), caused by Mn-Mn superexchange via Al p electrons. Ferromagnetism in
  conventional Mn-rich tau arises because excess Mn on Al sites suppresses that superexchange. The excess Mn couples
  antiferromagnetically to the Mn-site Mn (snippet-level detail, U0086).
- S0147 (Choi et al. 2023, JMMM, record): tuning magnetocrystalline anisotropy of L1_0 Mn1-xTMxAl (TM = Fe, Co, Ni).
- S0148 (Javaid et al. 2025, JMMM 172921, record; recent): DFT of native defects in Mn-Al(-C). Antisites are the most
  likely defects and erode magnetic performance (snippet: 1% Al antisite costs about 4% of K and over 3% of (BH)max,
  U0086).
- Snippet-level: tau-MnAl Tc of about 650 K; Ni substitution drives the alloy ferrimagnetic and collapses Tc
  (U0086).

What CPA can and cannot evaluate:
- Can: the sign and size of the antisite-Mn moment, the net Ms, mean-field Tc, and the energetics of the
  parallel/antiparallel antisite order.
- Cannot: magnetocrystalline anisotropy (no spin-orbit coupling in SRA), the six-fold AFM superstructure (needs a
  supercell), or tau-phase metastability.

Unresolved gap: a CPA estimate of how excess Mn on the Z (Al/Ga) sublattice reduces Ms and Tc.

Implication: the first T28 material is a Mn-rich L1_0 Mn(Al,Ga,Mn) alloy. Ga (isovalent, L1_0 MnGa exists) makes it
ternary. Test: antiparallel antisite Mn (seed-release mandatory), Ms reduction, and Tc against the snippet-level
650 K.

Stopping rule for T28: at most three materials unless Tc and Ms trends are reproduced; MAE claims are prohibited.

Limitations: all T28 evidence is abstract- or record-level; there is no experimental Ms or Tc number from a verified
source; the tetragonal geometry must be checked against the realised output.
