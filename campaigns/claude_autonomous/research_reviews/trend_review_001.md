# trend_review_001 — Initial research map (2026-09-28)

Search services: WebSearch (general web) + WebFetch of arXiv abstract pages, PMC full text, NIMS press release.
Several publisher pages (tandfonline, pubs.aip.org, pubmed) returned 403/CAPTCHA; those items are recorded
with abstract-level or secondary-page evidence only. Search date window: foundations 2005–2017 plus recent
work 2024-09 → 2026-09 (24 months before search date).

Verified sources (see source_registry.csv): S0001 Kundu 2017 (full text), S0002 Barwal/Suto/Sakuraba 2025
(abstract), S0003 Gupta et al. 2024/2026 (abstract), S0004 Bainsla 2014 (abstract), S0005 Balke 2006
(abstract), S0006 Toyama et al. 2025 (NIMS press release + search record), S0007 Wurmehl 2005 APL (abstract),
S0008 Fecher 2006 JAP (abstract). Primary research papers: 8; recent (≤24 months): S0002, S0003, S0006.

## T1. Fermi-level placement inside the minority gap of Co2-based L21 Heusler alloys
- Problem: Co2MnSi and Co2FeSi are half-metallic in theory, but E_F sits near the lower (Co2MnSi) or upper
  (Co2FeSi, GGA) edge of the minority gap, so finite-T/disorder reduces polarization.
- Evidence: Balke 2006 (S0005) — Co2Mn1-xFexSi keeps L21 order for all x, moment follows Slater–Pauling
  5→6 µB, "best candidate ≈ 50 % Fe" for stable half-metallicity. Toyama 2025 (S0006) — composition-spread
  Co75-xMnxSi25 films, HAXPES shows smallest E_F intensity (clearest gap) at slightly Mn-rich x ≈ 27 at.%.
- Gap: quantitative bulk transport polarization P_sigma and residual resistivity versus substitution / off-
  stoichiometry are rarely computed together with Tc in one consistent CPA framework.
- Implication: KKR-CPA can place E_F versus the gap by electron count (CPA on Y or Z site) and compute
  P_DOS, P_sigma (Kubo–Greenwood), rho and mean-field Tc simultaneously. A calibration point on
  Co2(Mn,Fe)Si is informative before exploring less-known compositions.

## T2. Low-damping Heusler layers for CPP-GMR / STT devices
- Evidence: Barwal, Suto, Sakuraba 2025 (S0002) — Co2FeGa0.5Ge0.5 (CFGG) lowers STT critical current in
  CPP-GMR via low damping and enhanced spin-scattering asymmetry; CoFe/CFGG bilayers best.
- Gap: bulk spin-scattering asymmetry (≈ sigma_up/sigma_down) as function of Z-site mixing is not
  systematically mapped. AkaiKKR cnd gives sigma_up/sigma_down in CPA (no damping).
- Implication: P_sigma and rho are directly relevant proxies for CPP-GMR bulk asymmetry; damping is NOT
  calculable here and must be labelled unverified.

## T3. Disorder as the main destroyer of predicted half-metallicity in quaternary Heuslers
- Evidence: Bainsla 2014 (S0004) CoFeMnGe: L21 with considerable DO3 disorder, PCAR P = 0.70 ± 0.1,
  Tc ≈ 711 K. Gupta et al. 2024/2026 (S0003) FeRuCrSi: random Fe/Ru disorder squanders predicted 100 %
  polarization; Fe carries the moment contrary to theory. Kundu 2017 (S0001): ordered-cell VASP predicts
  many LiMgPdSn-type half-metals (CoRhMnSi Tc 1012 K mean-field) but treats disorder minimally.
- Conflict/negative: ordered-structure predictions frequently fail experimentally because of antisite disorder.
- Implication: CPA calculations that deliberately include plausible antisite/partial disorder are more
  useful to experimentalists than more ordered-cell half-metal predictions. Favour candidates whose
  predicted benefit survives realistic disorder; test antisite sensitivity as internal runs.

## T4. High-moment / high-Tc Co2-based compounds
- Evidence: Wurmehl 2005 (S0007) Co2FeSi 6 µB, Tc 1100 K, a = 5.64 Å (search record of companion PRB);
  Fecher 2006 (S0008) Tc of Co2-based Heuslers scales roughly linearly with moment (Slater–Pauling).
- Implication: raising valence electron count toward 29–30 e/f.u. raises moment and Tc but pushes E_F to
  the upper gap edge → trade-off between Tc and P. This trade-off is a central axis for the campaign.

## Whether AkaiKKR/CPA can evaluate the trend
- Yes: moments, DOS at E_F, P_DOS, P_sigma, rho (residual, CPA disorder only), J_ij and mean-field Tc.
- No: damping, MAE (without SOC), interface TMR, phase stability/convex hull; these stay inferred/unverified.
- Known method caveats: GGA underestimates the gap placement of Co2FeSi (correlation effects, S0005);
  mean-field Tc overestimates experimental Tc typically; CPA residual rho neglects phonons/magnons.

## Initial search strategy (subordinate to the spec; revised after each result)
1. Calibrate on one well-documented multi-component L21 alloy (T1/T4) to learn how PBE+CPA here places
   E_F, and how P_sigma/Tc compare with experiment.
2. Then use the calibration to move into less-explored compositions/disorder states (T3), e.g. off-
   stoichiometric Mn-rich Co–Mn–(Fe)–Si, Z-site mixed Co2Fe(Z,Z'), quaternary LiMgPdSn-type with
   realistic antisite CPA, and non-Heusler high-moment bcc/B2 alloys for soft-magnet applications.
