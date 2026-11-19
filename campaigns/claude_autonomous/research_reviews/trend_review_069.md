# trend_review_069: Mechanism change within B2 Fe-Co, from closed-shell dilution to a magnetic hole donor (Mn) for placing the minority dip at E_F (2026-10-06 UTC)

**Trigger (Section 6.1):** a change of physical mechanism within the B2 Fe-Co family (T55-T65 closed-shell route, now mapped). The ten-material refresh is due by 207 and is unchanged.

## 1. What was re-checked and what changed
- **Closed-shell route (mapped).**
  - Zn: P_sigma >= 0.99 from about 3.8% Zn (197: 0.9896 / 5.25 / 1795 K); 184 (Zn5) 0.9953 / 5.83 / 1770 K.
  - Cu: 180 (Cu5) 0.990 / 3.86-4.07.
  - The minority dip reaches E_F only after dilution of about 4-5% (T63).
  - The result is fragile against antisites: 184/run_005 with 20% Zn/Co swap gave 0.9832 (T65).
  - Electron-adding solutes (Zn, Cu at effective +1, T60) push E_F up the minority edge at low dose (T59). The dip arrives only through dilution.
- **Rigid-band reasoning (campaign DOS).**
  - In 195 and 197, the minority DOS minimum lies 0.01-0.02 Ry below E_F, with a minority DOS of about 10 states/Ry/cell.
  - Removing about 0.1-0.15 e/cell would move E_F into the dip without dilution. A hole donor on the Fe sublattice is the direct route.
- **Campaign evidence on hole donors.** Early-TM hole donors carry their own d resonances near E_F:
  - V antiparallel: 041 P_sigma 0.24, rho 50; 088 0.32.
  - Cr parallel (+1.7-2.0 muB) but with heavy majority scattering: 036-038 P_sigma 0.89-0.94, rho 74-83.
  - Mn (one hole relative to Fe) is the least perturbing hole donor. In an all-Co nearest-neighbour shell (B2 Fe sublattice, as in Co2MnSi: Mn-Co 15.9 meV in 196), Mn should couple ferromagnetically with about 3 muB. Its minority d states lie well above E_F (the Co2MnSi gap physics).
  - Untested in the campaign. 058 was A2 Fe10Co60Mn30 (P_sigma 0.28), a different regime.
- **Literature.**
  - S0289 (Sakurai & Chelikowsky 2019, PRM 3, 044402; OSTI abstract): Mn on FeCo cluster surfaces is ferromagnetic with a moment larger than Fe and Co, "in sharp contrast with Mn bulk and Mn-based alloys, which are either antiferromagnetic or paramagnetic". The coupling sign of bulk dilute Mn in FeCo is therefore the key risk.
  - S0290 (Safeer et al. 2020, Physica B 586, 412138; Crossref metadata): Mn-substituted (12 at.%) equiatomic FeCo nanorods have been synthesized.
  - A search summary states that low Mn content raises the saturation moment of equiatomic FeCo, while about 25% Mn or more gives an antiferromagnetic phase (U0146, unverified).
  - S0031 (Rahman 2010, abstract): 3d impurities in bcc Fe (context for Mn coupling in an Fe environment, which differs from the all-Co B2 shell).

## 2. Research problem -> evidence -> gap -> implication
- **Problem.** The best B2 Fe-Co points need about 4-5% closed-shell solute. That raises rho (Zn: 5.3-5.8) and lowers M and Tc (2.08-2.14; 1770-1795 K).
- **Evidence.** E_F lies 0.01-0.02 Ry above the minority dip (195/197 DOS). Hole donors V and Cr fail by their own resonances; Mn is untested.
- **Gap.** Can a magnetic hole donor (Mn, parallel moment, minority d above E_F) put E_F into the dip while raising M?
- **Implication.** Compute B2 Co50Fe45Mn5 (A Co / B Fe0.90Mn0.10), at the same 5% dose as 180/184 for direct comparison.

## 3. Negative or limiting evidence
- Bulk Mn alloys tend to be antiparallel or AFM (S0289, U0146).
- Mn majority d states may scatter the majority channel, as Cr does (036-038).
- Mn volatility and Mn-Co ordering are unverified.

## 4. Coverage
- **Searches:** Q629-Q631.
- **New sources:** S0289 (2019) and S0290 (2020, metadata).
- **Reused sources:** S0031, S0106 (2025), S0041 (2024), S0287 (2020), S0288 (2023).
- **Unverified:** U0146.
- **Counts:** at least 5 independent primary studies; 2 recent (device context). Recent work specifically on dilute Mn in bulk FeCo transport was not found.

## Addendum (2026-10-06 UTC, after material 198) - T66: magnetic solutes absorb holes locally
- 198 B2 Co50Fe45Mn5: cnd 60 P_sigma 0.9587, rho 6.42, Tc 1823 K, M 2.289; Mn +3.13 muB (parallel). Partially supported by the two-of-three rule (rho, M/Tc met), but the hole-donor mechanism is rejected.
- E_F does not move relative to the host minority dip (minority DOS at E_F 9.81; dip still at -0.01 to -0.02 Ry). Mn takes the missing electron from its own minority states, raising its local moment; its minority resonance tail at E_F (1.67 states/Ry/Mn) raises sigma_dn to 0.140.
- Implication: hole donors fail in B2 Fe-Co (V antiparallel, Cr majority resonance, Mn local hole). The B2 family is mapped for discovery; the next decision changes family.
