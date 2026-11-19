# trend_review_024 - ten-material refresh (080-089): damping closure, thermoelectric closure, electrode off-stoichiometry tests, soft-magnet frontier re-ranking (2026-10-01)

Trigger (Section 6.1): ten completed materials since trend_review_021 (080-089); event-driven reviews 022 (Fe2VAl
thermoelectrics) and 023 (T20 closure, permalloy order axis) were written inside the block. This refresh re-checks
all active trends against the block results and the sources verified in it (S0095-S0114, reused S0001/S0006/S0036).
Recent (24-month) sources: S0095 (2025 CFGG order/damping), S0099 (2025 Fe2VAl antisites), S0100 (2025 Fe2VMnAl films),
S0106 (2025 CFGG CPP-GMR), S0006 (2025 Co2MnSi composition spread).

## Block results (0 K KKR-CPA, PBE, SRA)
| id | material | outcome | key numbers |
|---|---|---|---|
| 080 | Fe0.735Co0.245Al0.02 B2 | not supported | N(E_F) 7.33 (A2 079: 7.24); order ineffective at Co25 |
| 081 | Fe2V(Al0.9Si0.1) L21 (benchmark) | partial | nonmagnetic pseudogap, E_F on conduction edge, rho 165 |
| 082 | Fe2(V0.9Ti0.1)(Al0.8Si0.2) L21 | not supported | no resolved pseudogap opening, rho 247 |
| 083 | Fe2(V0.8Fe0.2)Al L21 | partial | Fe(V) 2.68 muB, Tc 188 K, P_sigma -0.44 |
| 084 | Ni0.76Fe0.20Mo0.04 L12 | partial | rho 35.8 (A1 34.3), M +7.5%, Tc -82 K |
| 085 | Co44.3Fe30.7Ga13.9Ge11.1 L21 | not supported | Fe(X) fills gap: dn 11.1, P_sigma 0.932 (042: 0.968) |
| 086 | Co48Mn27Si25 L21 | partial | dn 1.00, P_sigma 0.9996 (as S0006), rho 39.8, Tc 871 K |
| 087 | (Fe0.75Co0.25)3(Al0.5Si0.5) D03 | not supported | M 1.315, N(E_F) 11.2, rho 20.2 |
| 088 | Fe0.49Co0.49V0.02 B2 (benchmark) | supported | M 2.213, rho 27.3, N(E_F) 9.1 (commercial class on frontier) |
| 089 | Fe0.49Co0.49Mo0.02 B2 | supported | M 2.242, rho 34.3, N(E_F) 8.7; Mo(Co-site) +24 meV/atom (robust) |

## Trend status after re-check
- T19 low-damping Fe-Co (review 021): CLOSED - 079 (A2 Co25) reproduces the experimental composition trend, B2 order
  does not help at Co25 (080), 028 remains the lowest-N(E_F) point.
- T20 Fe2VAl thermoelectrics (review 022/023): CLOSED - method captures pseudogap and antisite moments but cannot rank
  thermoelectric performance; no pseudogap-opening lever in CPA.
- T21 permalloy order axis (review 023): ANSWERED - L12 order keeps Mo-permalloy resistivity; family closed.
- Electrode off-stoichiometry (T1-T5, re-checked): the method now reproduces one 2025 experimental optimum (S0006,
  Mn-rich Co2MnSi: deeper gap at E_F) but not another (S0095, Fe-rich CFGG), confirming the PBE bias for Co2Fe-type
  hosts; all Mn-excess routes raise rho (074, 086). Electrode Pareto set (010, 075, 061/062) unchanged.
- Soft magnets (T18 + new T22): the commercial Fe-49Co-2V class (088) is itself a Pareto point in this method, which
  calibrates the ranking; Mo at 2% improves it on rho, M and N(E_F) (089). Updated M-rho frontier:
  079 (2.31, 7.2) - 089 (2.24, 34.3) - 077 (1.90, 40.6) - 072 (1.64, 55.7); 088 (2.21, 27.3) is now dominated by 089.
  Research problem: higher intrinsic resistivity at high Bs for low-loss high-power-density cores; recent evidence:
  multicomponent Fe-Co-based soft magnets (S0036, 2022) and AM of Fe-Co-V (S0111); gap: minor 4d/5d additives in
  B2 FeCo are not quantified for rho vs M; implication: bounded exploitation of the 4d/5d minor-additive lever (Nb, W,
  higher Mo) with the V/Mo pair as calibration, then return to exploration.
- Method map (unchanged): reliable for ferromagnetic Fe/Co alloys (confirmed again by 088/089 and 079); PBE gap
  placement limits Co2Fe-type electrodes (076, 085); Mn frustration limits D022/D03 Mn3Z; thermoelectric performance
  outside the method.
