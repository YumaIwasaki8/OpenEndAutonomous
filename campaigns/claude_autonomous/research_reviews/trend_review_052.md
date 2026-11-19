# trend_review_052 - T43 (dilute B2 FeCo-X, 158-162) closed with a design rule; T44 opened: transfer of the "trivalent sp on the minority-carrying sublattice" rule to fcc L12 Ni3Fe (2026-10-05)

Trigger (Section 6.1): family/structure change after T43 closure. This review also serves as the ten-material refresh for 153-162 (due by 165). The next refresh is due by 172.

Re-checked / unchanged:
- f_rho 0.88-0.94 (141);
- Tc factors f(C1b) 1.35, f(L21) 0.92, f(Mn-B2) 0.48;
- ordered-compound transport is diagnostic only;
- the cnd 60 check is registered whenever a rho criterion falls within 10% of its threshold. The B2 mesh effect is 1-3% (158-162).

## T43 results (dilute B2 FeCo, A = Fe-rich sublattice, B = Co-rich sublattice)

| Material | Composition (per atom) / sites | P_sigma | rho (cnd 60) | M | Tc_tc (K) | Note |
| --- | --- | --- | --- | --- | --- | --- |
| 145 | Co50Fe45Ni5; A Co, B Fe0.9Ni0.1 | 0.974 | 3.9 | 2.13 | 1763 | majority short circuit |
| 158 | + Al on B (Co-pure A) | 0.964 | 6.7 | 2.04 | 1684 | Al not additive with Ni |
| 159 | Co45Fe50Ni5; A Co0.9Fe0.1, B Fe0.9Ni0.1 | 0.964 | 4.6 | 2.17 | 1781 | composition alone not enough |
| 160 | Co45Fe52.5Al2.5; A Fe0.95Al0.05, B Co0.9Fe0.1 | 0.982 | 7.2 | 2.20 | 1810 | sub-linear dose; Al-on-A preferred by 3.3 mRy/cell |
| 161 | Co45Fe51.25Al3.75 | 0.991 | 8.7 | 2.15 | 1780 | dominates 028 |
| 162 | Co45Fe51.25Ga3.75 | 0.991 | 9.4 | 2.16 | 1781 | Ga = Al (valence-driven) |
| 028 (ref) | Co45Fe50Al5 | 0.991 | 9.8-10.1 | 2.10 | 1748 | - |

**Design rule (T43):** in B2 FeCo with about 10% Fe antisites on the Co sublattice, 3.75-5 at.% of a trivalent sp element (Al, Ga) on the Fe-rich sublattice does two things:
- places E_F at a minority DOS minimum (P_DOS from -0.6 to -0.15);
- localises the remaining minority states, giving sigma_dn of about 0.02 a.u. and P_sigma of about 0.99.

The cost is a majority-channel rho that rises roughly linearly with sp content. Si (4 e) is worse (029). The effect needs the Fe-rich A / Co0.9Fe0.1 arrangement; it is absent on a Co-pure host (056, 158).

## Research problem -> evidence -> gap -> implication

**Problem.** Does the rule generalise beyond bcc B2? The general statement is that sp disorder on the sublattice that carries the minority states at E_F suppresses minority conduction. A natural test is fcc Ni-rich L12 Ni3Fe.
- In 147 (L12 Ni0.75Fe0.20Co0.05) order made the minority Ni-d network dispersive: P_sigma 0.81 vs A1 0.88 (148).
- Ni3Fe-Ni3Al forms a continuous L12 pseudobinary, an established intermetallic system (U0121 / Himuro 2004, record only; abstract not retrieved).
- Fe raises the Tc of Ni3Al strongly; Al dilutes the Ni3Fe moment (U0122, search summaries).

**Gap.** No calculation of spin-dependent transport in L12 Ni3(Fe,Al) was found. In L12 Ni3Fe the minority states at E_F sit mostly on the Ni face-centre sublattice, while Al would sit on the Fe corner sublattice. The rule then predicts little minority localisation, or even a negative effect. This makes it a falsification test of the rule's sublattice specificity.

**Implication for 163.** L12 Ni0.75Fe0.20Al0.05 (corner Fe0.8Al0.2, faces Ni), compared with 147 (corner Fe0.8Co0.2).
- Prediction under sublattice specificity: P_sigma does not exceed 147's 0.81 by much.
- If P_sigma rises strongly instead, the rule is broader (sp acting via E_F shift rather than local scattering).

Device context: permalloy-type sensors (AMR/GMR free layers) where Ni-Fe-based L12/A1 alloys are used. Low anisotropy and magnetostriction are not computed.

## Coverage
- OpenAlex rate-limited (429) during this review.
- Crossref returned Himuro 2004 (Intermetallics 12) without an abstract.
- WebSearch summaries (Ni3Al-Fe magnetism) are unverified.
- Re-used: S0249, S0044, S0251, S0252, S0250, S0233, S0225.
- Recent: S0247 (2026); S0244 (2026). No 2024-2026 Ni3(Fe,Al) spin-transport work was verified.
