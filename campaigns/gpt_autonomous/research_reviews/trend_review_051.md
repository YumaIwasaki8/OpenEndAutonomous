# Trend review 051 — low-dose Si tuning of the Co2FeAl frontier

Date: 2026-09-29 (Asia/Tokyo). Trigger: the Co2MnSn/Sb two-sided exploitation branch closed at material 136, and the search returns to a distinct high-temperature L21 family.

## Problem → evidence → gap → implication

1. **Preserve a strong multi-objective bulk frontier while introducing a controlled fourth element.** Material 111 (ordered L21 Co2FeAl) gives P_DOS=0.4003, validated P_sigma=0.97423, rho=5.51 micro-ohm cm and mean-field Tc=1288.7 K. Material 005 (Co2FeAl0.75Si0.25) retains Tc=1294.4 K but falls to P_DOS=0.1610, P_sigma=0.95830 and rho=9.94. The unresolved gap is the steep 0<xSi<0.25 interval. **Implication:** xSi=0.125 is a mechanism-discriminating interpolation, not a generic composition subdivision: it tests whether small electron-count tuning preserves the low-rho/high-current-polarization frontier.

2. **Ideal-band predictions are limited by disorder and polarization definition.** S0009 studies Co2FeAl1-xSix on the conventional x=0,0.25,0.5,0.75,1 grid and reports Si-driven Fermi-level/defect trends, but it does not resolve x=0.125 or provide matched Kubo polarization. S0001 directly measures only 58+/-7% surface spin polarization for B2 Co2FeAl films at room temperature, showing that ideal bulk DOS polarization is not an interface measurement. **Implication:** keep P_DOS and P_sigma separate and treat the L21 CPA result as a bulk screen.

3. **Recent work strengthens the order-sensitivity warning.** S0235 (2025) reports an A2 Co2FeAl nanoalloy with high moment/Tc and magnetoresistance, while its calculations show strong polarization degradation with disorder. This supports high-temperature feasibility but contradicts any assumption that disorder automatically preserves half-metallicity. **Implication:** use ordered Co/Fe sublattices with only Al/Si CPA for the current question, and list B2/A2 order sensitivity as missing experimental evidence.

4. **Device relevance remains conditional.** Co2FeAl/Co2FeAlSi films are actively considered as spin-polarized electrodes, but surface/interface polarization, damping, anisotropy and junction RA/TMR are not determined by the present bulk calculation. **Implication:** a favorable result supports an electrode-screen recommendation only, followed by PCAR/interface and order measurements.

## Decision boundary

The strongest next test is Co2FeAl0.875Si0.125 in L21 with Al/Si CPA at the Z site. Compare it directly with M111 and M005. Full support requires P_DOS>=0.30, P_sigma>=0.97, rho<=7 micro-ohm cm, Tc>=1250 K and moment 5.0–5.5 muB/f.u.; partial support requires four of five including P_sigma>=0.95 and Tc>=1150 K. P_sigma>=0.95 triggers exactly one bz45 conductivity validation. If the low-dose point already loses the M111 frontier, leave this interpolation branch rather than subdividing indefinitely.

Sources: S0001, S0009, S0235. Recent exact low-dose experimental evidence was not identified; novelty is therefore bounded to the documented search scope, and synthesis claims remain qualified.
