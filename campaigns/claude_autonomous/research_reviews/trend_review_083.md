# trend_review_083 - Family change: C1b NiMnSb front -> low-moment Y-type quaternary Heuslers; is the low-Ms gap physical or method-limited? (2026-10-08 UTC; also serves as the 10-material refresh due by 231)

Trigger (Section 6.1): family/mechanism change after T95 closed the C1b Sb1-xZx axis (228), and the ten-material refresh (last full refresh 078 at 221) falls due within two materials. The open campaign gap (trend_review_065/081): no cubic point with M < 1.0 muB/atom, P_sigma >= 0.99, rho < 20 uOhm cm and Tc > 800 K.

## 1. Re-check of campaign evidence bearing on the gap (unchanged data, new synthesis)
| id | material | M (muB/atom) | P_sigma | Tc_tc calc | rho | exp. Tc |
|---|---|---|---|---|---|---|
| 118 | Y CoFeCr(Al0.5Si0.5) | 0.62 | 0.999 | 478 K | 60 | ~540 K (CoFeCrAl, unverified U0091) |
| 119 | Y CoFeCr(Al0.25Si0.75) | 0.68 | 0.999 | 497 K | 71 | - |
| 102 | Y CoFeMnGe | 1.01 | 0.55 | 424 K | 46 | 711 K (S0004) |
| 007 | Y CoFeMnSi | 1.00 | 0.92 | 517 K | 129 | ~620 K (S0019) |
| 094 | B2 Co2Cr0.6Fe0.4Al | 0.93 | 0.988 | 586 K | 124 | ~760 K (summary, U0181) |
| 096 | XA Mn2Co(Al0.9Si0.1) | 0.52 | 0.958 | 864 K | 361 | - |
| 226 | L21 Co2Mn0.5V0.5Si | 0.96 | -0.27 | 624 K | 78 | - |

Re-checked observation: every Y-type and Cr-containing point UNDER-estimates the measured Tc (102 -40%, 007 -17%, 094 about -23%), opposite to the overestimate seen for Co2MnSi-type L21 (x1.0-1.1) and C1b NiMnSb (x1.35). The best low-Ms points (118/119) already satisfy P_sigma >= 0.99 at M about 0.6-0.7; they fail on Tc (and rho). If the Y-type Tc deficit is a method artefact, the low-Ms gap may be partly a method limitation rather than a physical one. This changes the implication of 118/119: the decisive test is a Y-type low-Ms half-metal whose experimental Tc is high and verified.

## 2. External evidence
- S0326 Enamullah et al., PRB 92, 224413 (2015) (arXiv abstract + Crossref): CoFeCrGe crystallises in the fully ordered Y-type structure with Ms 3 muB/f.u. (Slater-Pauling, 27 e) and transition temperature 866 K; CoMnCrAl is L21-disordered (Al exchanging with Cr/Mn) with Ms 0.9 muB and Tc 358 K. So a low-moment (0.75 muB/atom) ordered quaternary with experimental Tc > 800 K exists - directly inside the campaign gap on the M/Tc axes.
- S0162/S0163/S0164/S0165 (CoFeCrAl family, re-used): SGS/half-metal character, Cr-Fe antisite disorder governs film transport; Co-Cr antisites suppressed in CoMCrAl.
- Device need (re-checked, unchanged): low-Ms high-P layers lower STT critical current (S0282 2025, S0002 2025); search Q740 found only older Co2FeAl STT reviews (no new 2024-2026 primary verified) - recent coverage gap stated.
- Lead U0181 (summary only): Co2Cr0.6Fe0.4Al Tc 760 K, a = 0.5724 nm, Ms 3.2 muB/f.u.

## 3. Problem -> evidence -> gap -> implication
Problem: low-Ms half-metals with Tc > 800 K for STT layers. Evidence: experiment says CoFeCrGe (0.75 muB/atom) has Tc 866 K (S0326); campaign Y-type Cr points give 478-497 K. Gap: is the difference chemical (Ge vs Al/Si strengthens Cr/Fe-Co exchange) or a systematic Y-type mean-field underestimate? Implication: compute ordered type-I Y CoFeCrGe as a calibration benchmark with a registered stopping condition (one material); if Tc_tc >= 750 K, the low-Ms gap is fillable in-method and Ge-based CPA variants become exploitation targets; if Tc_tc <= 650 K, the Y-type Tc deficit is systematic and the low-Ms gap must be ranked with a calibrated (experimental-anchored) Tc in the final report.

## 4. Coverage
Searches Q738-Q743 (WebSearch, arXiv abstract page, Crossref). New source S0326. Unverified U0181. Re-used S0162-S0165, S0004, S0019, S0118, S0282, S0002. Failure: ar5iv full text certificate error; arXiv PDF unreadable via fetch -> abstract-level evidence only.

## Addendum (2026-10-08T01:36:53 UTC, after material 229) - T96: systematic Y-type Tc deficit
- 229 Y CoFeCrGe at 10.81 (vertex 10.86): type-I M 2.99 (= SP, matches Ms 3), P_sigma 0.994, Tc_tc 450 K, rho 34.7, Fe(4d) nonmagnetic; registered type-II (Fe 4b, Cr 4d) 17 meV/f.u. lower but ferrimagnetic M 2.08, P 0.07, Tc 479 K. Both orderings under-estimate the experimental 866 K by 45-48%. The deficit is chemistry-dependent (Ge largest), so calculated Tc cannot exclude Y-type low-Ms half-metals; type-I CoFeCrGe is the nearest gap point using experimental Tc (fails rho only). H-method-limit supported.

## Addendum (2026-10-08T02:23:10 UTC, after material 230) - T97: sp hole doping does not centre E_F in Cr-based Y-type hosts
- 230 Y CoFeCr(Ge0.75Ga0.25) at 10.86: M 2.75 (SP) but realised via Fe(4d) moment -0.21 rather than a rigid E_F shift; minority DOS at E_F 1.75 (229: 1.38); sigma_up halved by Ge/Ga disorder, sigma_dn x12 -> P_sigma 0.869, rho 64.4, Tc_tc 443 K. Not supported. Ordered CoFeCrGe (229) is the family optimum; low-Ms gap in Y-type Cr hosts limited by rho >= 35 uOhm cm in-method. Leave the family.
