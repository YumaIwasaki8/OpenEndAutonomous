# trend_review_011: ten-material refresh (031-039) and a new application class, low-damping bcc Fe-Co layers (2026-09-29)

Triggers (Section 6.1):
1. The ten-material refresh is due. It covers materials 031-039, plus 040 once decided.
2. The target application changes from CPP-GMR spin-polarized layers to low-damping magnetic layers (STO free layers, magnonic and high-frequency components).

## Re-check of earlier trends (what changed / unchanged)

**T9/R2 (order closes the minority channel): unchanged, strengthened.**
- 031 (L21 Si order) gave P_sigma 0.982.
- The antisite test in 033 run_002 lowered P_sigma from 0.981 to 0.940.

**T11 (Cr majority resonance): confirmed within the L21 host, with limits.**
- 033, 034 and 035 all have rho of 68-87 uOhm cm and P_sigma of 0.95-0.99.
- In B2 (036-038) the protection is only a pseudogap. The local optimum is 036 (P_sigma 0.943). Adding electrons (037) or swapping Al for Si (038) lowered P_sigma.

**New negative result: the inverse Heusler XA route does not help.**
- XA Fe2CoSi0.75Al0.25 (039) showed no minority gap at E_F in CPA: P_sigma 0.850 and Tc 963 K, against Du 2013 (S0051), which reports a zero-gap parent.
- The CPP-GMR Pareto front (033, 035, 036) did not move in 036-039.
- The spin-transport branch is therefore locally saturated.

## T12. Low intrinsic Gilbert damping via a minimum of N(E_F) in ordered/disordered Fe-Co-based alloys

**Problem.** STO free layers, magnonic waveguides and high-frequency inductors need metallic ferromagnets with low intrinsic damping alpha. Insulating ferrites have low damping, but they lack metallic conduction and high Ms.

**Recent and foundational evidence (literature):**
- S0052, Schoen et al., Nat. Phys. 2016:
  - Polycrystalline bcc Co25Fe75 shows alpha as low as about 2.1e-3 (reported minimum; intrinsic value lower).
  - The minimum coincides with a sharp minimum of the calculated DOS at E_F. Intrinsic damping is taken as proportional to N(E_F).
- S0053, Smith et al., Phys. Rev. Applied 2020 (epitaxial films):
  - V lowers the intrinsic damping of Fe by nearly a factor of 2, to about 0.001.
  - Al increases damping.
  - Both experiment and DFT point to N(E_F), not the average atomic number, as the dominant factor.
- S0054, Lu et al., Phys. Rev. B 110, 174428 (2024), first-principles work on FeCo:
  - Local chemical environment (Co content, Co-Co distance) changes the local damping by up to an order of magnitude, through local N(E_F) variations.
  - Consequence: chemical order is a damping lever.

**Campaign evidence (0 K KKR-CPA, states/Ry/atom, both spins).**

| Material | Structure | N(E_F) (states/Ry/atom) | M (muB/atom) |
|---|---|---|---|
| A2 Fe.63Co.27Al.10 (011) | A2 | 9.23 | — |
| A2 Si analogue (012) | A2 | 9.85 | — |
| A2 V analogue (014) | A2 | 11.20 | — |
| A2 Fe.50Co.45Al.05 (027) | A2 | 12.22 | — |
| B2 Fe.50Co.45Al.05 (028) | B2 | 5.02 | 2.10 |
| B2 Fe.65Co.27Si.04Cr.04 (020) | B2 | 10.1 | — |

- Going from A2 (027) to B2 (028) at the same composition cuts N(E_F) by 59%.
- The reduction is lost at 27% Co with Cr present (020).
- In the Fe-Co host, V raised N(E_F) (014), unlike V in pure Fe (S0053). The effect of a third element depends on the host E_F position.

**Gap.**
- It is not known how the B2-induced N(E_F) reduction evolves between 45% and 27% Co.
- There is a trade-off between N(E_F) (the damping proxy) and Ms (which enters alpha as 1/Ms).
- None of the campaign alloys has been screened for damping.

**Conflicting / limiting evidence.**
- Damping also depends on spin-orbit strength and on the scattering rate (the conductivity-like vs resistivity-like regimes). SRA CPA gives neither alpha nor SOC.
- N(E_F) and N(E_F)/M are proxies only.
- S0053 finds Al detrimental in Fe, although Al gives the lowest A2 N(E_F) in our Fe-Co data (011). This needs a host-specific check.

**Implication for the next calculations.**
- Map N(E_F), M and Tc for B2 Fe-Co-Al between 45% and 25% Co, where Ms is higher.
- Compare against a disordered Schoen-composition control.
- Record the proxy N(E_F)/M.
- Do not claim alpha values.

## Sources
S0052, S0053, S0054 (new); S0051, S0049, S0041 re-checked; campaign materials 011-014, 020, 027-039.
