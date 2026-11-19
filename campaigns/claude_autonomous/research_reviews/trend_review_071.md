# trend_review_071: Target-application change to ultralow-damping Fe-rich Fe-Co (spin-torque oscillators, magnonics): can a soluble closed-shell solute deepen the minority valley at E_F? (2026-10-06 UTC)

**Trigger (Section 6.1):** a change of target application (high-Bs soft magnets, closed by the 200 benchmark, to ultralow-damping layers) and of the figure of merit (DOS at E_F as the damping proxy). The next ten-material refresh is due by 211.

## 1. What was re-checked and what changed
- **High-Bs thread closed (200).** Binary A2 Fe72Co28 gives M 2.367 muB/atom, Tc 1864 K, rho 5.18 and total DOS(E_F) 7.30 states/Ry/atom (majority 1.85, minority 5.45). The minority-valley minimum (4.49) lies 0.01 Ry below E_F. Mn (199) and Al (079) do not raise M.
- **Damping physics (re-checked).**
  - S0052 (Schoen 2016) and S0092 (Lee 2017, Nature Communications 8, 234): ultralow damping in Co25Fe75 films (below 1.4e-3).
  - S0293 (Weber et al. 2019, J. Phys. D 52, 325001; Crossref abstract): a damping minimum near 28% Co correlates with reduced DOS at E_F. Saturation magnetization and damping vary inversely with composition.
  - S0054 (Lu et al. 2024): local damping in Fe-Co is governed by the local DOS at E_F.
  - S0055 (Akansel et al. 2019): Re doping of FeCo raises damping. Heavy, spin-orbit-strong solutes are counterproductive. This favours light solutes; Zn is light.
- **Campaign mechanism (T56, T58, T63).**
  - In B2 Fe-Co, closed-shell Zn on the Fe sublattice brings the minority dip to E_F through dilution, with the smallest majority penalty among donors (Cu < Zn < Ga/Al).
  - In A2 Fe-rich Fe-Co, 2% Al (079) lowers the minority DOS at E_F (5.06 vs 5.45) but raises the majority DOS (2.18 vs 1.85), leaving the total unchanged (7.24 vs 7.30). An sp solute therefore does not reduce the damping proxy.
  - Zn is soluble in alpha-Fe (S0287).
  - Untested: whether Zn deepens the A2 minority valley without the Al-like majority penalty.

## 2. Research problem -> evidence -> gap -> implication
- **Problem.** Spin-torque oscillators and magnonic devices need metallic ferromagnets with the lowest damping and high Ms. Co25Fe75 is the benchmark (S0052, S0092, S0293).
- **Evidence.** Damping tracks the DOS at E_F (S0293, S0054). The binary's E_F lies 0.01 Ry above the valley minimum (200). Al moves E_F into the valley but adds majority states (079). Zn adds the smallest majority penalty (T56).
- **Gap.** No Fe-Co-Zn damping or DOS study was found (Q639). It is untested whether a soluble closed-shell solute lowers the Fe-rich Fe-Co damping proxy below the binary minimum.
- **Implication.** Compute A2 Fe0.70Co0.27Zn0.03 at the 079/200 settings and compare N(E_F), P_sigma, M and Tc with the binary (200) and with Al (079).

## 3. Negative or limiting evidence
- DOS(E_F) is only a proxy. Damping also depends on spin-orbit coupling (not included in SRA) and on extrinsic contributions.
- Dilution lowers Ms (damping-relevant through the Ms*alpha product in STOs).
- Zn volatility in films is unverified for this alloy.

## 4. Coverage
- **Searches:** Q638-Q640.
- **New source:** S0293 (2019).
- **Reused sources:** S0052 (2016), S0092 (2017), S0054 (2024), S0055 (2019), S0287 (2020), S0093.
- **Counts:** at least 6 independent primary studies; 1 recent (2024). No 2025 study on Fe-Co doping for damping was found (Q638), recorded as a coverage gap.

## Addendum (2026-10-06 UTC, after material 201) - T68: solutes do not lower DOS(E_F) in A2 Fe-rich Fe-Co
- 201 A2 Fe0.70Co0.27Zn0.03: DOS(E_F) 8.05 (majority 2.34, minority 5.71) vs binary 7.30. P_sigma 0.868 (binary 0.73), rho 5.76, M 2.278, Tc 1827 K. Not supported (H-overshoot).
- Zn in the A2 Fe-rich host does not reach the valley minimum and carries minority states at E_F (1.14/Zn). It is a minority-selective scatterer (sigma_dn 1.12 -> 0.50), which raises P_sigma but not the damping proxy.
- Al (079) and Zn (201) both fail; the binary Fe72Co28 remains the damping-proxy optimum. The Fe-Co family (spin polarization, Bs, damping) is mapped; change family next.

## Addendum (2026-10-06 UTC, after material 202) - T69: A2 ceiling for closed-shell solutes
- 202 A2 Co0.50Fe0.44Zn0.06: P_sigma 0.902, rho 7.27, Tc 1681 K, M 2.006. Not supported. sigma_up fell 9.04 -> 5.69 (majority penalty), while sigma_dn fell only 0.356 -> 0.294 vs Cu5 (183).
- A2 closed-shell points saturate near 0.90-0.92 (Cu5 0.924, Ni5 0.919, Zn6 0.902). The 0.99 level requires B2 order (T65).
- The Fe-Co family is fully mapped; the next decision changes family (new trend review).
