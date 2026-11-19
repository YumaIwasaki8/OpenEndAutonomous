# trend_review_063 - Ten-material refresh (174-183): mechanism map T49-T55 and the d10 minority-selective impurity front (2026-10-06)

Trigger (Section 6.1): ten-material refresh covering 174-183, which was due by 184. The next refresh is due by 194.

## Consolidated results (P_sigma / rho uOhm cm / Tc_tc K / M muB per atom)

| ID | Material / state | Result | Conclusion |
| --- | --- | --- | --- |
| 174 | Ti2MnAl XA, compensated near-half-metal | ordered: M 0.007, P_DOS -0.88; with 25% Ti/Mn exchange: gap filled, decompensated (0.072), moments kept | T49: antisites fill gaps |
| 175 | CrVTiAl Y | spin-filter configuration I compensated with both channels gapped, but 23 mRy/cell above nonmagnetic configuration III; Ti/Cr mixing fills both channels while compensation survives | T50 |
| 176 | Co2Fe(Ga0.25Ge0.75), 29.75 e | swap 0.980 vs control 0.979 | T51: antisite benefit exists only at exactly 30 e |
| 177 | Co2Fe(Si0.5Ge0.5) swap | 0.993 / 6.73 / 1084 / 1.27 | T52: isovalent Z mixing is benign |
| 178 | B2 FeCo-Al with 20% Fe_Co | 0.981 / 9.24 / 1770 / 2.15 | T53: antisite optimum about 10% |
| 179 | Co1.8Fe1.25Si0.95 (Fe on Z) | 0.986 / 10.7 / 1208 / 1.37 | T54: Z-site rule (isovalent sp < heterovalent sp < d on Z) |
| 180 | B2 Co50Fe45Cu5, Cu on Fe sublattice | 0.990 (cnd 60 0.990) / 3.9-4.1 / 1760 / 2.08 | new Pareto point |
| 181 | B2 Co50Fe47.5Cu2.5 | 0.987 / 4.26 / 1812 / 2.18 | Pareto point; dose response front-loaded |
| 182 | B2 Co45Fe50Cu5 with Fe_Co | 0.973 / 4.01 | Fe next to Cu destroys selectivity |
| 183 | A2 Co50Fe45Cu5 | 0.921 / 4.8 / 1716 / 2.06 | requires B2 order (A2 Ni analogue: 0.919) |

## Mechanism map (calculated)

**Minority-selective scattering, the campaign's main high-P_sigma lever, comes in three forms:**
- **Antisite localisation of a flat minority edge** (30-e Co2FeZ; 170-173, 177): P_sigma about 0.99 at rho 5.5-6.7. This works only with E_F on the edge and isovalent Z.
- **sp impurities on the Fe sublattice of B2 Fe-Co** (Al, Ga; 161/162): P_sigma 0.991 at rho 8.7-9.5. These are also majority scatterers.
- **d10 Cu on the Fe sublattice with an all-Co first shell** (180/181): P_sigma 0.987-0.990 at rho 3.9-4.3, with Tc 1760-1812 K and M 2.08-2.18. Cu is majority-transparent and minority-selective, but only when it has no Fe neighbours (182, 183, 180 configuration I).

**Order sensitivity.** B2 is 4.0 mRy/atom below A2 for Co50Fe45Cu5, so ordering anneals are thermodynamically favoured. Experimental feasibility rests on metastable Cu solubility (S0275) and on the Cu effect seen in sputtered Fe70Co30 (S0274).

## Pareto front after 183
- 180: 0.990 / 3.9-4.1 / 1760 / 2.08
- 181: 0.987 / 4.3 / 1812 / 2.18
- 145: 0.974 / 3.9 / 1763 / 2.13. Dominated by 180 on P_sigma at equal rho, but higher M; borderline.
- 161: 0.991 / 8.7 / 1780 / 2.15
- 160: 0.9825 / 7.0 / 1810 / 2.20
- 170 / 173 / 177: 0.992-0.993 / 6.4-6.7 / 1065-1114 / 1.25-1.29
- 172: 0.990 / 5.55 / 1073 / 1.25
- 171: 0.982 / 4.8 / 1038 / 1.25

## Problem -> evidence -> gap -> implication (184-193)

**Problem.** Is the Cu effect a general d10 / closed-shell mechanism, and which factor is decisive: the deep filled d band (majority transparency) or the s-p valence?

**Evidence.**
- S0274 (Cu in bcc Fe-Co, CPP-GMR enhancement).
- S0042 (minority s-d scattering in Fe-Co).
- S0028 (impurity-specific spin-band scattering).
- S0049 (Rani 2018): Y-site Cr substitution in Co2FeSi raises P in films.
- Recent device needs:
  - S0145 (2026 review);
  - S0269 (2026 Cu-Zn spacers for CFGG);
  - S0270 (2026 Z-composition interfaces);
  - S0041 (2024 CoFe/CFGG read heads).
- No study of Cu in Co2FeSi or of Zn/Ag/Au in B2 Fe-Co was found (searches Q576-Q577).

