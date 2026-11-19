# trend_review_081: Family change from the saturated B2 Fe-Co solute front to low-moment L21 half-metals with Y-site V dilution for STT layers (2026-10-07 UTC)

**Trigger (Section 6.1):** a family and mechanism change. T92 (225) closed the B2 Fe-Co two-solute line: Ni and Cu interfere, and the closed-shell front (180/184/185) is saturated for single and paired solutes. trend_review_065 identified an open gap that remains unfilled: no cubic campaign point combines M < 1.0 muB/atom, P_sigma >= 0.99, rho < 20 uOhm cm and Tc > 800 K.

## 1. Re-check and new evidence
- **Unchanged since 065.** The device motivation is low-Ms storage layers that lower STT switching current: S0282 (2025, Mn3Ge MTJs) and S0106/S0002 (2025, CFGG low damping).
- **Earlier campaign attempts at this gap:**
  - 193-194 (Cu on the Co2MnSi Y site): M 1.12-1.14, Tc 771-828 K, P_sigma 0.986-0.988.
  - 130 (Co2Ti0.5Mn0.5Sn): M 0.87, but P_sigma 0.81 and rho 112.
  - 003 (isoelectronic Cr/Fe on Y): rho 42.
  - The Y site tolerates foreign atoms only if they keep the minority gap clean.
- **New source S0323 (Fujii, Ishida & Asano, JPSJ 63, 1881, 1994; CiNii abstract).** Band calculations for X2Mn1-xVxSi (X = Fe, Co):
  - The calculated moments and lattice parameters agree with experiment.
  - Co compounds show no DOS peak at E_F (Fe compounds do).
  - Heisenberg-estimated Tc decreases steadily with x for Co2Mn1-xVxSi.
  - A search summary (U0178, unverified) states that Tc of Co2Mn1-xVxSi decreases monotonically from x = 0 to 0.75.
- **CPA test.** V (5 electrons) on the Mn site lowers the Slater-Pauling count from 29 to 28 at x = 0.5 (M from 5 to 4 muB/f.u., i.e. 1.0 muB/atom). The test is whether CPA Mn/V disorder keeps the Co2MnSi minority gap and conduction (unlike Ti/Mn in 130).

## 2. Problem -> evidence -> gap -> implication
- **Problem.** STT layers need low M with high polarization and adequate Tc.
- **Evidence.** S0323 (theory) gives a clean minority channel in Co2Mn1-xVxSi with decreasing Tc.
- **Gap.** No campaign or verified data exist on its transport polarization or rho with Y-site disorder.
- **Implication.** Compute L21 Co2Mn0.5V0.5Si (Y = Mn0.5V0.5) as the gap-filling test.

## 3. Limitations
- S0323 is a 1994 theory paper; experimental Tc values are not verified.
- Co2VSi-rich alloys may not be single-phase L21 (unknown).

## 4. Coverage
- **Searches:** Q729-Q731.
- **New source:** S0323.
- **Unverified:** U0178.
- **Reused:** S0282, S0002.
- **Recent coverage:** device trend only (2025).

## Addendum (2026-10-07T12:14:05 UTC, after material 226) - T93: early-TM Y-site dilution closes the gap from above
- 226 L21 Co2Mn0.5V0.5Si: fit 10.741 (extension), M 0.957 (3.83/f.u. < SP 4.0), P_sigma -0.27, rho 78.1, Tc 624 K; minority gap just below E_F, V minority d states at E_F; V-Co J 0.3 meV. Not supported. Low-Ms gap remains open; early-TM (Ti, V) Y dilution excluded.

## Addendum (2026-10-07T12:59:14 UTC, after material 227) - T94: Z expansion in Co2FeZ lowers Tc and P
- 227 L21 Co2FeSn: vertex 11.433 (properties at 11.46 after one extension), M 5.63/f.u. (< SP 6), P_sigma 0.986, Tc 1049 K, rho 4.6 (ordered floor); flat minority conduction edge at E_F. Z series Si/Ge/Sn: P 0.9924/0.9922/0.986, Tc 1114/1065/1049 K. Frozen criteria met; mechanism refuted.
