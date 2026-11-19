# Trend review 050 — main-group electron-count tuning in Co2Mn(Sn,Sb)

Reviewed 2026-09-28 UTC for material 134 after the exact B2 CFAS discriminator failed its resistivity target. The mechanism changes from transition-metal/main-group intermixing on a B2 partner site to a chemically ordered L21 backbone with substitution confined to the main-group sublattice.

## Research problem → evidence → gap → calculation implication

1. **The campaign needs high polarization without the full-B2 scattering penalty.** M133 retained validated P_sigma=0.992048 and Tc=1112 K but rho=40.48 micro-ohm cm, worse than both M110 B2 Co2FeAl and M001 L21 CFAS. In contrast, M027 Co2Mn0.8Fe0.2Sn0.6Sb0.4 reached P_sigma=0.998079, rho=11.60 and Tc=915 K, while M028 at Sn/Sb=0.5/0.5 retained P_sigma=0.995759 and rho=11.93 but lost DOS polarization. **Implication:** remove Fe at the exact M028 main-group ratio to isolate whether Mn/Fe mixing caused the DOS-polarization loss and whether an ordered Mn site preserves the favorable transport trade-off.

2. **The exact Sn/Sb series is experimentally realized.** Paudel et al. (S0283) arc-melted and annealed Co2MnSnxSb1-x for x=0,0.25,0.5,0.75,1.0, finding predominantly L21 phases; x>=0.5 avoided the stronger secondary-phase issue of the Sb-rich endpoint. The same work measured magnetic and transport behavior and observed a low-temperature crossover interpreted as loss of half-metallic transport. **Gap:** those measurements do not provide a zero-temperature Kubo current polarization directly comparable with this campaign.

3. **Sb substitution is predicted to tune EF into a minority gap, but the prediction is functional-sensitive.** Singh et al. (S0064) predicted enhanced or complete spin polarization in Co2MnSn1-xSbx through Fermi-level tuning. A recent FP-LAPW study (S0061, 2025) again finds ferromagnetic L21 states and half-metallicity with Sb under mBJ, while standard GGA gives a less favorable picture. **Implication:** pre-register both high-P support and a PBE failure mode; do not treat mBJ half-metallicity as guaranteed under AkaiKKR PBE/SRA.

4. **Parent Co2MnSn is experimentally accessible but not ideally half-metallic.** Dhakal et al. (S0284, 2023) electrodeposited Co2MnSn films and reported a moment near the Slater-Pauling scale. Resonant-photoemission work on Co2MnSn reports finite EF spectral weight and correlation sensitivity. **Implication:** the 50:50 Sb point is a genuine electron-count test rather than a trivial interpolation from a perfect parent.

5. **Device translation remains interface- and temperature-dependent.** Bhattacharya et al. (S0065, 2024) predict strain-sensitive spin tunneling for Co2MnSb/HfIrSb, showing current interest in Sb-based Co2Mn electrodes but not validating the selected bulk alloy or interface. **Implication:** at most assign a supported bulk screen; require finite-temperature polarization, order, and junction measurements.

## Candidate-direction conclusion

Select Co2MnSn0.5Sb0.5 in cubic L21 with Sn/Sb CPA only on the Z sublattice. It is an exact experimentally synthesized series point and a direct same-Z-ratio comparison with M028 after removing 20% Fe from the Mn site. This distinguishes Y-site disorder from main-group electron-count effects more cleanly than another B2 derivative. Use a conventional lattice a=5.99 A, the midpoint of the approximately 6.00 A Co2MnSn scale and the closely matched Sb-rich series scale, as a fixed unrelaxed screening value. Validate transport once at bz45 if P_sigma>=0.95.

## Evidence scope and limitations

S0283 and S0284 were verified through accessible primary records/full text; S0061, S0064 and S0065 were reused with stable campaign IDs. No matched experimental Kubo P_sigma or mean-field Tc exists. The fixed-lattice single-site CPA model omits local relaxation, antisites, secondary MnSb, short-range Sn/Sb order, SOC, Hubbard/correlation sensitivity, finite-temperature spin disorder and interfaces.
