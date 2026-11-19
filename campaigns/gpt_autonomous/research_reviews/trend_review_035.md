# Trend Review 035 — Ordered-limit benchmark after validated B2 Co2FeAl

Created for material 111 after B2 Co2FeAl became a validated Pareto point. This refresh asks whether ideal L21 order materially improves bulk current selectivity beyond B2, or whether B2 already captures the useful trade-off.

## Research problem → evidence → gap → calculation implication

1. Material 110 showed that Co-sublattice order is decisive: relative to material 109 A2, B2 changed P_DOS from −0.5907 to +0.3121, raised validated P_sigma from 0.7374 to 0.996962, lowered rho from 34.26 to 27.07 μΩ cm, and retained Tc=1062 K. The unresolved question is whether Fe/Al order adds useful transport performance or merely produces an idealized upper bound.
2. Gonzalez Szwacki et al. 2016 (S0009) explicitly compare ordered L21 and B2-like Fe/Z antisite states in Co2FeAl1−xSix, identifying defects as a mechanism that reduces half-metallicity. This supports an ordered Co2FeAl benchmark at fixed composition.
3. Miao et al. 2018 (S0001) found experimentally accessible B2 films already give 58 ± 7% surface polarization at 300 K, while interfaces and thickness reduce it. Thus a better bulk L21 scalar does not by itself imply a better fabricated junction.
4. Hojo et al. 2024 (S0011) and Bhat et al. 2025 (S0059) show that high order in Co2FeAl-based substitution series remains an active route to half-metallicity, but composition and order co-vary. The fixed-composition L21 calculation isolates order.
5. Abegail et al. 2026 (S0236) emphasize that B2 Co–Fe–Al is synthetically accessible and phase complexity matters. The ordered calculation is therefore a bounded benchmark with a stopping condition, not an assumption that L21 is easier to synthesize.

## Decision implication and limits

Select stoichiometric ordered L21 Co2FeAl at 5.70 Å as the final fixed-composition order endpoint. Require zero-field release and full properties; validate any P_sigma≥0.95 once at bz45. If L21 does not materially improve P_sigma/rho beyond validated B2, stop the order ladder and retain B2 as the practical candidate. CPA/PBE/SRA omits finite-temperature disorder, interfaces, SOC, and formation energetics.
