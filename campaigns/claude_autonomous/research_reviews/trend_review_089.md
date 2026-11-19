# trend_review_089 - Calibration block for the final ranking: Mn-host Heusler Tc (L21 vs B2 Co2MnAl) (2026-10-08 UTC)

Trigger (Section 6.1): change of objective from discovery to calibration after T103 (heavy-element substitution method-limited) and saturation of the B2 (T102) and C1b (T101) fronts; the final ranking needs reliable Tc calibration per family.

## 1. Campaign calibration status (re-checked)
| family | material | calc Tc_tc | measured | ratio |
|---|---|---|---|---|
| B2 Fe-Co | (T84) | - | - | about 1.15 |
| C1b NiMnSb | 132 | 983 K | about 730 K (U0180) | 1.35 |
| L21 Co2MnSi | 133 | 908 K | about 985 K (S0211/S0212) | 0.92 |
| Y-type CoFeCrGe | 229 | 450 K | 866 K (S0326) | 0.52 |
| B2 Co2MnAl | 153 | 323 K | 677 K (S0245) | 0.48 |
Open: is the B2 Co2MnAl deficit a B2 Mn-Mn disorder effect (L21 would be about 0.9) or a host effect?

## 2. Evidence
- S0245 Umetsu 2008 (registry): L21 Co2MnAl Ms 4.07, Tc 726 K; B2 4.16, 677 K.
- S0339 Yamashita, Sakuma, Oogane 2024 (new, arXiv abstract): comparable Tc for Co2MnAl and Co2MnSi but much weaker zero-temperature exchange stiffness in Co2MnAl; finite-temperature spin disorder stabilises the stiffness - conflicting expectation (zero-T mean field may under-estimate L21 Co2MnAl).
- S0243 (2026), S0244 (2026): recent Co2MnAl disorder-transport and film-ordering work; summaries: large ANE in Co2MnAl, films favour B2.

## 3. Problem -> evidence -> gap -> implication
Problem: Tc ranking across families. Evidence: matched L21/B2 experiment (S0245) and a theory warning (S0339). Gap: same-method L21 Co2MnAl Tc. Implication: compute L21 Co2MnAl (benchmark, one material).

## 4. Coverage
Q780-Q783. New source S0339. Re-used S0245, S0243, S0244, S0246, S0021.
## Addendum (2026-10-08T06:17:43 UTC, after material 237) - T104: Z-dependent Tc calibration for Mn-host L21 Heuslers
- 237 L21 Co2MnAl at 10.82: M 4.11 (meas. 4.07), Tc_tc 439 K vs 726 K (ratio 0.605; B2 153: 0.48), Mn-Co 7.3 meV, P_sigma 0.633, rho 25.5. H-Mn-host-deficit supported, consistent with S0339. Calibration: Mn-host L21 Z = Si 0.92, Z = Al 0.60; apply Z-dependent correction to Al-containing Mn-host candidates in the final ranking.
