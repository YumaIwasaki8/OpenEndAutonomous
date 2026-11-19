# Web and Local Evidence Review 001 (Phase A)

Campaign: AKKR_WEB300_20261008 | Specification: AkaiKKR_AI_agent_v4_4_web_300_materials.md (v4.4, sha256 237c6498...9211)
Research policy: `internet_research_policy=allowed_required`, `internet_research_performed=true`, `research_mode=web_and_local`
Review window: 2026-10-08T09:00:14Z – 09:08:13Z (UTC, session clock). **Evidence cutoff: 2026-10-08T09:08:13Z.**

## 1. Search strategy

- **Services used:** a general web search tool (US index) for discovery; a URL fetch tool to read source pages (arXiv abstract pages, ar5iv full-text HTML, the official AkaiKKR documentation on academeia.github.io, and Wikipedia).
- **First pass (broad):** one query per alloy family. The families were Co2-based half-metallic Heuslers, Co2(Mn,Fe)Si CPA, Co2Mn(Ga,Ge), Slater–Pauling rules, Fe–Co(–V) soft magnets, FeCoNi/HEA KKR-CPA, Mn2CoAl SGS, NiMnSb, Fe3−xMnxSi, Kubo–Greenwood CPA resistivity, and Co2(Cr,Fe)Al.
- **Second pass (targeted):** lattice parameters (Co2FeSi, Co2YZ tables, Fe2MnSi/Fe2MnAl, Ni3Fe), quaternary CoFeMnSi, Co2Mn(Al,Si), Ni2MnZ with Co, FeCo with Pt, and the Graf–Parkin–Felser review.
- **Verification:** every claim used was checked against the fetched source page, either its abstract or the full text where ar5iv HTML was available. Search snippets were used only to find leads. The exact queries, result counts and outcomes are in `research_log_at_freeze.csv`.
- **Inclusion:** primary research, official documentation, and a secondary table for elemental lattice constants. **Exclusion:** vendor pages, patents and conference abstracts, which were seen only as snippets. These are not registered as verified.
- **Local evidence:** the specification, eight `template_*.in` files and `parse_akaikkr.R`. These were used for method, geometry and parser conventions only. There are no local literature files and no historical calculations.

## 2. Verified sources (24; see `source_registry_at_freeze.csv`)

| ID | Access | Claim relied upon |
|---|---|---|
| S001 | full text | AkaiKKR input conventions: a in bohr; atmicx is Cartesian in units of a; record init/2nd; outtyp update/quit; field in Ry |
| S002 | full text | j/tc modes; J_ij distances in units of a; finite-range j and reciprocal-space tc give different Tc (Fe example 1749 vs 1421 K) |
| S003 | abstract | Full-Heusler half-metals obey M_t = Z_t − 24; minority gap comes from Co(Fe)-site states |
| S004 | abstract | Co2Mn1−xFexSi is L21 for all x; Slater–Pauling magnetization; best half-metal near 50% Fe; on-site correlation needed |
| S005 | abstract | Mn2CoAl: SGS, 2 μB, Tc 720 K |
| S006 | full text | Fe3−xMnxSi KKR-CPA, with Mn on the B site. P(EF) goes from −0.3 to +1 for x > 0.75. a = 5.653 Å. Calculated (experimental) Tc: 730 (803), 320 (450), 160 (200) K |
| S007 | abstract | Co2[Cr,Mn][Al,Si] CPA: half-metallic with Slater–Pauling moments; EF near mid-gap for Si/Cr-rich members; gap ≈ 0.6 eV |
| S008 | abstract | Index only; no claim relied on |
| S009 | abstract | C1b: M_t = Z_t − 18. TM substitution keeps half-metallicity; sp substitution gives a near-rigid shift and loses it |
| S010 | abstract | Co2CrxFe1−xAl films: Tc up to 630 K; 37% RT TMR |
| S011 | abstract | fcc FeNi KKR moments; mean-field Tc compared with MC and DSF |
| S012 | secondary table | Elemental lattice constants (Fe, Cu, V, Mo, W, Pd, Pt, Al) |
| S013 | abstract | Co2FeSi: 6 μB, Tc 1100 K |
| S014 | abstract | CoFeMnSi: LiMgPdSn-type, 3.7 μB/f.u., Tc 620 K, PCAR P = 0.64 |
| S015 | abstract | Ni80Fe20 + Cu/Mo KKR-CPA: compositions where K and λ are near zero |
| S016 | abstract | Co2FeZ: Slater–Pauling magnetization; resistivity T-dependence |
| S017 | abstract | Co2MnSi is half-metallic (gap ≈ 0.6 eV); Co2MnAl/Ge/Sn are not; Co2MnGa is governed by antisites |
| S018 | abstract | CPA Fe–Co: minority-channel disorder reduces MAE relative to VCA |
| S019 | abstract | Inverse-Heusler SGS are ferrimagnetic; intersublattice exchange sets Tc |
| S020 | abstract | Al drives fcc → bcc in CoCrFeMn–Al |
| S021 | abstract | Co2MnSi: impurities on the Co site create gap states; on the Mn site half-metallicity is kept |
| S022 | abstract | Mn2-based cubic Heuslers have antiparallel Mn moments |
| S023 | abstract | Co2FeSi PCAR P ≈ 40–60% |
| S024 | full text | Mn2CoAl a = 5.798 Å, XA, 2 μB, Tc 720 K |

