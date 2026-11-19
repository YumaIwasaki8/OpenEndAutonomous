# trend_review_048 - block review 140-148; T40 (Fe-Co-Ni majority-short-circuit conductors) closed; map for 149 (B2 Co2FeAl, return to an intrinsic-B2 Heusler electrode with the T39/T40 lessons) (2026-10-04)

Trigger (Section 6.1): T40 closed after 148 (family change), and nine materials have accrued since trend_review_046.
This review counts as the ten-material refresh for 140-148; the next refresh is due by material 158.

What was re-checked:
- the front with calibrated resistivity (f_rho 0.88-0.94 from 141);
- the T39/T40 order results;
- device literature on intrinsic-B2 Heusler MTJ electrodes.

What stays unchanged: Tc factors f(C1b) 1.35 and f(L21) 0.92; the PBE E_F-placement limitation for Fe-rich Co2
hosts (S0009, 140).

## Block summary 140-148

| Family / topic | Materials | Result | Lesson |
| --- | --- | --- | --- |
| Off-stoichiometric CFGG B2 | 140 | P_sigma 0.945, rho 37.6 | E_F placement (PBE) dominates; Fe-rich tuning overshoots the valley |
| rho benchmark | 141 NiCoFe | rho 4.6 vs 4.87 measured (f_rho 0.88-0.94) | 0 K Kubo-CPA rho is quantitative for collinear 3d FM alloys |
| bcc CoNiFe | 142 | P_sigma 0.90, rho 4.2, M 1.82 | Majority short circuit in bcc |
| fcc CoNiFe | 143 | P_sigma 0.78 | fcc fraction lowers spin asymmetry |
| Disordered front | 144 Co50Fe45Ni5 A2 | M 2.10, P_sigma 0.90-0.92, rho 3.8-4.5 | Disordered front point |
| Ordered front | 145 Co50Fe45Ni5 B2 | P_sigma 0.975, rho 3.9 (mesh-stable), M 2.13, Tc 1763 K | **Campaign best rho-P_sigma-M** |
| Fe-rich B2 | 146 | P_sigma 0.917, M 2.24 | Optimum near equiatomic; no order gap |
| Co-permalloy L12 / A1 | 147 / 148 | P_sigma 0.81 / 0.88; rho 3.6 / 4.3 | Order lowers spin asymmetry in fcc Ni-rich |

Additional detail:
- 141: P_sigma 0.87 with P_DOS -0.72.
- 142: Tc 1508 K.
- 143: rho 3.8, M 1.74; fcc 21 meV/atom below bcc.
- 144: Tc 1718 K.
- 145: Ni prefers the Fe sublattice.
- 146: rho 4.7.

## Method/mechanism additions
1. Residual-rho calibration: f_rho = 0.88-0.94 (141). Majority channels in Fe/Co/Ni alloys converge slowly with the
   cnd mesh: A2 at cnd 40 -> 60 shifts rho by up to +18% (144), while B2 is mesh-stable (145: -3%). Use cnd 60 for
   rho claims in bcc solid solutions.
2. The sign of the order effect on bulk spin asymmetry depends on the lattice and on which sublattice carries the E_F
   minority states:
   - B2 CoFe: minority edge states are localised by the remaining B-site disorder, so P_sigma goes up (+0.06);
   - L12 Ni3Fe: the minority Ni-d network becomes periodic, so P_sigma goes down (-0.07).
3. B2 order energy: CoFeNi B2 is about 3.6 mRy/atom below A2; L12 Co-permalloy is about 4.4 mRy/atom below A1.
   Both are indicative only (k-meshes differ).

## Research problem -> evidence -> gap -> implication
**Problem.** The best electrode-type points now split between two classes:
- Heusler half-metals: P_sigma 0.99+, rho 6-9, moderate M;
- B2 CoFe(Ni): P_sigma 0.975, rho 3.9, M 2.13.

Co2FeAl is the device electrode that sits between them. It is a Heusler intrinsically stable in B2 (Fe/Al mixing)
and gives the largest Heusler-electrode TMR at room temperature, 330% in Co2FeAl/MgO/CoFe (S0236 2009, abstract).
Damping is low (search summaries; not verified here).

**Evidence.**
- 139: in Co2Fe(Ga,Ge), B2 Y/Z mixing raised P_sigma (0.968 -> 0.995).
- 140: E_F placement controls P_sigma for 29-29.5 e Co2Fe hosts.
- 064: CFAS L21 (29.5 e) gave P_sigma 0.957 with E_F above the minority gap.
- S0047: Co2FeAl1-xSix ab initio; electron doping stabilises the minority gap.
- S0074: half-metallicity of Fermi-level-tuned CFAS.

**Gap.** Co2FeAl (29.0 e) in its native B2 state has not been calculated in the campaign. The calibrated rho and the
two lessons predict opposite tendencies:
- the 140 rule (E_F below the minority valley at lower electron count) predicts lower P_sigma;
- the 139 rule (B2 Y/Z localisation) predicts higher P_sigma.

**Implication for 149.** B2 Co2FeAl (A = Co, B = Fe0.5Al0.5) tests which rule dominates. It is directly relevant to the
highest-TMR Heusler MTJ. Comparators: 139 (B2 CFGG 29.5 e), 140 (B2 29.22 e), 145 (B2 CoFeNi front).

Sources: S0236 (new, 2009), S0047, S0074, S0009 (2025), S0225, S0042, S0035, S0233, S0145 (2026), S0106 (2025).
Coverage: 10 verified, including 2 recent (2025-2026). No recent Co2FeAl-specific transport studies were verified in
this round.
