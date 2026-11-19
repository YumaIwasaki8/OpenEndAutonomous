# trend_review_073: Application change to high-resistivity, high-Ms Fe-Co soft magnets (Fe-Co-Mn-Cr), anchored by a 2026 experimental study (2026-10-06 UTC)

**Trigger (Section 6.1):** a change of target application (spin-polarizing layers to AC soft magnets) and of figure of merit (Ms together with resistivity rho). The Fe-Co spintronic thread is closed (T63-T70). The next ten-material refresh is due by 214.

## 1. What was re-checked and what changed
- **New 2026 evidence.**
  - S0295 (Oh et al. 2026, Materialia 46, 102707; Crossref metadata) studies metastable-engineered ferromagnetic Fe-Co-Mn-Cr alloys.
  - Search summary (U0151, unverified): Fe-Co alloys suffer low rho and high AC core loss. Fe40Co40Mn10Cr10 reaches 2.0 T with low coercivity. Single-phase bcc Fe42.5Co45.5Mn5.5Cr6.5 reaches rho 85.4 uOhm cm at 1.9 T.
  - The relevant engineering trade-off for AC actuators and high-frequency cores is therefore keeping Fe-Co's Bs while raising rho by several times.
- **Campaign mechanism evidence relevant to Mn and Cr in Co-rich bcc.**
  - 198/199/200 (T66/T67): Mn is ferromagnetic through Mn-Co bonds (Mn-Co 22-24 meV, Mn-Fe about 2 meV, Mn-Mn -37 meV), carries 2.7-3.1 muB, and its majority resonance at E_F raises rho.
  - 036-038: Cr on the B2 Fe sublattice is parallel (+1.7-2.0 muB), and Cr+Si/Al points have rho 74-83.
  - V is antiparallel (041/088: -0.5 muB; rho 27-50).
  - Mo/W (089/090/100): rho 34-57 at M 2.21-2.24.
  - The campaign has never computed Mn+Cr together, which is the composition class of the 2026 experiment.
- **Device context.** Hiperco/Permendur (Fe-49Co-2V) is the industrial reference (search summary; S0113 review). Low rho limits AC use.

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Raise the resistivity of high-Bs Fe-Co without losing Bs or Tc.
- **Evidence.** The 2026 experiment reports rho 85 at 1.9 T for bcc Fe42.5Co45.5Mn5.5Cr6.5 (U0151). The campaign shows Mn/Cr majority resonances drive rho, and Mn/Cr couple parallel through Co.
- **Gap.** No first-principles transport (residual rho, M, Tc) for this Fe-Co-Mn-Cr composition was found. How much of the measured 85 uOhm cm is intrinsic chemical-disorder scattering (CPA residual) versus phonon, magnon or microstructure?
- **Implication.** Compute A2 Fe0.425Co0.455Mn0.055Cr0.065 (single-phase bcc as reported) and compare M and residual rho with the experiment.

## 3. Limitations
- Experimental numbers are unverified (abstract not opened).
- A measured room-temperature rho includes phonon, magnon and defect contributions, while CPA gives the 0 K chemical-disorder residual. Expect CPA < measured.
- The experimental phase may be partially B2-ordered.

## 4. Coverage
- **Search:** Q647.
- **New source:** S0295 (2026).
- **Reused sources:** S0113, S0289 (2019), S0290 (2020).
- **Unverified:** U0151.
- **Recent:** 1-2 sources (2026; corrosion-Cr FeCo first-principles paper 2026 noted, not opened).

## Addendum (2026-10-06 UTC, after material 204) - T71: Cr flips antiparallel in disordered Fe-Co-Mn-Cr
- 204 A2 Fe0.425Co0.455Mn0.055Cr0.065: M 1.983 muB/atom (1.98 T at 0 K), rho 42.0 (0 K residual), Tc 1503 K, Mn +2.75, Cr -0.94. Not supported (2/4).
- Co-Cr is AF (-7.3 meV) in the mixed A2 shell, while Cr is parallel in the Co-only B2 sublattice (036-038). Mn and Cr majority resonances collapse majority conduction (P_sigma -0.15).
- Against the 2026 experiment (U0151, unverified), Bs is consistent (1.98 vs 1.9 T) and about half of the measured 85 uOhm cm is intrinsic chemical-disorder scattering.
- Optional next: the B2-ordered variant, where Cr would stay parallel.

## Addendum (2026-10-06 UTC, after material 205) - T72: B2 order makes Cr ferromagnetic (+0.2 T at constant rho)
- 205 B2 Fe0.425Co0.455Mn0.055Cr0.065 (Mn/Cr on the Co-coordinated sublattice): M 2.193 muB/atom (about 2.19 T), Cr +1.54, Mn +3.05, rho 45.9, Tc 1609 K. B2 is about 68 meV/atom below A2 (CPA). Supported.
- Co-Cr flips from AF (-7.3, A2) to FM (+6.4 meV, B2). An ordering anneal of the reported metastable alloy is predicted to raise Bs by about 10% without losing resistivity.
- 090 (FeCo-Mo4) still dominates on calculated objectives; 205's value is the experimentally realized composition.

## Addendum (2026-10-07 UTC, after material 206) - T73: Cr is the more efficient resistive solute in B2 Fe-Co-(Mn,Cr)
- 206 B2 Fe0.425Co0.455Mn0.02Cr0.10 (B Fe0.76Mn0.04Cr0.20): M 2.144, Cr +1.59 (still parallel at 20% B-site Cr), rho 57.3 (+25% vs 205), Tc 1541 K (-68 K). Supported.
- Mn->Cr at fixed solute: about +3.3 uOhm cm per at%, -0.014 muB/atom per at%, -20 K per at%. Cr's majority virtual-bound state is closer to E_F (majority DOS 12.8 vs 11.0 states/Ry).
- 090 (FeCo-Mo4: 2.22 / 57 / 1696 K) still dominates; the Fe-Co soft-magnet thread is closed. Next: family change with a new trend review (074).
