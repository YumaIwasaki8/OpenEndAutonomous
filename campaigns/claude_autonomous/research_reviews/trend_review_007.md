# trend_review_007 — application change: high spin-asymmetry, higher-resistivity fcc Co-Fe alloys for CPP-GMR spin-valve layers (2026-09-28)

Trigger: Section 6.1 change of target application (soft-magnet high-rho cores -> CPP-GMR read-head ferromagnetic
layers) and alloy family (fcc Ni-Fe -> fcc Co-Fe). trend_review_006 remains the record for permalloy (022-025).

## T8. Bulk spin-scattering asymmetry (beta) and resistivity of CPP-GMR ferromagnets
- Research problem: CPP-GMR read heads need ferromagnetic layers combining a large bulk spin asymmetry beta
  (majority/minority resistivity contrast) with a relatively high resistivity, because the signal DeltaRA scales with
  both; conventional CoFe has modest rho and beta, so half-metallic Heuslers (CFGG) are inserted (S0041, 2024;
  S0002, 2025) and Co-Fe-Al alloys are reported to raise DeltaRA through high rho plus large beta (leads U0031).
- Evidence (verified): Taparia et al. 2024 (S0041, STAM) - CoFe/CFGG bilayer electrodes give 22.7% MR and 6.5 mV
  output in polycrystalline CPP-GMR heads; annealed CoFe 18 uOhm cm vs CFGG 139 uOhm cm. Barwal et al. 2025 (S0002) -
  CFGG lowers STT critical current via low damping and spin-scattering asymmetry.
- Leads (unverified): Co90Fe10 beta ~0.40-0.45 at RT and spin-diffusion length ~12 nm (patent snippets, U0032);
  CoFeAl gives large DeltaRA from high rho and large beta (U0031).
- Link to campaign mechanism: this application needs the OPPOSITE of the soft-magnet design - keep the majority
  channel fast (no majority blockers such as Cr/V/Mo) while scattering the minority channel (sp additives, Fe),
  i.e. maximize P_sigma at elevated rho. The FeCo and permalloy results (trend_reviews 005/006) show sp additives
  (Si, Al) and Fe act on the minority channel while leaving sigma_up high (e.g. permalloy+Si: P_sigma 0.68).
- Unresolved gap: which sp additive in an fcc Co-rich host maximizes P_sigma x rho, and whether CPA predicts the
  experimental CoFeAl advantage. CPA computes P_sigma (a proxy for beta at 0 K) and rho; interface asymmetry gamma,
  spin-diffusion length and damping are not computable.

## Conflicts / cautions
- beta (RT, measured) and CPA P_sigma (0 K, bulk, no spin-flip) are different quantities; only trends are comparable.
- fcc Co-Fe is metastable relative to hcp (Co-rich) and bcc (Fe-rich) at RT; thin films are often fcc/bcc mixed.

## Recent-coverage statement
Verified within 24 months: S0041 (2024), S0002 (2025). Leads U0031/U0032 unverified (ScienceDirect/patents).

## Sources (stable IDs)
S0002, S0041 (new); leads U0031, U0032.
