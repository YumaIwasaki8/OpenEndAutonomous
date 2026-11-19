# trend_review_056 - Ten-material refresh (164-173): T45-T47 consolidated; T48 opened: Co/Fe antisite disorder in the in-gap (29-electron) Co2FeAl regime (2026-10-05)

Trigger (Section 6.1): ten-material refresh (the last full refresh was 054 at 169, covering 163-168; this one covers 164-173) and a change of electronic regime (30 e minority-edge -> 29 e in-gap). The next refresh is due by 184.

Re-checked / unchanged:
- f_rho 0.88-0.94;
- Tc factors (no XA/L21-Co2FeSi calibration). Measured Tc agree within 1-3%: Co2FeSi 1100 K vs 1114 K (170); Co2FeGe 1060 K vs 1065 K (173). The L21 factor of 0.92 is therefore not applied to Co2FeZ;
- the 4-site cnd 35 -> 45 mesh effect is below 0.002 in P_sigma, and 0-11% in rho (non-monotone in Co-rich members).

## Consolidated findings (164-173)

| Material | Composition / disorder | P_sigma | rho | Tc_tc (K) | P_DOS | Note |
| --- | --- | --- | --- | --- | --- | --- |
| 164 | Fe2CoSi XA, sp on minority site | 0.933 | 18.5 | - | - | - |
| 165 | Fe2CoSi XA, sp on minority site | 0.942 | 14.6 | - | - | metastable |
| 166 | Fe1+xCo2-xSi, x = 0.75 | 0.965 | 10.5 | - | +0.31 | - |
| 167 | Fe1+xCo2-xSi, x = 0.5 | 0.973 | 9.1 | - | +0.17 | - |
| 168 | Fe1+xCo2-xSi, x = 0.25 | 0.981 | 7.0 | - | -0.09 | - |
| 169 | x = 0.25 + Z Al | 0.973 | 9.4 | - | - | Z-site sp costs majority conduction |
| 170 | Co2FeSi, 10% DO3 Co/Fe exchange | 0.992 | 6.55 | 1114 | -0.22 | ordered control 0.950 |
| 171 | Co2.2Fe0.8Si, Co_Fe only | 0.982 | 4.8 | 1038 | - | - |
| 172 | Co2.1Fe0.9Si, two-sided | 0.990 | 5.55 | 1073 | - | - |
| 173 | Co2FeGe, swap | 0.992 | 6.42 | 1065 | - | - |

**Mechanism (T47).** In 30-electron Co2FeZ (Z = Si, Ge), E_F lies at a flat minority conduction-band edge (negative P_DOS; S0256). Co/Fe antisites (Co_Fe resonance plus Fe_Co on the tetrahedral network) localise these edge states. The majority sp-d channel is little affected, so P_sigma is about 0.99 at rho of about 5-7.

**Front (P_sigma / rho / Tc / M).**
- 145 B2 Co50Fe45Ni5: 0.974 / 3.9 / 1763 / 2.13
- 171: 0.982 / 4.8 / 1038 / 1.25
- 172: 0.990 / 5.55 / 1073 / 1.25
- 170, 173: 0.992 / 6.4-6.55 / 1065-1114 / 1.25-1.29
- 161 B2 FeCo-Al: 0.991 / 8.7 / 1780 / 2.15

## Problem -> evidence -> gap -> implication

**Problem.** The Heusler front points have negative P_DOS (unfavourable for MgO-TMR). Does Co/Fe antisite disorder help, or harm, in a regime where E_F lies inside the minority gap (29 e, Co2FeAl)? In that regime there are no edge states to localise, and antisites may instead create in-gap states.

**Evidence.**
- S0256: ordered Co2FeAl current polarization about 100%.
- S0118 (Miura 2004, KKR-CPA): Co-(Cr,Fe) disorder reduces P_DOS in Co2(Cr,Fe)Al via antiferromagnetic antisite coupling, while B2 (Y-Z) disorder preserves it. This is contradictory evidence for antisite benefits.
- S0258 (Zhang 2018, Sci Rep): Co2FeAl films on GaAs show RT spin-resolved ARPES polarization of 58%, falling to 29% for ultrathin films.
- S0236: Co2FeAl/MgO TMR up to 330% at RT.
- S0043 (2026): B2 disorder in Fe-Co-Al Heuslers lowers the moment.

**Gap.** There is no calculation of bulk transport polarization vs Co/Fe antisites in Co2FeAl.

**Implication for 174.** Co2FeAl with the same 10%/20% DO3 exchange as 170.
- Supports the regime boundary if P_sigma stays >= 0.985 with positive P_DOS (a TMR + CPP-GMR dual candidate).
- If the antisites create in-gap minority states (S0118), P_sigma falls and the benefit is confined to the 30-e edge regime.

## Coverage
- Q531-Q533 (WebSearch, Crossref);
- new S0258;
- reuse S0118, S0236, S0256, S0043 (2026), S0002 (2025), S0041 (2024).

## Addendum (2026-10-05, after execution)
The T48 test was executed as reopened internal run material_150/run_004_DO3swap10, because Co2FeAl L21 already exists as material_150 (commit refused the duplicate key). Result: 10% Co/Fe exchange gives P_sigma 0.982, rho 7.37, Tc_tc 1185 K, and P_DOS +0.42 -> -0.27 (in-gap antisite states; consistent with S0118). The exchange costs 11.1 mRy/cell. T48 is closed: the antisite benefit is confined to the 30-e minority-edge regime. The next new material (174) must leave the Co2FeZ antisite line.
