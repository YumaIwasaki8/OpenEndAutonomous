# trend_review_084 - Ten-material refresh (materials 221-230) and structural-family change Y-type -> L21 Co2(Cr,Fe)Al for the low-moment objective (2026-10-08 UTC)

Trigger (Section 6.1): the ten-material refresh is due (last full refresh trend_review_078 at 221), and the search changes structural family (Y-type quaternary -> L21 Co2YZ) after T97 closed the Cr-based Y-type rho line.

## 1. What was re-checked across 221-230 (campaign evidence)
| block | materials | outcome | rule |
|---|---|---|---|
| FSMA/Co-Ni-(Al,Ga) B2 | 221-222 | Co antisites carry the moment; FSMA Tc overestimated ~1.8x | T88, T89 |
| alnico alpha2 | 223-224 | magnetism controlled by Fe on Y; Co_X induced | T90, T91 |
| B2 Co-Fe closed-shell solutes | 225 | Ni and Cu interfere; front saturated (180/184/185) | T92 |
| low-Ms L21 Y dilution | 226 | early-TM (V, Ti) closes the gap from above | T93 |
| L21 Co2FeZ Z expansion | 227 | expansion lowers Tc and P | T94 |
| C1b NiMnSb Sb1-xZx | 228 | dilute Si/Sn +70 K Tc for +4.6 rho | T95 |
| Y-type CoFeCr(Ge) | 229-230 | Tc under-estimated 45-48% (T96); sp hole doping does not centre E_F, sp disorder doubles rho (T97) | T96, T97 |

Unchanged since 078: the overall Pareto front (B2 180/185 for low rho and high Tc at P_sigma 0.99-0.996; L21 133/196/010 and C1b 132/228 for P_sigma >= 0.998). Changed: the low-Ms gap (M < 1.0 muB/atom, P_sigma >= 0.99, rho < 20, Tc > 800 K) is now known to be (i) Tc-unresolvable for Y-type hosts in this method (T96) and (ii) rho-limited (>= 35) in Cr-based Y-type hosts (T97). The B2 Co2Cr0.6Fe0.4Al point (094: P 0.988, rho 124, M 0.93) is the only other low-Ms Cr host, and its rho was never separated into sp-sublattice versus Y-site contributions.

## 2. External evidence (this refresh)
- S0118 Miura 2004 (registry, KKR-CPA): Cr-Al disorder preserves the polarization of Co2CrAl, Co-Cr disorder destroys it; P decreases with Fe.
- S0328 Fecher et al. 2005 (new, abstract): ordered Co2Cr1-xFexAl all have a minority gap at E_F; XMCD for x = 0.4.
- S0119 Inomata 2006 (registry): B2/A2 CCFA films and TMR.
- U0185 (summary): epitaxial CCFA/MgO MTJs 109% RT TMR, tunneling P 0.88 (B2 films). U0184 (summary): inverse TMR -66% RT in sputtered CCFA junctions - conflicting sign evidence, interface-dependent.
- Negative/conflicting: S0329 Jamer 2016 (new, abstract) - ordered Cr2CoGa films are semiconductor-like (activation 87 meV); S0330 Meinert 2013 (new, abstract) - Cr-based inverse Heuslers are thermodynamically unstable. These argue against compensated Cr inverse Heuslers as low-rho electrodes.
- Recent 24-month coverage: no new primary CCFA or Cr-based low-Ms Heusler study verified in this refresh (Q752); the 2025 device-need sources S0282/S0002 (low-Ms STT layers, low damping) remain the recent anchors. Coverage gap stated.

## 3. Problem -> evidence -> gap -> implication
Problem: low-Ms high-P electrodes with low rho. Evidence: Y-type Cr hosts saturate at rho about 35 (229) and degrade with sp disorder (230); B2 CCFA has rho 124 (094) with P 0.988; S0118 says Y/Z (Cr-Al) disorder is benign for P. Gap: is the high B2 rho due to Y/Z swapping or to Cr/Fe Y-site chemistry? Implication: compute L21 Co2Cr0.6Fe0.4Al (Al ordered, Cr/Fe CPA on Y); rho <= 40 would make CCFA the low-Ms reference; rho >= 80 would show the Cr-host low-Ms gap is chemistry-limited and end the low-Ms objective in Cr hosts.

## 4. Coverage
Searches Q749-Q755 (WebSearch, arXiv abstract pages). New sources S0328-S0330. Unverified U0184-U0185. Re-used S0118, S0119, S0282, S0002. Maintenance in this block: unverified_research.csv backfilled (U0153-U0183).

## Addendum (2026-10-08T03:13:20 UTC, after material 231) - T98: Co2(Cr,Fe)Al rho is Y-site-chemistry-limited
- 231 L21 Co2Cr0.6Fe0.4Al at 10.78 (vertex 10.817): M 3.80 (SP), P_sigma 0.906, rho 115, Tc_tc 699 K vs B2 094 0.988/124/586 K. Ordering Al barely lowers rho; Cr/Fe d disorder on Y (moments 1.67/2.92) dominates majority scattering; B2 disorder suppresses minority edge conduction more, so P_sigma is higher in B2. Not supported. With T97, the low-Ms gap in Cr-based Heuslers is rho-limited in this method; leave this objective in Cr hosts.
