# trend_review_021 - ten-material refresh (070-078): Fe-Si-Al soft-magnet closure, electrode robustness, and return to low-damping Fe-Co (2026-09-30)

Trigger (Section 6.1): nine completed materials since trend_review_020 (070-078), with 079 due inside the ten-block, and
a change of family/application: the Fe-Si-Al soft-magnet family (T18) is closed after 078, and the next decision returns
to Fe-Co-based bcc alloys with a different target (Gilbert-damping proxy for MRAM/STO free layers). The review is
written now instead of after 079 so that the family change is covered by current content.
Sources re-checked: S0090 (2017 Fe-6.5Si melt spinning), S0085 (1977 Fe3Si residual rho), S0074 (2009 CFAS),
S0052 (2016 Schoen, Co25Fe75 ultra-low damping), S0054 (2024 Lu, chemical-disorder damping of FeCo), S0053 (2020
Smith, Fe-V/Fe-Al damping). New verified in this refresh (Q216-Q219): Mankovsky 2013 PRB 87 014430 (KKR-CPA
linear-response damping for bcc Fe-Co, Fe-V), Lee 2017 Nat Commun 8 234 (epitaxial Co25Fe75, alpha < 1.4e-3), Kanada
2017 AIP Adv (Fe1-yCoy)98Al2 films, alpha_eff 0.002 and Ms ~1800 emu/cc at y = 0.2-0.3 (abstract read).
Recent (24-month) sources: S0054 (2024), S0082/S0083 (2024-2025, soft magnets).

## Results of the block (0 K KKR-CPA, PBE, SRA)
| id | material | outcome | key numbers |
|---|---|---|---|
| 070 | Fe0.75Si0.155Al0.095 B2 | supported | rho 64.0 (x5.4 vs D03 068), M 1.357; D03 31 meV/atom lower |
| 071 | Fe0.70Co0.05(Si,Al)0.25 B2 | not supported | Co lowers M (1.320) |
| 072 | Fe0.80Si0.12Al0.08 B2 | supported | M 1.641, rho 55.7, Tc 1221 K |
| 073 | Fe0.80Si0.12Al0.08 D03 | partial | rho 34.9, M 1.653 |
| 074 | Co2(Mn0.9Fe0.1)(Si0.9Mn0.1) L21 | partial | P 0.9996, rho 20.9; antisite rho 43 |
| 075 | Co2Mn0.3Fe0.7Si L21 | supported (Pareto) | P 0.988, rho 8.1, Tc 1120; antisite rho x1.03 (Fe(X) parallel) |
| 076 | 075 + 15% Al on Z | not supported | P 0.984 (PBE gap placement), rho 11.8 |
| 077 | Fe0.85Si0.09Al0.06 B2 | supported (Pareto) | M 1.903, rho 40.6, Tc 1409 K |
| 078 | Fe0.85Si0.09Al0.06 D03 | partial | M 1.891, rho 31.5; D03/B2 rho ratio 0.78; D03 11 meV/atom lower |

## Trend status after re-check
- T18 (Fe-Si-Al soft magnets, reviews 019/020): problem = eddy loss vs Bs. Evidence: residual rho is controlled by the
  Fe x sp mixing variance on Fe-containing sublattices; the D03/B2 rho ratio rises 0.18 -> 0.63 -> 0.78 from 25 to 15%
  sp, so Fe-rich alloys keep their intrinsic rho after annealing. Gap: K1/lambda_s not calculable; phonon rho at RT not
  included. Status: CLOSED; 077/078 (and 072) enter the soft-magnet ranking.
- Spin electrodes (T1-T5): antisite robustness is now characterised; Fe on the Y sublattice makes Co/Fe antisites benign
  (075), Mn(X) antisites double rho (001, 075). PBE gap placement prevents Al electron-count tuning from raising P in
  Fe-rich hosts (076, 064). Status: mature; no further exploitation planned.
- Method map (020) unchanged: reliable for ferromagnetic Fe/Co alloys; Tc overestimated ~50% for itinerant Fe alloys;
  unreliable for frustrated Mn ferrimagnets.

## Re-opened direction T19: low-damping Fe-Co-X bcc free layers (re-check of T9/T11 from reviews 011-013/017)
- Research problem: STT-MRAM free layers and STO/magnonic layers need alpha ~1e-3 with high Ms; the verified mechanism
  is that intrinsic Gilbert damping in Fe-Co scales with N(E_F), and polycrystalline/epitaxial Co25Fe75 shows a sharp
  N(E_F) minimum at the same composition as the damping minimum (S0052; Lee 2017). KKR-CPA linear-response damping for
  bcc Fe-Co and Fe-V exists (Mankovsky 2013), and chemical disorder changes local damping via N(E_F) (S0054, 2024).
  Al additions (2%) keep alpha_eff ~0.002 at Ms ~1800 emu/cc (Kanada 2017); V/Al lower damping of Fe (S0053).
- Campaign evidence: earlier work (027-041, 056, 059) optimised only the Co ~45-50% B2 region, where 028 (B2
  Fe0.50Co0.45Al0.05) reached N(E_F) 5.0 states/Ry/atom; V (041) and Ni (059) raised N(E_F). The Fe-rich A2 region of
  the experimental damping minimum (Co ~25%) was never computed with low sp content; the Fe0.63Co0.27X0.10 high-Bs series
  (011-019) has N(E_F) 9.2-11.3 states/Ry/atom, but with 10% additive.
- Unresolved gap: does KKR-CPA (SRA, no SOC) reproduce a low N(E_F) at the experimental Co25 + 2% Al composition, and
  how does it compare with the B2 Co45 optimum? Without that calibration, the campaign's N(E_F) ranking of damping
  candidates is not anchored to experiment.
- Implication: a bounded benchmark on (Fe0.75Co0.25)98Al2 A2 (experimental alpha 0.002, Ms 1800 emu/cc) with a clear
  stopping rule; exploitation (third-element tuning around Co25) only if the benchmark shows an N(E_F) at or below the
  028 value. AkaiKKR cannot compute alpha itself (no SOC torque correlation), so N(E_F) remains a proxy.
