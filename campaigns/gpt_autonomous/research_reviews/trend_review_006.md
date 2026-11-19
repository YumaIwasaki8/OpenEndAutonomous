# Trend Review 006 — Fe-rich inverse-Heusler band-gap tuning after the Co–Fe–Mn–Ge stop

Date: 2026-09-26 UTC

Scope: This refresh follows 23 resolved materials and the bounded M021–M023 Co2(Fe,Mn)(Ga,Ge) sequence. M023 retained mesh-stable current polarization (P_sigma=0.99062) and lowered rho to 8.023 micro-ohm cm, but P_DOS reversed to -0.02566. The review therefore leaves that interpolation and rechecks experimentally synthesized substitutional mechanisms that can place EF in a minority gap while preserving exchange.

## 1. Problem: repair the campaign's DOS-polarization versus exchange trade-off

The strongest high-exchange campaign materials generally have only modest or negative total-DOS polarization: M001 has Tc=1283 K but P_DOS=0.180, while M023 has Tc=1080 K and P_DOS=-0.0257. Conversely, ordered CoFeCrSi/Ge candidates M017/M020 reach P_DOS=0.912/0.930 but only Tc=478/440 K in the matched AkaiKKR method. M011 remains the best joint point among dual-CPA candidates (P_DOS=0.572, P_sigma=0.987, Tc=1068 K), at the cost of rho=18.66 micro-ohm cm.

Recent exact-family evidence changes the preferred mechanism. Biswas, Alagarsamy and Srinivasan (S0056, JMMM 2024, DOI 10.1016/j.jmmm.2024.172648) synthesized Fe2-xCrxCoSi for x=0–1. All x<=0.75 were phase-pure XA; Cr lowered moment and Tc but increased calculated GGA+U polarization, with Fe1.5Cr0.5CoSi identified as the 100%-polarized compromise having higher moment/Tc than FeCrCoSi. Luo, Meng and Cai (S0057, JMMM 2011, DOI 10.1016/j.jmmm.2011.04.015) independently synthesized Fe1.5M0.5CoSi and attributed the high polarization to low-valence substitution opening a minority gap; their transition temperatures stayed above 650 K.

Unresolved gap: neither paper reports a matched PBE/SRA KKR-CPA total-DOS/Kubo-transport result, and S0056 uses GGA+U for the electronic claim. The campaign already underestimates the experimental CoFeCrSi/Ge transition scale, so absolute Tc agreement is not expected.

Implication: Fe1.5Cr0.5CoSi is a high-information composition because it tests whether partial, rather than endpoint, Cr substitution can keep the campaign's Cr-derived P_DOS while restoring Fe-rich exchange and conductivity.

## 2. Problem: model the experimentally relevant substitution without erasing site physics

S0057 reports that the low-valence M atom preferentially replaces Fe on the 4c-like sublattice rather than randomizing all transition-metal sites. The selected CPA model therefore keeps Fe, Co and Si ordered on their other XA sublattices and uses Fe0.5Cr0.5 on the substituted Fe site. This is an explicit site-selective disorder model, not an A2 average.

The experimental endpoint lattice constants are close: CoFeCrSi was modeled at 5.61 A in S0037, while Fe2CoSi is reported near 5.645 A in the verified endpoint literature. A linear midpoint estimate gives 5.6275 A (10.635 bohr). Properties are conditional on this unrelaxed estimate.

Unresolved gap: short-range order and Fe/Co antisites are not represented by single-site CPA. S0056 reports calculated polarization above 98% under Fe-Co disorder for x>=0.5, but that metric and disorder model are not identical to the campaign calculation.

Implication: first establish the site-selective CPA baseline. Only an extreme or contradictory result justifies one bounded internal mesh/order check; do not create a dense composition grid.

## 3. Problem: keep device relevance and finite-temperature claims metric-specific

Kurniawan, Miura and Hono (S0058, Phys. Rev. Materials 2022, DOI 10.1103/PhysRevMaterials.6.L091402) show that finite-temperature sp polarization can differ sharply from total spd DOS polarization, and that Fermi-level tuning is essential for MR electrodes. This reinforces the M022/M023 observation that P_sigma can remain near 0.99 when P_DOS is small or negative. It does not transfer a finite-temperature value to Fe1.5Cr0.5CoSi.

The plausible role is a spin-current injector or CPP-GMR/MTJ electrode. Bulk P_DOS, Kubo P_sigma and Tc are screening observables only; interface symmetry filtering, damping, anisotropy, finite-temperature polarization and MR remain uncalculated.

## 4. Finalist comparison for iteration 024

- Fe1.5Cr0.5CoSi, XA with Fe/Cr 50:50 on one Fe sublattice: exact recent experimental optimum and direct test of exchange recovery relative to M017. Principal risk is that PBE/CPA does not reproduce the GGA+U gap.
- Fe1.75Cr0.25CoSi, same XA substitution: likely higher moment/Tc but S0056 places the 100% calculated-polarization optimum at x=0.5, so it is a weaker first discriminator.
- Co2Fe0.5Mn0.5Al0.375Si0.625, L21 dual CPA: could interpolate M011/M013's high-Tc/high-polarization frontier, but it extends an already sampled local series without addressing the new Cr/Fe exchange mechanism.
- Co2FeAl0.4Sn0.6, L21 Z-site CPA: S0058 predicts robust finite-temperature sp polarization, but total spd polarization is -1.7% in that study and Sn expansion may weaken exchange; it is a valuable independent future branch.
- Co1.5FeTi0.5Al, ordered/CPA X-site substitution: S0059 (Intermetallics 2025, DOI 10.1016/j.intermet.2025.108783) reports improved order and half-metallicity, but M006 showed a severe Ti-associated exchange/transport penalty in a different site geometry, making it a secondary mechanism test.

Decision guidance: choose Fe1.5Cr0.5CoSi for M024. Freeze a one-point stopping condition: remain in this series only if P_DOS substantially exceeds 0.8 and Tc rises clearly above M017, or if a surprising transport result requires a single adjacent discriminator. Otherwise leave the Fe/Cr/Co/Si family.

## Coverage limits

S0056 is recent and exact but publisher access exposes the abstract and section snippets rather than the complete numerical tables. S0057 is exact and experimentally anchored but older. S0058 addresses finite-temperature polarization in other Co-based Heuslers. No matched longitudinal Kubo dataset for Fe1.5Cr0.5CoSi was verified. Quantitative comparisons must therefore separate experimental/GGA+U polarization, campaign P_DOS and campaign P_sigma.
