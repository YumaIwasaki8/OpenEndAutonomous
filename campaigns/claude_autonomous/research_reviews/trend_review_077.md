# trend_review_077: Family change to high-entropy B2 Heusler-type alloys (multi-element sublattices), benchmarked on (MnFeCoNiCu)75Al25 (2026-10-07 UTC)

**Trigger (Section 6.1):** a family change. The off-stoichiometric Co2(Mn,Fe)Si sub-thread (076; 215-216) closed with T82/T83, and stoichiometric Fe-doped 196 remains the bulk Pareto point. The ordered-Heusler Pareto set has been mapped extensively (about 70 L21, 56 B2, 14 C1b, 13 XA, 7 Y materials). Remaining coverage gaps are mainly in multi-element ("high-entropy") sublattices, which CPA treats natively.

## 1. What was re-checked and what is new
- **Family coverage (re-checked).** Y-type quaternaries are covered; antiperovskite nitrides (122, 129) and D022 (066, 067) were closed as method-limited; Fe2VAl thermoelectrics (081-083) and NiMnSb variants are mapped. Unchanged.
- **New anchor.** S0306 (Cakir, Acet & Farle 2023, High Entropy Alloys & Materials 1, 266; Crossref abstract).
  - (MnFeCoNiCu)75Al25 takes a B2-ordered structure.
  - It is ferromagnetic with Heusler-like behavior and Tc about 525 K, mimicking the metastable Co3Al.
  - Search summary (U0166): average moment 0.8 muB/atom (81.5 A m2/kg), essentially zero coercivity; the HEA part has e/a 9.0, and the alloy e/a 7.5.
- **Recent context (summary only).** High-entropy half-Heusler thermoelectrics (2024) and high-entropy Heusler intermetallics (2023) show the strategy is active, but no first-principles B2-CPA transport/exchange analysis of (MnFeCoNiCu)Al was found.
- **Campaign mechanism rules that transfer.**
  - Mn-Mn AF frustration and possible metastable parallel Mn in an FM reference (T78).
  - FM-reference mean-field Tc overestimates weak magnets by about 300 K (T76).
  - Cu strengthens Fe/Co exchange by band filling (T75, T81).

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Soft-magnetic, chemically complex B2 alloys with a tunable Tc and zero coercivity.
- **Evidence.** The experimental high-entropy B2 alloy is ferromagnetic at 525 K with 0.8 muB/atom.
- **Gap.**
  - Which elements carry and couple the moments in a B2 lattice where Al occupies one sublattice?
  - Does the FM-CPA reference reproduce the moment and Tc scale for this new class?
- **Implication.**
  1. Benchmark (MnFeCoNiCu)75Al25 in B2 CPA (A = TM, B = TM0.5Al0.5).
  2. Then use same-method differences to design compositions with higher M/Tc (e.g. Mn-free or Co/Fe-enriched) for soft-magnet or spintronic use.

## 3. Limitations
- Site distribution of the TMs between sublattices is unknown; a random equal distribution is assumed.
- Experimental values beyond the abstract are from a search summary.
- Mn frustration may produce an unstable FM reference.

## 4. Coverage
- **Searches:** Q690-Q692.
- **New source:** S0306 (2023).
- **Reused sources:** S0117 (Al-rich HEA magnetism, 2022), S0025.
- **Unverified:** U0166.
- **Recent (24 months):** summaries only (2024 high-entropy half-Heusler thermoelectrics). Coverage is narrow and stated as such.

## Addendum (2026-10-07 UTC, after material 217) - T84: high-entropy B2 class is well calibrated
- 217 B2 (MnFeCoNiCu)75Al25: M 0.939 (exp 0.8), Tc_tc 608 K (exp about 525 K; +83 K), rho 47.9, P_sigma 0.58. Fe-Co backbone (J 14-27 meV); Mn-Mn -27 meV frustrates B-site Mn (field -8.3 meV); A-site Mn stable. Supported.
- Calibration far better than fcc Cr-HEAs (T76 +300 K). Next: Mn-free / Fe-Co-enriched design differences.

## Addendum (2026-10-07T06:42:12 UTC, after material 218) - T85: Cu is an inert diluent; B-site Mn frustration persists
- 218 B2 equiatomic CoFeMnNiAl: M 1.367 muB/atom (reported Ms 147.86 A m2/kg = 1.352, U0167 unverified; +1%), Tc_tc 832 K (+224 K vs 217), rho 48.4, P_sigma 0.57. A-site Mn field +11.6 meV, B-site Mn -8.2 meV (unchanged from 217). Co is the main FM partner of Mn (21.9/16.0 meV); Fe-Mn weak (1.5/4.8). Partially supported.
- New sources S0307 (Zuo 2017 Acta Mater), S0308 (Zuo 2021 Intermetallics), metadata level. Next: reduce Mn / enrich Co, or Mn-on-A occupancy.

## Addendum (2026-10-07T07:17:14 UTC, after material 219) - T86: Co:Mn shell ratio controls Mn stability
- 219 B2 Fe30Co40Mn15Al15: M 1.722 muB/atom (reported 1.53, U0169; +13%), Tc_tc 1244 K (reported 1081 K; ratio 1.15), rho 47.0 (measured 230; CPA chemical-disorder floor), P_sigma 0.73. Mn fields +38.8 meV on both sites (218: -8.2 on B). Pair J's unchanged from 218; the stabilization comes from the shell (Co:Mn 2.7:1 vs 1:1). Fe-Mn weak (2.8/4.2). Supported.
- Sources S0309 (Ye 2022 HEAM), S0310 (Gao 2023 JMST), metadata level. Next: Co:Mn boundary, Al reduction, comparison with 059/090.

## Addendum (2026-10-07T07:51:00 UTC, after material 220) - T87: Al content tunes the Mn couplings
- 220 B2 Fe35Co35Mn21Al9: M 1.958, Tc_tc 1276 K, rho 57.5, P_sigma 0.65; Mn fields A +2.5, B -2.7 meV (predicted +15 from 219 J's). Mn-Mn -27.2 -> -33.3 meV and Fe-Mn -> 0 as Al drops 15 -> 9%. Partially supported. The Mn-stability threshold depends jointly on Co:Mn and Al.
- Family mapped 217-220; 10-material refresh due next.
