# Trend review 004 — return to the unresolved Fe/Mn endpoint after closing the CFGG antisite branch

Review time: 2026-09-26 UTC  
Trigger: material 010 refuted the explicit dual-X Fe-on-Co CFGG mechanism. This refresh changes the active mechanism and family back to Y-site Fe/Mn substitution in Al/Si-mixed L21 Heuslers.

## Problem → evidence → gap → calculation implication

1. **Problem: maximize spin polarization without losing the high transition scale of Co-based full Heuslers.** Campaign material 003, Co2Fe0.75Mn0.25Al0.5Si0.5, gave the strongest validated DOS polarization so far (0.3220), P_sigma=0.9721 and Tc_tc=1196.1 K, but rho rose to 15.827 micro-ohm cm. Material 004 at half that Mn content weakened P_DOS to 0.2095 while improving rho to 13.795. **Gap:** the x(Mn)=0.5 endpoint of this monotonic local DOS trend remains unresolved. **Implication:** one bounded endpoint calculation can determine whether the DOS gain continues or saturates while quantifying the scattering penalty.

2. **Problem: ideal Fe/Mn electronic trends are highly order-sensitive.** S0012 finds ordered Co2FexMn1-xSi strongly DOS-polarized but shows that Co-sublattice antisites can reduce or even reverse polarization. **Gap:** its Si-only DFT+U/supercell polarization is not interchangeable with the campaign's Al/Si Y/Z CPA PBE/Kubo metrics. **Implication:** preserve ordered Co sites, place only Fe/Mn on Y and Al/Si on Z, and treat the result as a model-specific disorder screen.

3. **Problem: device benefit requires a composition window, not merely an ideal half-metal.** S0014 reports CFMS/Ag/CFMS CPP-GMR peaking near Fe/Mn mixtures around x=0.4–0.5 and degrading above the useful window. S0016 reports Mn-rich interfacial layers in CFMS films, warning that bulk composition does not guarantee interface composition. **Gap:** neither source covers the exact five-element Al/Si-mixed candidate or campaign transport normalization. **Implication:** the endpoint is application-relevant but synthesis and interface claims must remain qualified.

4. **Problem: the Z-site Al/Si mixture has its own electron-count trend.** S0023 (2025) reports half-metallicity for Co2MnAl1-xSix from x=0.5 and a rising calculated transition temperature with Si. **Gap:** that work treats the Fe-free Mn endpoint and uses different DFT/Monte-Carlo definitions. **Implication:** it supports the Al0.5Si0.5 chemistry and makes Co2MnAl0.5Si0.5 a credible later endpoint, but the mixed Fe0.5Mn0.5 Y site is the cleaner next comparison to materials 003–004.

5. **Problem: avoid local-family lock-in after the endpoint.** CoFeMnSi has direct experimental/theoretical spin-gapless evidence (S0024, S0025), while material 009 remains the best-balanced CFGG point. **Gap:** the inverse/quaternary structure and lower reported Tc change several variables at once. **Implication:** retain CoFeMnSi and a clearly defined CFGG order-control phase as exploration alternatives after the Fe/Mn endpoint; do not pre-generate either input.

## Decision boundary for material 011

The leading candidate is Co2Fe0.5Mn0.5Al0.5Si0.5 in L21 with Fe/Mn CPA on Y and Al/Si CPA on Z. Support requires P_DOS above material 003 (0.3220), P_sigma at least 0.95, rho no greater than 22 micro-ohm cm, and Tc_tc at least 1000 K. A favorable extreme requires a registered bz45 transport check. If P_DOS fails to exceed material 003 or rho exceeds 30, leave this mixed Fe/Mn/Al/Si subdivision and favor structurally distinct exploration.

## Verified source set and limits

- S0012: Hasnip et al. 2014, disorder and polarization in Co2FexMn1-xSi, DOI 10.3390/ma7031473.
- S0014: Sakuraba et al. 2014, Co2(Fe,Mn)Si CPP-GMR, DOI 10.3379/msjmag.1403R001.
- S0016: Law et al. 2023, Mn-rich interfacial phases in CFMS films, arXiv:2312.15562.
- S0023: 2025 DFT/Monte-Carlo Co2MnAl1-xSix series, DOI 10.1016/j.matchemphys.2025.130434.
- S0024/S0025: experimental/theoretical CoFeMnSi spin-gapless evidence, DOI 10.1103/PhysRevB.91.104408 and 10.1016/j.jmmm.2021.168837.

Coverage is qualified: no exact primary report for Co2Fe0.5Mn0.5Al0.5Si0.5 was verified, and DOS, PCAR, CPP-GMR and Kubo polarizations are not interchangeable.
