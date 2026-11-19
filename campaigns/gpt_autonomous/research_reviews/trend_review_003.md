# Trend review 003 — from Ga/Ge filling to CFGG antisite/order control

Reviewed 2026-09-26 after closure of material 009. This is new review content prompted by a mechanism change, not a renumbered copy of trend review 002.

## Campaign evidence that changes the question

The validated local L2₁ bracket now separates two bulk-screen objectives. At fixed `a=10.85 bohr`, material 008 (`Ga0.4Ge0.6`) gives `P_DOS=0.0771`, `P_sigma=0.9721`, `rho=9.252 micro-ohm cm`, and `Tc=1206.4 K`; material 007 (`Ga0.5Ge0.5`) gives `0.0958`, `0.9639`, `9.435`, and `1216.7 K`; material 009 (`Ga0.6Ge0.4`) gives `0.1553`, `0.9508`, `9.374`, and `1212.6 K`. All three transport results passed the same bz45 sensitivity test. Ga enrichment therefore raises DOS polarization, whereas Ge enrichment raises conductivity polarization; the difference is larger than mesh uncertainty. Finer Z-ratio interpolation would map a smooth trade-off but would not test why real films depart from an ideal single-Z-site CPA description.

## Trend 1: off-stoichiometry is used to suppress the most harmful antisites

Research problem → Stoichiometric or simple Z-disordered CFGG can lose the ideal minority gap through Co atoms on Fe sites, and experimentally deposited films are often Co-deficient/Fe-rich rather than exactly Co₂FeGa₀.₅Ge₀.₅.

Evidence → Chen et al. 2022 (S0019, DOI 10.1063/5.0109802) calculate that Co-on-Fe antisites fill the half-metallic gap. Fe-on-Co defects can suppress those defects but shift the Fermi level; added Ge can compensate that shift. Their composition series also shows a bounded single-phase window and secondary Co-Ge/Fe-Ge phases at excessive deviations. A separate 2022 composition/device study (S0027, DOI 10.1088/1361-6463/ac73c1) likewise finds that calculated polarization and device CPP-GMR do not peak at the same nominal composition. The 2025 STT study (S0021) deliberately uses a Co-deficient, Fe-rich deposited CFGG layer to suppress detrimental Co-on-Fe antisites.

Unresolved gap → The campaign has not yet tested a well-defined Fe-on-Co CPA state. AkaiKKR can evaluate its bulk DOS, exchange and scattering consequences, but it cannot prove that this occupancy dominates a real film or that secondary phases are absent.

Implication → A new-composition L2₁ screen with modest Fe substitution on both Co sublattices and Ge-rich Z occupancy has higher information gain than another 0.1 Ga/Ge increment. Its success criterion must demand that any DOS benefit is not purchased with a Ti-like resistivity penalty.

## Trend 2: B2/L2₁ labels alone do not uniquely specify the damaging disorder

Research problem → Recent devices show B2 and partial L2₁ signatures, but an order label does not identify which antisite pair controls polarization.

Evidence → Varaprasad et al. 2012 (S0029, DOI 10.1016/j.actamat.2012.07.045) report favorable mixed-composition PCAR polarization and calculations suggesting robustness for L2₁/B2 states near CFGG. Chen et al. (S0019) show instead that specific Co-Fe and Fe-Co defects have different electronic consequences. The 2025 STT work (S0021) observes stronger superlattice order with annealing but also emphasizes interdiffusion limits. The 2021 damping study (S0022) demonstrates that thickness, interfaces and magnetoelasticity influence the measured dynamical response.

Unresolved gap → A generic B2 prototype can be a useful phase control, but it conflates several possible Y/Z or antisite distributions and may not represent the device film. Same-composition occupancy changes within L2₁ are internal runs under the campaign identity rule, whereas a genuine B2 phase may be a distinct material.

Implication → Test the chemically explicit Fe-on-Co/Ge-rich composition before a generic B2 phase. Retain B2 as the next order-control alternative with its mapping documented.

## Trend 3: current device progress depends on interfaces and damping as well as bulk polarization

Research problem → A high bulk polarization scalar does not determine CPP-GMR, STT current, or damping.

Evidence → Taparia et al. 2024 (S0020, DOI 10.1080/14686996.2024.2388503) report 22.7% CPP-GMR using a CoFe/CFGG bilayer electrode. Taparia et al. 2025 (S0021, DOI 10.1038/s41598-025-31714-7) report reduced STT operational current with low-damping CFGG and CoFe/CFGG spin-injection layers. Chumak et al. 2021 (S0022, DOI 10.1038/s41598-021-87205-y) independently quantify damping and magnetoelastic/interface effects. The 2026 nanoform study (S0028, DOI 10.1016/j.jallcom.2026.186124) adds recent phase/moment context but not a matched transport comparator.

Unresolved gap → The campaign calculates bulk 0 K Kubo transport and mean-field exchange, not MR/RA, damping, interfaces or switching. No verified source uses the exact campaign setup.

Implication → Preserve the practical bulk gate (`P_sigma>=0.93`, `rho<=16 micro-ohm cm`, `Tc>=1000 K`) while treating device relevance as a reason for further study, not a device-performance prediction.

## Competing directions after the review

1. `Co1.8Fe1.2Ga0.4Ge0.6` L2₁, with Fe0.1Co0.9 on each X site, Fe on Y and Ga0.4Ge0.6 on Z: explicit off-stoichiometric/antisite mechanism; highest immediate information gain.
2. `Co2FeGa0.5Ge0.5` genuine B2 phase: order/phase control, but the atomistic disorder mapping is less unique.
3. `Co2Fe0.5Mn0.5Al0.5Si0.5` L2₁: deferred high-P_DOS endpoint with a known resistivity risk from materials 003–004.
4. `CoFeMnSi` XA: structurally distinct spin-gapless exploration with literature Tc near 620 K and lower continuity with the current Pareto front.
5. A finer Ga-rich CFGG ratio: potentially optimizes the local trade-off but has lower mechanism-discrimination value after the symmetric bracket.

The review therefore favors the explicit Fe-on-Co/Ge-rich composition for material 010, subject to candidate-specific exact/nearest-prior-art and phase-plausibility searches. A failure with `P_sigma<0.90` or `rho>30 micro-ohm cm` would argue against further dual-sublattice CFGG disorder; a useful result would motivate one bounded composition/order follow-up before leaving the family.

## Verified source set and coverage limits

Primary sources: S0019, S0020, S0021, S0022, S0027, S0028, S0029. Recent sources within the current 24-month window include S0020 (2024), S0021 (2025), and S0028 (2026). Evidence spans three independent research groups/studies, but several composition claims are abstract/database only. No source directly validates the exact proposed CPA occupancy, the fixed lattice, or the campaign's Kubo/Tc numbers; those remain prospective screening assumptions.