**Gap.** Selectivity versus impurity electronic structure is untested. Zn (d10s2) has a deeper d band and one more sp electron than Cu, which separates the d-band and valence factors. Ag and Au (4d10/5d10) test size and d-band depth but have poor solubility and high cost.

**Implications.**
1. B2 Co50Fe45Zn5 with Zn on the Fe sublattice is a mechanism discriminator. Majority transparency would point to the d10 core; Al-like majority scattering would point to the sp valence.
2. Cu in the Heusler front: Cu on the Fe (Y) site of Co2FeSi changes the electron count (+3 e per Cu) and needs Z compensation. This is a lower priority.
3. Robustness checks of the final candidates (e.g. partial order between A2 and B2 for 180) as internal runs.
4. Re-broaden after the mechanism question, since 140+ of 183 materials are Co-Fe-based. Candidate classes include soft-magnetic high-rho alloys and low-moment ferrimagnets with robust gaps, guided by the T49/T50 lessons.

## Coverage
- Q576-Q577 (WebSearch: Cu in Co2FeSi; Ag/Au in FeCo): no direct prior art.
- Reused: S0274, S0275, S0042, S0028, S0049, S0145 (2026), S0269 (2026), S0270 (2026), S0041 (2024), S0264 (2025), S0222.
- Independent primary studies: at least 5. Recent: 4 (2025-2026).

## Addendum (2026-10-06, after material 184) - T56: Zn vs Cu on the Fe sublattice
- 184 B2 Co50Fe45Zn5 (A Co / B Fe0.9Zn0.1): P_sigma 0.9953 (cnd 60 0.9953), rho 5.81-5.83, Tc_tc 1770 K, M 2.084. This is the campaign-maximum P_sigma and a new Pareto point.
- Read-out against 180 (Cu): sigma_up 7.46 vs 11.22 (the extra s-p electron adds majority scattering); sigma_dn 0.0176 vs 0.0535 (the deeper d10 band removes residual minority d-resonant scattering). The majority penalty orders as Cu (1 e) < Zn (2 e) < Ga/Al (3 e; 161/162 rho 8.8-9.5).
- Open: an E_F-position contribution (+0.1 e per B site vs Cu), and Zn dose response, solubility and volatility (U0137 unverified).
- Implication for 185: exploitation interrupt. Compare a Zn dose reduction (2.5%) and Cu/Zn co-substitution on the Fe sublattice.

## Addendum (2026-10-06, after material 185) - T57: Cu/Zn co-solute synergy
- 185 B2 Co50Fe45Cu2.5Zn2.5 (A Co / B Fe0.9Cu0.05Zn0.05): P_sigma 0.9964 (cnd 60 0.9962), rho 4.83 (cnd 60 5.13), Tc_tc 1754 K, M 2.072. This is the new campaign-maximum P_sigma and dominates 184.
- sigma_up 8.99 is Matthiessen-like (between Cu 11.22 and Zn 7.46). sigma_dn 0.0160 is below both parents (Cu 0.0535, Zn 0.0176), so the minority suppression is super-additive.
- Spectral inference: the Cu component has a minority peak just below E_F, and Zn's extra valence pushes E_F above it, so the minority-channel synergy is plausibly an E_F-position effect combined with Cu majority transparency.
- Device link: CuZn spacers (S0276 2015; S0269 2026) make Cu+Zn the natural interdiffusion pair.
- Implication for 186: Cu-richer Cu/Zn ratio (lower rho) or a lower total dose.

## Addendum (2026-10-06, after material 186) - T57 refined: no low-Zn threshold
- 186 B2 Co50Fe45Cu3.75Zn1.25: cnd 60 P_sigma 0.9935, rho 4.43, Tc 1757 K, M 2.073. This sits on the linear 180-185 midpoint, so H-linear holds.
- Cu minority component DOS at E_F is 5.13 (185: 2.22). The synergy scales with the valence added by Zn, which moves E_F above the Cu minority resonance; there is no threshold.
- The Cu/Zn front at 5% solute (cnd 60) is 180 (0.990 / 4.07), 186 (0.9935 / 4.43) and 185 (0.9962 / 5.13). 184 is dominated.
- The rho mesh sensitivity changes sign across the family (about ±6%), so rho differences below 6% are not ranked.
- Next: a donor-control co-solute (Cu+Ga/Al) or re-broadening. The refresh is due by 194.

## Addendum (2026-10-06, after material 187) - T58: generic donor, sigma_dn floor
- 187 B2 Co50Fe45Cu2.5Ga2.5: cnd 60 P_sigma 0.9945, rho 7.37, Tc 1749 K, M 2.086. This is not supported as a material and is dominated by 185.
- sigma_dn 0.0161 is identical to Cu/Zn (185), and the Cu minority DOS at E_F is 1.60, so any donor clears the Cu resonance. sigma_dn then saturates at a floor of about 0.016.
- P_sigma is then capped by the donor's majority scattering: sigma_up Cu 11.2 > Zn 9.0 > Ga 5.8. Zn is the best tested co-donor.
- The closed-shell-solute mechanism is now mapped (T55-T58). The front is 180 / 186 / 185. The next refresh (due by 194) should weigh a lower-dose Cu/Zn point against re-broadening.