**Inaccessible or unverified leads** (not registered as verified):
- STAM 2008 Co2FeAl0.5Si0.5 review (HTTP 403)
- PRMaterials 3, 014411 NiCoMn CPA (PDF unreadable)
- Kudrnovský SDR abstract (PDF unreadable)
- MDPI Materials 12, 710 Fe2MnSi/Fe2MnAl (403)
- PMC6427256 (bot check)
- VSB repository (429)
- Graf/Parkin/Felser lattice table (not located)
- Hiperco composition and Bs, the FeCo Slater–Pauling maximum near 30% Co, Ni3Fe L12 ordering temperature, the CoCrFeNi Tc of about 100 K, and Co-on-Ni Tc enhancement in Ni2MnGa: all seen only as search snippets.

## 3. Family-level synthesis

1. **Co2YZ L21 half-metals (F01–F10, F28).**
   - The verified Slater–Pauling rule (S003) and CPA quinternary results (S007) motivate composition series that move EF through the minority gap.
   - S017 separates Co2MnSi (half-metallic) from Co2MnAl/Ge/Sn (not half-metallic). S004 and S013 give the Co2(Mn,Fe)Si anchors.
   - Risks: plain GGA may misplace EF (S004 needs correlation); measured P is much lower than predicted (S023, PCAR 40–60%); Co-site defects create gap states (S021).
2. **Disorder contrasts (F11, F12).** B2 and A2 models of the same compositions. No verified quantitative CPA comparator was found, so these proposals are theory-driven.
3. **Fe3-based D03 (F13–F16).** S006 is a direct KKR-CPA benchmark for Fe3−xMnxSi; it shows the P(EF) sign change and the Tc trend, and that calculation underestimates Tc. The Al, Co and Cr variants are theory-driven extensions.
4. **Inverse XA (F17).** S005, S019, S022 and S024 support Mn2CoAl ferrimagnetism, SGS behaviour and a lattice of 5.798 Å. A collinear zero-field start may not reach the ferrimagnetic state; this is a recorded risk.
5. **Y-type quaternaries (F18).** S014 is the verified CoFeMnSi anchor. The "Zt = 26/28 SGS" rule was seen only as a lead.
6. **C1b half-Heuslers (F19).** S009 supports the TM-substitution vs sp-substitution hypothesis directly. The NiMnSb lattice constant of 5.92 Å is not verified and is used only as a calibration assumption.
7. **A2/B2 Fe–Co soft magnets (F20, F21, F25–F27).** Only method-level evidence is available (S012 lattices, S018 CPA disorder effects, S020 Al-driven bcc). The Slater–Pauling maximum and Hiperco data are unverified leads, so these proposals are labeled limited or theory-only.
8. **fcc FeCoNi HEAs, invar and permalloys (F22) and L12 (F23).** S011, S015 and S020 give method and trend context. Permalloy anisotropy and magnetostriction (S015) are not computed here.
9. **Ni2MnZ (F24).** Theory-only in this review: Co-on-Ni Tc enhancement is an unverified lead, and martensite is not modeled.

## 4. Modeling limitations recorded for all proposals

- The lattice is a Vegard-like estimate, unrelaxed, ±2%. Calibration: Mn2CoAl (S024) and Fe3Si (S006) are reproduced within about 1%. Elemental volumes come from S012 or are labeled assumptions.
- Collinear, scalar-relativistic, PBE, single-site CPA. No short-range order, SOC, relaxation, or anisotropy.
- Mean-field Tc overestimates experiment (S002, S006, S011). Tc values are used for ranking within the campaign only.
- Synthesis, phase stability and device performance are not computed.

## 5. Novelty

No exact-composition novelty searches were performed. Entries whose composition or family appears in an inspected source are labeled `known_prior_art`; all others are `not_assessed`. No claim of worldwide novelty is made.
