# trend_review_082: Family change to the C1b NiMnSb front: mapping the Sb-Si composition axis for the rho-Tc trade-off (2026-10-07 UTC)

**Trigger (Section 6.1):** a family change from L21 Co2FeZ to C1b, after T94 closed the Z-expansion line in L21 (227). T93 closed the low-Ms route (226), and the L21 points 133/196/170/171 remain best. The C1b NiMnSb front has not been revisited since 061-063/131-135.

## 1. Re-check of the C1b front (campaign data, unchanged)
| Material | Composition | P_sigma | Tc | rho (uOhm cm) | a (bohr) |
|---|---|---|---|---|---|
| 132 | NiMnSb | 0.99998 | 983 K | 6.06 | 11.155 |
| 061 | NiMnSb0.9Sn0.1 | 0.99993 | 1035 K | 10.7 | not given |
| 046 | NiMnSb0.75Si0.25 | 0.99992 | 1127 K | 13.9 | 10.96 |
| 047 | NiMnSb0.5Si0.5 | 0.99995 | 1249 K | 14.0 | 10.68 |

- 132's rho of 6.06 is the ordered-compound broadening floor.
- The rho excess over the floor is 7.9 at x = 0.25 and 8.0 at x = 0.5. This saturation is not Nordheim-like (x(1-x) would predict a 33% rise from 0.25 to 0.5).
- The rho-Tc trade-off along Sb1-xSix is therefore unresolved at small x. This is the region where films would most plausibly stay single-phase.

## 2. Evidence (re-checked)
- **S0062 (Dinh 2008).** Predicts high-Tc half-Heusler NiMnZ (Z = Si, P, Ge, As).
- **S0059 (Durrenfeld 2015).** NiMnSb films with tunable damping, saturation magnetization and exchange stiffness.
- **S0325 (Ciccarelli 2016, Nat. Phys. 12, 855; Crossref metadata).** Room-temperature spin-orbit torque in NiMnSb. A search summary (U0180) says the torque is strain-dependent (Dresselhaus symmetry) and the damping is about 1e-3.
- **Recent work (24 months).** Only summaries of PtMnSb SOT studies were found. Recent primary NiMnSb alloy work was not verified, and this coverage gap is stated.

## 3. Problem -> evidence -> gap -> implication
- **Problem.** NiMnSb electrodes and SOT layers combine half-metallicity, low damping and SOT. A higher Tc than 983 K (calculated) at low rho is desirable.
- **Gap.** Small-x Si substitution has not been computed. Whether rho rises gradually (Nordheim, about +4 at x = 0.1) or abruptly (onset already at small x) decides whether a dilute Si window exists.
- **Implication.** Compute C1b NiMnSb0.9Si0.1 with the 047 model and meshes.

## 4. Coverage
- **Searches:** Q735-Q736.
- **New source:** S0325.
- **Unverified:** U0180.
- **Reused:** S0059, S0062, S0061, S0064.

## CORRECTION (2026-10-07T13:25:05 UTC, during material 228)
- Section 1 omitted the campaign record (log 2026-09-29, trend_review_020/027) that C1b KKR E(a) minima overshoot by about +3% (empty-sphere ASA bias) and that 047's Pareto value is lattice-conditional: at its PBE E(a) minimum (10.98 bohr) 047 gives Tc 905 K and P_sigma 0.946. The 046/047 values quoted above are at Vegard-anchored (compressed) lattices. The C1b rule is experimental anchoring. For 228 the E(a) scan (11.00-11.24) decreases monotonically, consistent with the bias, so properties are taken at the anchored Vegard lattice 11.08 bohr (run_001) for comparability with 046/047. The values remain lattice-conditional.

## Addendum (2026-10-07T13:45:49 UTC, after material 228) - T95: dilute tetravalent Z substitution in NiMnSb
- 228 C1b NiMnSb0.9Si0.1 (anchored 11.08; E(a) monotonic): P_sigma 0.99996, Tc_tc 1053 K, rho 10.64 (excess 4.6, near-Nordheim), gap 0.35 eV with E_F inside. Equivalent to Sn0.1 (061). Partially supported. C1b Sb1-xZx axis mapped; leave C1b.
