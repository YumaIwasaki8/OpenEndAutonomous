# Trend review 015 — negative-spin Mn–V–Al chemistry, disorder, and the next exploitation step

Reviewed 2026-09-27 after material 071 closed the 70-material checkpoint. This review covers the completed Mn2VZ sequence M061–M071 and refreshes the next-decision logic; it is maintenance inside the continuing 300-material campaign, not a stopping point.

## New campaign evidence since review 014

- Ordered Mn2VAl (M066) is the clean high-exchange/low-resistivity reference: Tc_tc 746.6 K, P_DOS -0.8284, P_sigma -0.7470, and rho 37.96 micro-ohm cm.
- Z-site Si tuning is not monotonic at low concentration. M067 (10% Si) preserved Tc 717.2 K but slightly weakened P_sigma to -0.7395 and raised rho to 58.01; M061 (20% Si) reached P_sigma -0.8475 with Tc 686.7 K and rho 77.01. Another fine Si increment is therefore lower priority than resolving the new antisite result.
- Isovalent Ga is detrimental to current polarization before strongly changing exchange: M068 (10% Ga) retained Tc 743.7 K but weakened P_sigma to -0.6205. Pure Mn2VGa M065 was much weaker still. This is a chemistry/hybridization effect, not merely a valence-electron-count trend.
- The exact co-antisite model Mn2.2V0.6Al1.2 (M069) reproduced the literature-scale DOS polarization (P_DOS -0.7839) but had mesh-stable P_sigma -0.2056, Tc 544.3 K, and rho 95.23. DOS polarization is therefore not a transport surrogate in the disordered family.
- The Al_V-only control Mn2V0.8Al1.2 (M070) restored P_sigma to -0.5084 and Tc to 612.8 K but remained inferior to ordered M066, showing that Al_V scattering is harmful yet does not explain the full M069 collapse.
- The complementary Mn_V-only control Mn2.2V0.8Al (M071) refuted the frozen causal hypothesis. It retains antiparallel Mn_Y=-3.16015 muB, P_DOS -0.9280, Tc 633.0 K, and extreme negative P_sigma -0.9686 at bz35 / -0.9640 at bz45 with rho 83.05 / 80.50. Thus Mn_V alone is not sufficient to depolarize current; the M069 collapse is nonlinear or specifically associated with combined Mn_V+Al_V disorder.

## Refreshed external evidence

- Sato et al. (S0178, DOI 10.1103/PhysRevMaterials.8.114408) remains the decisive exact-family source. Its accepted manuscript reports that V_Mn creates an in-gap state, whereas Mn_V and Al_V weakly affect the majority gap; Mn-rich and Al-rich films improve order and reduce V_Mn. It also demonstrates composition-dependent negative CPP-GMR. These claims support the sign and gap-tolerance interpretation but do not supply a like-for-like bulk Kubo P_sigma comparator.
- Yamashita et al. (S0176, DOI 10.1103/4pf9-fz9w) keeps finite-temperature spin disorder and the difference between DOS and conductivity polarization central. M071 is a 0 K candidate for that future test, not a finite-temperature device conclusion.
- Weht and Pickett (S0185, DOI 10.1103/PhysRevB.60.13006) anchors the ordered Mn2VAl half-metallic-ferrimagnet mechanism.
- Midhunlal et al. (S0187, DOI 10.1016/j.jmmm.2025.173715) identifies Mn2V0.5Co0.5Al as a current compensated-ferrimagnet finalist with neutron-diffraction and disorder evidence. It remains the strongest distinct-family alternative, but its possible L21/XA change and small-net-moment branch make it a different question from the active M071 exploitation interrupt.
- Li et al. (S0181, DOI 10.1016/j.jmat.2023.11.013) shows experimentally that antisite fraction and Si substitution jointly alter Mn2VAl transport. It reinforces the need to distinguish ideal CPA coordinates from real coupled order changes.

## Strategy consequence for material 072

M071 triggers exploitation because its absolute conductivity polarization remains above 0.95 after the registered denser-mesh check and it forms a new Pareto trade-off: much stronger polarization than M066, higher Tc than M062, but higher resistivity and lower Tc than M066. The next candidate gate must include at least two local alternatives alongside the deferred compensated-family option.

The leading candidate is Mn2.1V0.9Al with 10% Mn_V on the Y site. It is a distinct composition and tests whether the extreme current polarization appears immediately at low Mn_V dose or peaks nonlinearly at 20%. Alternatives must include a second nearby composition-changing Mn/V/Al point (for example Mn2.3V0.7Al, subject to exact evidence and identity audit), Mn2V0.5Co0.5Al as the strongest family shift, and a chemically distinct exploration candidate. Same-composition occupancy or mesh changes remain internal runs and cannot inflate the material count.

The frozen M072 criteria should be set only after its mandatory full specification reload and candidate-specific search. A reasonable decision target is preservation of Mn/V opposition and negative P_DOS, with explicit comparison against M066, M071, and M062; an extreme P_sigma again requires bounded validation.

## Limits and unresolved questions

All campaign values are fixed-lattice, 0 K, collinear PBE/SRA single-site CPA results. They omit finite-temperature DLM disorder, SOC, interfaces, relaxation, phase stability, damping, and real multi-sublattice occupancy. The observed nonlinearity between M069, M070, and M071 is a calculated comparative fact for these models; attributing it to a particular scattering channel is an inference requiring spectral or explicit order-resolved transport analysis.
