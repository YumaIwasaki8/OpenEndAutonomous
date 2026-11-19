# Trend review 049 — B2 chemical order as a disorder-tolerant spin-current mechanism in CFAS

Reviewed 2026-09-28 UTC for material 133 after closing the Cu-for-Ni half-Heusler composition sequence. This review changes both structural family and mechanism: from dilute C1b X-site substitution to Fe/(Al,Si) intermixing in a Co-ordered B2 full-Heusler state.

## Research problem → evidence → gap → calculation implication

1. **High current polarization can survive substantial chemical disorder even when DOS polarization is modest.** Campaign material 110, B2 Co2FeAl, produced P_sigma=0.996962 and Tc_tc=1062.2 K but rho=27.07 micro-ohm cm and P_DOS=0.3121. Ordered material 111 lowered rho to 5.51 and raised Tc to 1288.7 K while reducing P_sigma to 0.97423. This shows that Co-sublattice order, not an ideal DOS gap alone, can support a highly spin-selective current. **Implication:** test whether Al/Si electron-count tuning lowers the B2 scattering cost without sacrificing the M110 transport asymmetry.

2. **The exact quaternary composition has experimentally resolved B2 disorder.** Wurmehl et al. (S0279) used 59Co NMR on bulk Co2FeAl0.5Si0.5 and found B2 the main contribution in the as-cast material, with a random Al/Si distribution; annealing increased L21 content but did not eliminate B2. Nedelkoski et al. (S0280) identified predominantly B2 ordering in an as-grown CFAS/Si(111) film. **Gap:** neither study provides matched zero-temperature Kubo conductivity polarization and mean-field exchange for the idealized full-B2 CPA state. **Implication:** the calculation is experimentally anchored but its transport values remain a model prediction.

3. **Ordering is a functional variable, not merely a crystallographic label.** Yi et al. (S0281) measured distinct spin dynamics in B2- and L21-ordered CFAS films, with a smaller relaxation rate for the B2 film. Bruski et al. (S0269) showed in Co2FeSi that B2 Fe-Si disorder can even reverse injected spin polarization relative to L21. **Implication:** compare B2 CFAS directly with campaign M001 L21 CFAS rather than transferring the ordered result; pre-register the possibility of a polarization sign or DOS/current decoupling change.

4. **The device opportunity is current, but interface structure remains decisive.** Kasuya et al. (S0018, 2025) reported room-temperature magnetoresistance in Co2Fe(Al,Si)/Ge/Co2FeSi vertical spin-valve devices on Si. Nedelkoski et al. (S0282, 2025) found that atomic termination at CFAS/Ge interfaces can strongly reduce or reverse calculated interfacial polarization. **Implication:** a favorable bulk B2 screen supports an electrode candidate only; it cannot establish spin-injection efficiency, MR ratio, damping, or interface robustness.

5. **Alternative mechanisms are less decisive now.** Fe2CoAl/Si inverse-Heusler tuning is disorder-sensitive and would reopen a branch whose Fe2CoSi/B endpoint already met its stopping rule. Ni0.9Co0.1MnSb offers a clean C1b electron-count contrast but would not satisfy the explicit post-M132 diversification instruction. A dilute-Si B2 Co2FeAl derivative changes composition and order simultaneously without the exact-state evidence available for CFAS. **Implication:** select exact-composition B2 CFAS as a structure-controlled discriminator, then close the comparison once one bounded transport validation is complete if triggered.

## Candidate-direction conclusion

Material 133 should be Co2FeAl0.5Si0.5 in the Co-ordered B2 cP2 representation: pure Co on one sublattice and Fe0.50Al0.25Si0.25 on the other, equivalent to the full formula after multiplying the two-site cell by two. Use half the 5.67 A conventional lattice (2.835 A = 5.357 bohr) so that the realized primitive volume matches the full-Heusler scale. The decisive comparisons are M110 B2 Co2FeAl and M001 L21 Co2FeAl0.5Si0.5. Success requires retaining high P_sigma and Tc while materially lowering rho relative to M110; a bz45 validation is mandatory if P_sigma>=0.95.

## Evidence scope and limitations

Primary sources S0279-S0282 and S0269 were opened at publisher or repository records; S0018 supplies recent device context. The exact idealized single-site CPA state is an abstraction of mixed B2/L21 samples, and no directly comparable Kubo P_sigma or bulk zero-temperature resistivity was verified. The model omits short-range order, SOC, temperature-dependent spin disorder, interface termination, damping, anisotropy, phase stability and annealing kinetics.
