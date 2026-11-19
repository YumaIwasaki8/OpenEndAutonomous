# trend_review_087 - Family change: C1b NiMnSb (saturated, T101 corrected) -> B2 Co-Fe(Cu) front on its unexplored Co-rich side (2026-10-08 UTC)

Trigger (Section 6.1): family change after T101 (corrected) saturated the C1b front; the campaign's best overall low-rho, high-Tc, high-P point (B2 180 Co50Fe45Cu5) has never been explored on the Co-rich side of the Co/Fe ratio.

## 1. Re-check of the B2 Co-Fe front (campaign data)
| id | composition | sublattices | P_sigma | rho | Tc | M |
|---|---|---|---|---|---|---|
| 146 | Co35Fe60Ni5 | A Co0.7Fe0.3 / B Fe0.9Ni0.1 | 0.917 | 4.68 | 1794 | 2.24 |
| 159 | Co45Fe50Ni5 | A Co0.9Fe0.1 / B Fe0.9Ni0.1 | 0.964 | 4.52 | 1781 | 2.17 |
| 182 | Co45Fe50Cu5 | A Co0.9Fe0.1 / B Fe0.9Cu0.1 | 0.973 | 4.01 | 1768 | 2.11 |
| 145 | Co50Fe45Ni5 | A Co / B Fe0.9Ni0.1 | 0.974 | 4.01 | 1763 | 2.13 |
| 181 | Co50Fe47.5Cu2.5 | A Co / B Fe0.95Cu0.05 | 0.987 | 4.26 | 1812 | 2.18 |
| 180 | Co50Fe45Cu5 | A Co / B Fe0.9Cu0.1 | 0.9905 | 3.86 | 1760 | 2.08 |
| 185 | Co50Fe45Cu2.5Zn2.5 | A Co / B Fe0.9Cu0.05Zn0.05 | 0.9964 | 4.83 | 1754 | 2.07 |
Re-checked observation: P_sigma rises monotonically as Fe antisites leave the Co (A) sublattice (146 -> 159/182 -> 145/180). All points have Co <= 50%. Unknown: whether Co antisites on the Fe (B) sublattice (Co > 50%) continue the rise (cleaner minority channel) or reverse it (new B-site d disorder).

## 2. External evidence
- S0331 Ahn et al. 2010 (JAP 108, 023908; Crossref abstract; compositions per summary): bulk scattering asymmetry about 0.88 for both Co50Fe50 and Co70Fe30 - high spin asymmetry persists on the Co-rich bcc side.
- S0233 Shiokawa 2015 (registry): beta of Co1-xFex peaks near x = 0.5 (nano-contact MR analysis) - suggests a possible maximum near equiatomic.
- S0247 Duan et al. 2026 (arXiv 2609.29857, MetalMat perspective; abstract): CoFe(B) remain the dominant conventional MTJ electrodes; effective electrode polarization is momentum-, orbital-, symmetry- and interface-resolved, not a scalar bulk quantity (limits the meaning of bulk P_sigma for TMR).
- U0188 (summary): in Fe1-xCox/MgO/Fe1-xCox MTJs TMR drops for Co > 25% because of an interface minority Delta1 state - an interface (not bulk) mechanism, conflicting direction for TMR devices but not for bulk CPP spin asymmetry.
- Recent coverage: S0247 (2026) is a perspective, not primary data; no primary Co-rich B2 CoFe-Cu study found.

## 3. Problem -> evidence -> gap -> implication
Problem: raise bulk P_sigma of the B2 Co-Fe-Cu electrode above 0.99 at rho < 5 and M about 2. Evidence: monotonic rise with clean Co sublattice; beta stays 0.88 at Co70Fe30 (S0331). Gap: Co > 50% with Co on the B sublattice never computed. Implication: compute B2 Co55Fe40Cu5 (A Co; B Fe0.8Co0.1Cu0.1); P_sigma >= 0.993 extends the front; P_sigma <= 0.985 shows a peak at Co50 (S0233 direction).

## 4. Coverage
Searches Q773-Q775 (WebSearch, arXiv abstract; HAL record failed: certificate not yet valid). No new source (S0247 already registered; reused). Unverified U0188. Re-used S0331, S0233.

## Addendum (2026-10-08T04:43:05 UTC, after material 235) - T102: B2 Co-Fe(Cu) transport polarization peaks at equiatomic Co/Fe
- 235 B2 Co55Fe40Cu5 (A Co; B Fe0.8Co0.1Cu0.1) at 5.38: M 2.03, P_sigma 0.983 (sigma_dn 0.086 vs about 0.05 in 180), rho 4.27, Tc 1726 K. H-peak supported: Co45 0.973 < Co50 0.9905 > Co55 0.983, consistent with S0233. B2 front saturated; 180/185 remain optimal.
