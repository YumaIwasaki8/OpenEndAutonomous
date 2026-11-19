# trend_review_047 - family change: Fe-Co-Ni concentrated solid solutions (T40, majority-short-circuit conductors) after the rho benchmark (141) and bcc CoNiFe (142) (2026-10-04)

Trigger (Section 6.1): the search moved from Co2-based Heuslers (T39, closed in trend_review_046) to the Fe-Co-Ni
solid-solution family, for a new mechanism and target. The mechanism is majority-spin short-circuit conduction, and
the target combines low residual rho with high bulk spin asymmetry and high Bs.

What was re-checked: rho calibration status (141), the spintronic/soft-magnetic Pareto context and the CoNiFe film
literature (Q428-Q430).
What stays unchanged: the calibrated Heusler front and the Tc factors (C1b 1.35, L21 0.92).

## Research problem -> evidence -> gap -> implication

**Problem.** CPP-GMR reference/spin-injection layers and write-head cores need large bulk spin asymmetry at low
resistance, together with high Bs and Tc. Heusler half-metals give P_sigma near 1 but rho of 6-10 uOhm cm and
order sensitivity (138-140). 3d solid solutions are processing-robust but are usually treated as weakly polarized.

**Evidence.**
- S0225 (Jin 2016 Sci Rep, full text):
  - measured residual rho for NiCoFe is 4.87 uOhm cm (NiFe 10.37, NiCo 2.07);
  - Cr-containing alloys are 77-93 uOhm cm;
  - Ms of NiCoFe is 1.7 muB/atom.
- S0226 (Mu 2018 npj, abstract): in Fe/Co/Ni-only alloys the majority channel sees negligible disorder scattering
  and short-circuits the current; Cr/Mn scatter both channels.
- Campaign 141 reproduces this: rho 4.6 vs 4.87, giving f_rho 0.88-0.94, and P_sigma 0.87 even though P_DOS is
  -0.72.
- Campaign 142 extends it to bcc Co0.65Ni0.12Fe0.23:
  - rho 4.2 (4.3 at a finer mesh), P_sigma 0.90, M 1.82 muB/atom (1.86 T), Tc_tc 1508 K;
  - this is the lowest residual rho in the campaign at P_sigma about 0.9.
- Film context:
  - S0228 (2003): CoNiFe Bs is 1.96-2.14 T and rises with the bcc/fcc ratio;
  - S0229 (2002): films are mixed bcc/fcc;
  - S0230 (1997): S-doped nanocrystalline films reach 51 uOhm cm for eddy-current suppression;
  - S0227 (1998, record only): the original high-Bs report; its Co65Ni12Fe23 composition is unverified (U0111).
- Recent device context:
  - S0145 (2026 review): vertical Heusler devices;
  - S0106 (2025): CoFe/CFGG bilayer spin-injection layers.

  Both use CoFe-type layers next to Heuslers, so a low-rho, majority-conducting 3d alloy is a functional component.

**Conflicting or negative findings.**
- Sp additions (Al/Si; 091: rho 23) and Mn (058: P_sigma 0.28, rho 29) destroy the short circuit.
- The Fe-rich FeCo A2 members (079: P_sigma 0.82, rho 7.2) have higher M but a less clean majority channel.

**Gap.**
- No verified bulk spin-transport data (P_sigma, residual rho) exist for CoNiFe compositions, in either phase.
- The fcc fraction present in real films (S0229) has not been characterised at the same composition.

**Implications for the next calculations** (evaluated in each decision gate, not pre-selected):
- (i) the fcc counterpart of 142 at fixed composition, to isolate the phase effect relevant to mixed films;
- (ii) VEC tuning in bcc Fe-Co-Ni (Fe-richer for M, Ni-richer for majority filling);
- (iii) the bcc/fcc boundary as a stopping condition for the family.

AkaiKKR/CPA evaluates rho, P_sigma, M and Tc directly; it does not evaluate Bs anisotropy, coercivity or damping.

Family stopping rule (T40): at most four materials unless a new front point (M >= 1.9 muB/atom with P_sigma >= 0.9
and rho <= 5) appears.

Sources: S0225, S0226, S0227, S0228, S0229, S0230 (primary), S0145, S0106 (recent device context); U0111. Coverage:
8 verified, 6 primary experimental/computational studies, 2 recent (2025-2026). CoNiFe-specific recent (24-month)
work was not found.
