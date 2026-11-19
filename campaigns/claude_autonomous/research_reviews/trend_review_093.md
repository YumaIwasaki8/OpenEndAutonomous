# trend_review_093 - Back to the B2 Co-Fe closed-shell-solute front: total-solute dose beyond 5% (2026-10-08 UTC)

Trigger (Section 6.1): change of alloy/structural family (L21 Co-Mn-Si closed by T108 at 241 -> B2 Co-Fe-Cu-Zn), after trend_review_092 recommended returning to a family where 0 K transport is predictive and multi-component CPA disorder is the design variable.

## 1. Re-checked campaign evidence (unchanged since the B2 block 180-203, now re-read)
- All B2 Cu/Zn points were held at <= 5% total solute: 180 Cu5 (P_sigma 0.9905, rho 3.86, sigma_dn 0.0535), 184 Zn5 (0.9953, 5.81, 0.0176), 185 Cu2.5Zn2.5 (0.9964, 4.83 [cnd 60: 0.9962/5.13], 0.0160), 186 Cu3.75Zn1.25 (0.9931, 4.71), 188 Cu1.25Zn1.25 (0.9835, 4.13), 195 Zn2.5 (0.9763, 4.73), 197 Zn3.75 (0.9897, 5.24); Tc_tc 1750-1815 K throughout (Co-Fe 26.8-27.6 meV).
- Mechanism record: Cu on the Fe sublattice is majority-transparent but a strong minority scatterer (T55); Zn shifts E_F above a Cu minority resonance and suppresses sigma_dn super-additively (T57); at low Cu content a donor overshoots E_F up the Fe minority edge (188, 195).
- The total-solute axis above 5% is unmapped: whether sigma_dn keeps falling (P_sigma toward 0.999) faster than sigma_up (rho), or the donor overshoot reappears, is unknown. A B2 point with P_sigma about 0.998, rho < 7 and Tc about 1700 K would be a new Pareto point (no L21/C1b half-metal combines P >= 0.998 with Tc > 1100 K in this campaign).

## 2. External evidence (re-checked)
- S0274 Isogami 2007 (pssa 204, 4033): Cu dissolved in sputtered bcc Fe-Co layers enhances spin-dependent scattering in CPP-GMR (experimental support for the Cu mechanism).
- S0331 Ahn 2010 (JAP 108, 023908): bulk scattering asymmetry about 0.88 for CoFe alloys - the device-relevant figure the Kubo P_sigma maps onto (qualitatively).
- S0288 Barwal 2023 (STAM Methods): composition-gradient MR/STT measurement of CoxFe1-x - the recent device-measurement route for Co-Fe-based CPP-GMR layers.
- S0276 Furubayashi 2015 (JAP 118): bcc CuZn spacers raise CPP-GMR with Heusler electrodes - Cu/Zn are process-compatible in CPP-GMR stacks.
- S0269 Simalaotao 2026 (JAP 139, 173902): first-principles Cu-Zn spacer alloys for spin-dependent transport in CFGG junctions - recent interest in Cu-Zn chemistry in these stacks.
- S0287 Zhu 2020 (Mater. Des.): Zn is soluble in alpha-Fe (maximum value not read; U0144).
Primary papers: S0274, S0331, S0288, S0276, S0269 (independent groups); recent (<= 24 months): S0269 (2026). Coverage gap: no report of Zn or Cu+Zn dissolved in bcc Fe-Co was found (Q802), so the ternary/quaternary solubility remains unverified.

## 3. Problem -> evidence -> gap -> implication
Problem: CPP-GMR needs ferromagnetic layers with large bulk spin asymmetry at low rho (S0331, S0288). Evidence: campaign B2 Cu/Zn front reaches P_sigma 0.996 at rho 4.8-5.1 with Tc about 1750 K; Cu in Fe-Co raises spin-dependent scattering experimentally (S0274). Gap: dose dependence above 5% total solute. Implication: compute B2 Co50Fe42.5Cu2.5Zn5 (Cu kept at the 185 level, where solubility is least problematic; Zn increased) to test saturation vs overshoot.

## 4. Conflicting / negative evidence
- 195/188: donor overshoot at low Cu content lowers P_sigma (0.976/0.984); more Zn could reintroduce it.
- Cu solubility in bcc Fe-Co is limited (inference; no value verified) - Cu is therefore held at 2.5%.

## 5. Coverage
Searches Q802-Q804. No new source. Re-used S0274, S0331, S0288, S0276, S0269, S0287.

## Addendum (2026-10-08T10:29:02 UTC, after material 242) - T109: the Cu/Zn synergy is a narrow optimum
- 242 B2 Co50Fe42.5Cu2.5Zn5 at 5.395 (vertex 5.389): cnd 60 P_sigma 0.9884, rho 6.08; sigma_dn 0.0416 (185: 0.0160); minority DOS at E_F 10.1 (185: 6.5; the dip moved to about +0.01 Ry); Tc_tc 1686 K. Partially supported by count (2/3) but the decisive P criterion failed (H-overshoot). The B2 closed-shell-solute front is closed at 5% total solute with 185 (Zn/Cu = 1) as its optimum.

