# trend_review_050 - ten-material refresh 149-155 (block 146-155 since trend_review_048) and T42 status; map for 156: L21 order of the Mn-based gap-tuned Heusler (2026-10-05)

Trigger (Section 6.1): this is the ten-material refresh. It covers 149-155; together with trend_review_048 (140-148) and trend_review_049 (the family change at 153) this completes coverage. It also marks the end of the B2 phase of T42, since rho in Mn-based B2 is intrinsically high (155).
Next refresh due by material 165.

## What was re-checked / unchanged
- f_rho 0.88-0.94 (141), f(C1b) 1.35, f(L21) 0.92: unchanged.
- **New:** f(B2, Mn on B) = 0.48 (153 vs S0245). It is Mn-specific (antiferromagnetic Mn-Mn pair on the B sublattice) and must not be applied to Fe-based B2 hosts.
- Transport of fully ordered compounds is diagnostic only (150). CPA-disordered sublattices give physical Kubo transport.

## Block results 149-155

| Material | Composition / order | P_sigma | rho | Tc_tc | Lesson |
| --- | --- | --- | --- | --- | --- |
| 149 | Co2FeAl B2 | 0.997 | 26.5 | 1059 | B-site localisation, clean Co sublattice; E_F at the valley centre |
| 150 | Co2FeAl L21 | transport diagnostic | | 1282 | Order mainly raises Tc |
| 151 | Co2FeAl0.5Si0.5 B2 | 0.9925 | 40.3 | 1113 | B2 > L21 (064: 0.957), same direction as the TMR results of S0237 |
| 152 | Co2FeAl0.25Si0.75 B2 | 0.983 | 44.9 | 1095 | P_sigma protected even at P_DOS -0.12 |
| 153 | Co2MnAl B2 (benchmark) | 0.70 | 88.5 | 323 (exp 677) | E_F below the gap defeats protection; Mn-Mn AF -8 meV |
| 154 | Co2MnAl0.625Si0.375 B2 | 0.9966 | 85.1 | 473 (about 985 cal.) | Si places E_F in the gap (P_DOS 0.905) |
| 155 | Co2(Mn0.75Fe0.25)(Al0.875Si0.125) B2 | 0.980 | 101 | 568 | Fe narrows the gap; Mn-Fe also AF; rho rises with species count |

## Mechanism synthesis

1. **B-site localisation rule (refined):** in B2 Co2Y(Z) with a clean Co sublattice, B-site disorder localises minority states at the valley edge on the conduction side. P_sigma stays at or above 0.98 when E_F lies in or above the valley (149-152, 154), but not when E_F is on the valence edge (153).
2. **Residual rho scales with B-site complexity and Y/Z contrast:**
   - Fe/Al: 26.5
   - Fe/Al/Si: 40-45
   - Mn/Al(/Si): 85-89
   - Mn/Fe/Al/Si: 101

   B2 disorder gives high asymmetry but high rho. The low-rho Heusler points come from L21 hosts with disorder confined to one sublattice: 134 (CFMS L21, Mn/Fe on Y: rho 8.9, P_sigma 0.994) and 064 (CFAS L21, Al/Si on Z: rho 10.6, P_sigma 0.957).
3. **Exchange:** in B2 with Mn on B, the short same-sublattice Mn-Mn pair is antiferromagnetic and halves the mean-field Tc. L21 order moves Mn-Mn to the longer fcc-sublattice distance (Umetsu: Tc(L21) is 50 K above Tc(B2) for Co2MnAl, S0245).

## Research problem -> evidence -> gap -> implication

**Problem.** The campaign needs both high bulk spin asymmetry and low rho, with high Tc. B2 disorder provides the first but kills the second.

**Recent evidence.**
- S0247 (Duan 2026, MetalMat perspective, abstract): effective electrode polarization in MTJs is a momentum-, orbital-, symmetry- and interface-resolved property, not a scalar bulk quantity. This is a reminder that bulk P_sigma is only a screening proxy.
- S0021 (Sakuraba 2020): in Co2MnAl1-xSix films, Si promotes L21 order, and x = 0.37 gives the largest ANE.
- S0244 (2026): B2 Co2MnAl thick films for ANE.
- S0242 (2025): Al/Si ratio controls L21/B2 in Co2FeAlxSi1-x.
- U0120 (2024 arXiv, record only): finite-temperature spin fluctuations in Co2MnZ give "effective half-metallicity". Unverified.

**Gap.** For the gap-tuned Mn composition (154), the realistic film state is partially or fully L21 (S0021). In L21 the only CPA disorder is Al/Si on the Z sublattice, which should give low rho, as in 064, while the minority gap (if E_F stays in it) keeps asymmetry. The Mn-Mn AF frustration is also absent. This L21 state has not been calculated.

**Implication for 156.** L21 Co2MnAl0.625Si0.375 (same composition as 154; new prototype) tests whether L21 order with Z-only disorder simultaneously gives:
- P_sigma >= 0.98 with E_F in the gap;
- rho of about 10;
- much higher Tc than B2.

This would be a new Pareto point if all three hold. Because Z-site Al/Si scattering is weak, transport may approach the broadening-limited regime; the review flags this as a risk and requires checking the conductivity magnitude against 064/134.

## Conflicting/negative
- S0247: bulk polarization does not predict TMR.
- S0240: Si-rich Co2FeSi is not half-metallic in PCAR.
- 155: adding species raises rho.

Sources: S0247 (2026), S0244 (2026), S0243 (2026), S0242 (2025), S0021, S0245, S0246, S0237, S0240. Coverage: 9 verified sources, 4 from 2025-2026; arXiv API returned 503 for U0120 (not verified).
