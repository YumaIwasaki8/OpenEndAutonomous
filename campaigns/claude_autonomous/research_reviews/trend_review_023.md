# trend_review_023 - family change: closing Fe2VAl thermoelectrics (T20); order axis of Mo-permalloy sensor layers (T21) (2026-09-30)

Trigger (Section 6.1): change of family/application from Fe2VAl thermoelectrics back to magnetic sensor layers, and
first use of the L12 prototype. Re-checked: trend_review_022 (T20), reviews 006/007/009 (permalloy T7), local 022-025.
Searches Q229-Q230 (WebSearch, Crossref abstracts).

## T20 closure (081-083)
| id | material | outcome | key numbers |
|---|---|---|---|
| 081 | Fe2V(Al0.9Si0.1) L21 (benchmark) | partial | nonmagnetic pseudogap, min 5.7 states/Ry/cell 0.01 Ry below E_F, rho 165 |
| 082 | Fe2(V0.9Ti0.1)(Al0.8Si0.2) L21 | not supported | min 5.42 (no resolved opening), rho 247 |
| 083 | Fe2(V0.8Fe0.2)Al L21 | partial | FM M 0.150, Fe(V) 2.68 muB, P_DOS 0.60, P_sigma -0.44, Tc 188 K |
Conclusion: PBE-CPA reproduces the pseudogap, the electron-doping shift and antisite local moments, but cannot rank
thermoelectric performance (no Seebeck/kappa) and finds no pseudogap-opening lever; Fe(V) magnetism is dilute (Tc < RT).
Status: CLOSED (hypothesis_only for 081).

## T21: atomic order in Mo-permalloy (re-check of T7)
- Research problem: permalloy sense layers (AMR/GMR sensors, Ni~80Fe~20, S0103 context) need controlled anisotropy and
  resistivity; Ni-rich Fe-Ni orders to L12 Ni3Fe roughly 100 K below its Curie temperature (Ekholm 2010, PRL, record;
  search summary), and deposition/annealing conditions change the degree of L12 order in films (Kateb 2019, AIP Adv,
  abstract read: dcMS films are more L12-ordered than HiPIMS films; order changes the anisotropy from uniaxial to
  magnetocrystalline biaxial). Additions such as Mo are used in commercial Mo-permalloy; Si/Al change L12 stability
  (Himuro 2004, record).
- Campaign evidence (T7, closed as mechanistically mapped in the A1 state): Mo is the best rho/M additive (023:
  Ni0.76Fe0.20Mo0.04, rho 34.3, M 0.925, Tc 575 K); Cr best for Tc (022); Si a control (025: rho 13.1). All in full A1
  disorder.
- Unresolved gap: how much intrinsic rho and M/Tc change when Mo-permalloy orders toward L12 (the ordering that
  annealing or dcMS deposition can produce), i.e. whether the Mo-induced resistivity survives ordering as the Fe-rich
  Fe-Si-Al resistivity did (078).
- Method capability: CPA can compare L12 vs A1 at fixed composition (M, Tc, rho, DOS); it cannot give K1/lambda_s or AMR
  ratio, so the anisotropy consequences of ordering remain literature-only.
- Implication: one bounded order-axis calculation (Ni0.76Fe0.20Mo0.04 in L12, Fe/Mo on the cube-corner site) against
  023; the family stays closed unless the ordered state changes rho by more than a factor of two or Tc by > 100 K.
