# trend_review_054 - Ten-material refresh (163-168) and T45 consolidation: minority-selective disorder in Fe-Co-Si Heuslers; T46 opened: decoupling DOS and transport polarization (2026-10-05)

Trigger (Section 6.1): ten-material refresh (the last was trend_review_052 for 153-162, due by 172) and a result that challenges the interpretation (168: P_DOS < 0 with P_sigma 0.98). The next refresh is due by 178.

Re-checked / unchanged:
- f_rho 0.88-0.94;
- Tc factors f(C1b) 1.35, f(L21) 0.92, f(Mn-B2) 0.48. No XA calibration. Fe2CoSi experiment Tc 1038 K (S0051) vs calculated about 1000-1110 K suggests the factor is near 1, but this is not adopted;
- the 4-site cnd 35 mesh effect is small: 166 -0.0004 and 168 -0.001 in P_sigma; rho +0.1% and +2.5%.

## Results 163-168

| Material | Composition / sites | P_sigma | rho | Tc_tc (K) | P_DOS | Note |
| --- | --- | --- | --- | --- | --- | --- |
| 163 | L12 Ni3(Fe0.8Al0.2) | 0.49 | 8.3 | 624 | - | wrong-sublattice sp |
| 164 | XA Fe(4a) / Fe0.95Al0.05(4c) / Si / Co | 0.933 | 18.5 | 1013 | - | sp on minority site; 039 at the same e count: 0.850 |
| 165 | Al on Co(4d) | 0.942 | 14.6 | 1006 | - | metastable; favoured state 0.925 / 20.4 |
| 166 | Fe1.75Co1.25Si (x = 0.75) | 0.965 | 10.5 | 1109 | +0.31 | - |
| 167 | Fe1.5Co1.5Si (x = 0.5) | 0.973 | 9.1 | 1180 | +0.17 | - |
| 168 | Fe1.25Co1.75Si (x = 0.25) | 0.981 | 7.0 | 1186 | -0.09 | new low-rho Pareto point between 145 and 161 |

**Consolidated mechanism (T45).** In Fe-Co-Si inverse/regular Heusler alloys, the minority E_F states live on the tetrahedral 4c/4d network. Disorder on that network is minority-selective:
- Fe/Co mixing on 4c, or sp atoms on 4c/4d, strongly scatters minority band-edge states;
- the majority sp-d channel is scattered weakly by Fe/Co mixing, but strongly by sp atoms.

So TM disorder (166-168) beats sp disorder (164/165). The best members trade a negative or small P_DOS for a near-unity P_sigma. This is the TM-disorder generalisation of the T43/T44 sublattice rule.

## Research problem -> evidence -> gap -> implication

**Problem.** Device figures of merit differ:
- TMR depends on interface DOS/symmetry;
- CPP-GMR depends on bulk spin-scattering asymmetry (beta).

The calculation shows the DOS optimum (x = 0.75) and the transport optimum (x <= 0.25) separating in Fe1+xCo2-xSi.

**Evidence.**
- S0253: TMR maximum at x = 0.75, attributed to E_F in the pseudogap.
- S0074/S0047: Z-site Al/Si tunes E_F through the gap of Co2FeAl1-xSix (E_F at gap centre for x = 0.5; record/abstract).
- S0002 (Barwal, Suto, Sakuraba 2025, arXiv abstract; journal version S0106, Sci Rep 2025): CPP-GMR with Co2FeGa0.5Ge0.5 free layers, where low damping and spin-scattering asymmetry reduce the STT critical current. This is a current device need for bulk asymmetry.
- S0048: Co-Fe disorder is the most favourable disorder type and lowers DOS polarization.
- S0242 (2025): structural order control in Co2FeAlxSi1-x.

**Gap.** Can one composition keep bulk P_sigma >= 0.98 (strong 4c Fe/Co disorder, Co-rich) while restoring positive P_DOS by pulling E_F below the minority edge with Z-site Al? T44 warns that Z-site sp scatters only the majority channel (a rho cost). Whether a small Al dose suffices is untested.

**Implication for 169 (T46).** Fe1.25Co1.75Si0.875Al0.125 (x = 0.25, Z Si0.875Al0.125, 29.625 e). Expected:
- P_DOS returns to > 0 (E_F below the edge);
- P_sigma stays >= 0.975;
- rho rises modestly (<= 10).

Failure modes:
- rho cost too high: wrong-sublattice scattering dominates;
- P_sigma drops: E_F moves into the 4c/4d minority states of the dip.

## Coverage
- Q511-Q512 (WebSearch);
- arXiv abstract 2508.02101 (S0002, already registered; journal version S0106);
- registry reuse: S0253, S0255, S0048, S0047, S0074, S0242, S0247;
- Nature (Sci Rep) page blocked by login redirect, so the arXiv abstract was used.
