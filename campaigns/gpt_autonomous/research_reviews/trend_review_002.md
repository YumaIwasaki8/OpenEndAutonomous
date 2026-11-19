# Trend review 002 — leaving the Ti/CFAS local route for device-linked Heusler exploration

Review time: 2026-09-26 UTC  
Trigger: material 006 challenged the transferable Ti band-edge hypothesis and met the pre-registered leaving criterion; this is a material-family/mechanism refresh before material 007, not a ten-material milestone.

## Problem → evidence → gap → calculation implication

1. **Problem: high bulk polarization must survive realistic chemical order and interfaces.** The first six campaign points show that every Fe/Mn/Al/Si candidate can retain high Kubo transport polarization, but the DOS response is nonmonotonic; adding Ti to both Y- and Z-disordered CFAS instead produced P_DOS=0.1433, P_sigma=0.8254 and rho=71.83 micro-ohm cm. S0013 shows that Ti-for-Fe improves minority-edge placement and L21 ordering in Si-only Co2Fe1-xTixSi films, but that favorable mechanism did not transfer to the present dual-CPA calculation. **Gap:** disorder channels and chemical family cannot be inferred from ordered or single-disorder endpoints. **Implication:** stop subdividing Ti-CFAS and test a directly device-validated Z-site-disordered family.

2. **Problem: CPP-GMR/read-head electrodes require spin asymmetry, low damping and tolerable resistance together.** S0020 reports a 22.7% CPP-GMR ratio for CoFe/Co2FeGa0.5Ge0.5 bilayer electrodes, roughly three times the single-CoFe device and twice the single-CFGG device in that study. S0021 reports low-damping CFGG free layers and reduced critical current for spin-transfer-torque reversal. S0022 independently establishes epitaxial CFGG films with low damping and quantifies magnetoelastic/interface-dependent losses. **Gap:** these device studies do not provide the same bulk Kubo P_sigma, rho and mean-field Tc used in this campaign. **Implication:** a provenance-matched CFGG L21/CPA screen has high information gain and direct application relevance.

3. **Problem: half-metallicity in CFGG is order- and stoichiometry-sensitive.** S0019 calculates that Co-on-Fe antisites fill the half-metallic gap, while selected Fe/Ge excess can suppress harmful antisites; it also experimentally identifies a phase-pure L21 composition window and secondary-phase risks. **Gap:** the exact stoichiometric Ga0.5Ge0.5 CPA state at an estimated lattice is not a phase-stability calculation and may not reproduce ordered-film behavior. **Implication:** freeze conservative success criteria, keep synthesis claims qualified, and interpret any good bulk result as a screening signal rather than proof of a robust device phase.

4. **Problem: continued exploitation of the Fe/Mn chain remains an obligation but may be redundant.** S0012 and S0014 support high polarization and CPP-GMR near Co2Fe0.5Mn0.5Si, while S0016 warns that Mn-rich interfacial phases can form. Campaign materials 003–004 already show that more Mn raises P_DOS/P_sigma while penalizing rho. **Gap:** the exact five-element Fe0.5Mn0.5Al0.5Si0.5 endpoint is uncalculated. **Implication:** keep it as a finalist, but prefer CFGG now because it tests a different, experimentally device-linked scattering/order regime after two Mn points.

5. **Problem: broader structural/electronic exploration is needed to avoid local-family lock-in.** S0024/S0025-class evidence (to be registered if selected) supports equiatomic CoFeMnSi as a spin-gapless quaternary with experimental disorder tolerance, while recent S0026-class work on Co2MnAl0.5Si0.5 predicts high Tc and half-metallicity. **Gap:** these alternative polarization definitions and ordered structures are not directly comparable to campaign Kubo results. **Implication:** retain CoFeMnSi (XA/LiMgPdSn) and Co2MnAl0.5Si0.5 (L21) as future exploration candidates, not pre-generated inputs.

## Decision boundary for material 007

The leading candidate is stoichiometric Co2FeGa0.5Ge0.5 in the L21 prototype with Ga/Ge CPA on Z. It should be selected only if candidate-specific evidence confirms exact prior art, disorder/phase risks and recent device need. Support requires P_sigma at least 0.95, rho no worse than the current Mn-rich frontier (approximately 16 micro-ohm cm), Tc above 800 K and a nonnegative/competitive P_DOS. A favorable extreme requires a registered transport-mesh validation. Failure should redirect the search toward the deferred Fe/Mn endpoint or a structurally distinct spin-gapless/compensated candidate rather than repeated Ga/Ge subdivision.

## Verified source set used in this refresh

- S0012: Hasnip et al. 2014, Co2FexMn1-xSi disorder and polarization, DOI 10.3390/ma7031473.
- S0013: Chen et al. 2017, Ti-for-Fe ordering/spin-polarization in Co2FeSi, DOI 10.1063/1.4985237.
- S0014: Sakuraba et al. 2014, Co2(Fe,Mn)Si CPP-GMR, DOI 10.3379/msjmag.1403R001.
- S0016: Law et al. 2023, Mn-rich interfacial phases in Co2FexMn1-xSi, arXiv:2312.15562.
- S0019: Chen et al. 2022, CFGG off-stoichiometry and phase stability, DOI 10.1063/5.0109802.
- S0020: Taparia et al. 2024, CFGG/CoFe CPP-GMR read-head sensor, DOI 10.1080/14686996.2024.2388503.
- S0021: Taparia et al. 2025, CFGG low damping and spin-transfer-torque reversal, DOI 10.1038/s41598-025-31714-7.
- S0022: Chumak et al. 2021, magnetoelasticity and damping in CFGG and CFMS films, DOI 10.1038/s41598-021-87205-y.

Coverage limits: publisher abstracts and open full text were mixed; no exact campaign-method quantitative comparator was found. The refresh is complete for choosing a screening family but qualified for numerical comparison and novelty.
