# trend_review_012: structural-family change to C1b half-Heuslers for low-damping and high-asymmetry layers (2026-09-29)

**Trigger (Section 6.1).** The search changed structural family (first C1b material, 045), and 045 produced a result that challenges the earlier view that L21 Co2Mn-based hosts are the best minority-gap hosts in this method.

## Re-checked and unchanged

- **T12 (trend_review_011):** damping tracks N(E_F); in half-metals, a minority gap removes spin-flip channels.
  - Still supported by S0052 and S0053, with S0055 adding the Fe-Co host.
  - S0020 covers the Co2MnZ ultralow-damping films.
- **Negative results kept:**
  - bcc FeCo additives all raise N(E_F): 040 (Fe antisites), 041 (V).
  - The Co2Fe(Ga,Ge) host has no GGA gap at E_F (042, 043).

## Changed: an L21 trade-off law and a better C1b host

**L21 trade-off law (new, campaign evidence).** Iso-electronic Fe(Y) + Al(Z) compensation in Co2Mn(Si) gives an approximately linear trade-off between minority N(E_F) and mean-field Tc:

| Material | Fe = Al | dn (states/Ry/cell) | Tc (K) |
|---|---|---|---|
| 009 | 0.1 | 1.17 | 930 |
| 044 | 0.3 | 3.18 | 1005 |
| 002 | 0.5 | 4.01 | 1070 |

The Slater-Pauling moment stays at 5.0 µB/f.u. throughout, so the loss comes from disorder broadening of the gap edges, not from an E_F shift.

**C1b host (new).** Ni0.9Cu0.1MnSb (045):

| Property | 045 | Comparison |
|---|---|---|
| dn (states/Ry/cell) | 0.56 | half of 009 |
| P_sigma | 0.99997 | — |
| rho (µΩ·cm) | 8.0–8.4 | campaign minimum |
| M (µB/f.u., Slater-Pauling 4.1) | 4.09 | — |
| Tc_tc (K) | 880 | — |

Only one sublattice is disordered, at 10%, and the empty 4d site sharpens the gap.

**Literature.**
- S0059 (Durrenfeld 2015, PRB): NiMnSb films have damping in the low 1e-3 range, minimal at stoichiometry.
- S0060 (Galanakis 2008, PRB): Cu doping keeps ferromagnetism at low x, and the magnetism depends on the position of E_F in the gap.
- S0061 (Zhang 2014, ACS AMI): experimental Tc of NiMnSb is 730 K; half-metallicity is lost at Ni-terminated MgO interfaces (MnSb termination keeps ~60%).

**Gap.**
- Tc is the weakness: 880 K mean-field, 730 K measured for NiMnSb.
- Real NiMnSb contains Mn/Ni antisites and interstitials. The robustness of the gap to these defects is untested in this campaign.
- Temperature-induced loss of half-metallicity cannot be assessed with 0 K CPA.

**Conflicting/limiting.**
- The interface sensitivity reported in S0061 means bulk P_sigma overstates device polarization.
- Mean-field Tc overestimates by ~150 K.

## Implication for the next calculations

1. C1b neighbours that raise Tc and moment while keeping the gap. Candidates: Co partially on the Ni site (CoMnSb-like), and Fe on Mn.
2. Dopant-level variation to locate E_F within the gap.
3. A defect (antisite / 4d-filling) internal run on 045 once a Tc-raising neighbour is identified.
4. Keep the L21 trade-off law as a design constraint.

## Sources
S0059, S0060, S0061 (new in this refresh); S0020, S0052, S0053 (re-checked); campaign materials 002, 009, 040-045.
