# trend_review_020 - ten-material refresh (060-069): C1b design map, benchmarks, method limits, soft-magnet start (2026-09-30)

Trigger (Section 6.1): ten completed materials since trend_review_017 (060-069). Event-driven reviews 018 (D022, pMTJ)
and 019 (MHz soft magnets) were written inside the block; this refresh re-checks both and the cubic Pareto set.
Sources re-checked (all previously verified, no new searches in this refresh): S0073 (2005 Slater-Pauling review),
S0074 (2009 CFAS half-metallicity), S0075/S0080 (Mn3Ga), S0078 (2025 Cr-Mn3Ga), S0081 (2024 Mn3Ge D019), S0082 (2024
Sendust first principles), S0083 (2025 FeSiAl:Sn). Recent (24-month) sources: S0078, S0081, S0082, S0083.

## Results of the block (0 K KKR-CPA, PBE, SRA)
| id | material | outcome | key numbers |
|---|---|---|---|
| 060 | Ni0.9Fe0.1MnSb C1b | partial | Tc 982 K, P 0.99974, rho 62 (antiparallel Fe scatters) |
| 061 | NiMnSb0.9Sn0.1 C1b | supported (thin margin) | Tc 1035 K, P 0.99993, rho 10.7; +1% a -> P 0.989 |
| 062 | Ni0.9Cu0.1MnSb0.9Sn0.1 C1b | supported | Tc 960 K, P 0.99994, rho 13.2 |
| 063 | Ni0.75Co0.25MnSb C1b | partial | gap 0.028 Ry but E_F below it; P 0.9971, rho 19.0 |
| 064 | Co2FeAl0.5Si0.5 L21 (benchmark) | partial (GGA picture) | P 0.957, rho 10.6, Tc 1274 K |
| 065 | Co2(Mn0.9Fe0.1)(Si0.9Fe0.1) L21 | not supported | Tc +14 K only; rho x2 |
| 066 | Mn3Ga0.5Ge0.5 D022 | not supported | P 0.19, Tc 384 K (frustrated 4d-4d exchange) |
| 067 | Mn3Ga D022 (benchmark) | H_method supported | Tc 365 K vs > 730 K measured |
| 068 | Fe3(Si0.62Al0.38) D03 (benchmark) | supported | M 1.418 muB/atom (~Sendust), rho 11.8, Tc 1110 K (~+50%) |
| 069 | Fe3(Si0.62Al0.28Sn0.10) D03 | not supported | rho +4% only, M -1.3% |

## Trend status after re-check
- T13 (C1b NiMnSb): design map is complete - Tc ~ -78 K per +0.1 e; Sn on Sb gives Tc at low rho; Cu restores the gap
  margin; Co widens the gap but must be hole-matched; moment-bearing 4c dopants raise rho. Lattice-conditional because the
  open C1b cell biases the KKR E(a) minimum by ~+3%. Status: CLOSED for further exploitation; 061/062/045 enter the ranking
  with the lattice caveat.
- Cubic Co2(Mn,Fe)(Si,Al) (T1-T5): 010 is locally optimal (065); CFAS benchmark places the method scale (P 0.957 for a
  device-proven electrode; Co2Fe-type is GGA-biased low). Status: validated Pareto points 010/009/028/032 unchanged.
- T17 (D022 Mn3Z, 018): CLOSED as method-limited (067). Also flags D03 Mn3Z Tc (052/053) as method-limited.
- T18 (MHz Sendust, 019): method calibrated for Ms (068). New mechanism result (069): Z-site sp chemistry is a weak
  intrinsic-rho lever; Fe-sublattice disorder must control rho. S0083's composite resistivity rise is likely extrinsic.
  Status: OPEN, with the next informative tests being Fe-sublattice disorder (B2-type order) or a d-element on Fe sites.

## Method-reliability map (new, derived from 064/067/068 benchmarks)
- Reliable: magnetization and Slater-Pauling behaviour of ferromagnetic Fe/Co alloys (064, 068); trends in residual rho
  within one family at fixed order (068/069).
- Biased: minority-gap position for Co2Fe-type Heuslers (064, P low); C1b lattice (+3%); Tc of itinerant Fe alloys
  over-estimated (~+50%, 068).
- Unreliable: Tc of frustrated Mn ferrimagnets (067: -50% or worse); D022 polarization.

## Conflicting/negative findings in this block
- 069 contradicts the naive reading of S0083 (intrinsic Sn scattering) - recorded as a model-level conclusion with the
  caveat that antisites/distortion were not modelled.
- 067 contradicts the use of this method for Mn-ferrimagnet Tc screening.

## Implications for the next decisions
1. Stay in ferromagnetic Fe/Co systems for ranking-relevant screening.
2. Soft magnets: the next test should put disorder on the Fe sublattice (B2 Fe(Si,Al) order, or Cr/Mn/V on Fe sites) and
   quantify rho gain per Ms loss relative to 068.
3. Spin electrodes: the Pareto set is mature; remaining work there is robustness (antisite internal runs) for the final ranking.
