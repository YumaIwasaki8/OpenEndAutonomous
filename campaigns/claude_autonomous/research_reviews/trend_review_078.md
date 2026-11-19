# trend_review_078: Family and application change to B2 Co-Ni-(Al,Ga) ferromagnetic shape-memory alloys (magnetic actuation near room temperature), plus the 10-material refresh (2026-10-07 UTC)

**Trigger (Section 6.1):** the high-entropy B2 Mn thread (trend_review_077, materials 217-220) closed with T84-T87. This review is both a family change and the 10-material refresh. The previous full refreshes were trend_review_075 (at 212) and trend_review_077 (at 217); materials 211-220 are summarized below.

## 1. Re-check of the campaign map (211-220)
- **fcc HEAs (207-211):** FM-reference Tc overestimates weak Cr/Mn fcc magnets by about 300 K (T76).
- **Invar (212-214):** the FM/NM proxy is unreliable (T79).
- **Co2(Mn,Fe)Si off-stoichiometry (215-216):** Mn_Co dominates rho, and the Mn_Si/Si deficiency limits Tc (T82/T83).
- **High-entropy B2 Mn alloys (217-220):** Tc ratio about 1.15 vs experiment (T84); Cu is inert (T85). Mn stability is set by the Co:Mn shell ratio (T86) and by Al content (T87).
- **Unchanged:** the spintronic Pareto front is B2 Co50Fe45Cu5-type (180/185, P_sigma >= 0.99, rho about 4, Tc about 1760 K) and L21 Co2(Fe/Mn)Si (133, 170, 171, 196). The materials 211-220 did not move it.
- **Coverage gap:** an inventory of 220 material keys shows no Co-Ni-(Al,Ga) system without Fe/Mn. It also shows no magnetic-actuation (ferromagnetic shape-memory) application in the B2 family. Ni-Mn-(Ga,In) Heuslers were covered at 104-106 and 126-128.

## 2. New family: B2 Co-Ni-Al / Co-Ni-Ga ferromagnetic shape-memory alloys
- **Problem.** Ferromagnetic shape-memory alloys (FSMAs) need an austenite (B2) Tc above the martensite start temperature near room temperature, together with ductility. Ni-Mn-Ga is brittle. Co-Ni-Al/Ga B2 alloys are ductile once some gamma phase is present.
- **Evidence (verified):**
  - S0313 (Oikawa et al., APL 79, 3290, 2001; Crossref abstract): Ni-(30-45)Co-(27-32)Al alloys are ferromagnetic B2 beta phases. They show a paramagnetic/ferromagnetic transition and a thermoelastic beta -> beta'(L10) martensitic transformation.
  - S0314 (Oikawa et al., Mater. Trans. 42, 2472, 2001; J-STAGE abstract): Co-(15-30)Ni-30Ga and Co-(30-40)Ni-30Al show both transitions, and beta+gamma two-phase alloys are ductile.
  - S0315 (Morito et al., APL 81, 1657, 2002; Crossref abstract): magnetocrystalline anisotropy measured on single-crystal Co37Ni34Al29.
- **Evidence (unverified summaries):**
  - U0172: Tc and Ms in the beta phase can be controlled independently within 120-420 K.
  - U0173: Tc increases with Co and decreases with Al, while Ms (martensite start) decreases with Co and Al.
- **Recent context (24 months).** Co-Ni-Ga high-temperature superelasticity by directed energy deposition (2020, outside the window), and Co-Ni-Ga nanoparticles (arXiv 2505.15292, 2025, summary only). Recent primary coverage is thin, and that is stated as a limitation.
- **Gap.**
  - No element-resolved first-principles explanation was found for why Co raises Tc.
  - It is unknown whether the B-site (antisite) TMs carry the moment, as found for Al-coordinated sites in 217-220.
- **Can CPA evaluate it?** Yes for B2 austenite M, Tc and exchange with antisite TMs. The martensitic transformation and anisotropy cannot be computed.

## 3. Implications for the next calculations
1. Benchmark a well-characterized FSMA composition, Co37Ni34Al29 (S0315), in B2 CPA with the excess TM as antisites on the Al sublattice. The test is whether a weak itinerant magnet near the FM/PM boundary is reproduced, given T76's +300 K overestimate for weak fcc magnets vs T84's +15% for B2 Fe-Co backbones.
2. Then run a same-method Co/Ni or Al/Ga difference to quantify the Tc lever.

## 4. Limitations
- Quantitative Tc/Ms values are unverified (summaries).
- The CPA random antisite distribution is assumed.
- Weak magnets are sensitive to the FM reference (T76).

## 5. Coverage
- **Searches:** Q708-Q714.
- **New sources:** S0313-S0315.
- **Unverified:** U0172-U0173.
- **Older foundations:** S0306/S0309 (B2 class calibration).

## Addendum (2026-10-07T08:29:32 UTC, after material 221) - T88: Co antisites carry the B2 Co-Ni-Al ferromagnetism
- 221 B2 Co37Ni34Al29: fit 5.382 (extension needed), M 0.467, Tc_tc 397 K (inside reported 120-420 K window), Co_B 1.80 vs Co_A 0.83 muB, J Co(A)-Co(B) 13.8 meV, Ni inert; rho 28.5, P_sigma 0.65. Supported. Tc tuning = Co antisite population.

## Addendum (2026-10-07T09:04:37 UTC, after material 222) - T89: J_CoCo transfers Al->Ga; FSMA Tc overestimated about 1.8x
- 222 B2 Co50Ni20Ga30: fit 5.442 (extension), M 0.659, Tc_tc 537 K vs verified beta-phase about 300 K (S0316; ratio 1.79), J Co(A)-Co(B) 14.3 meV (221: 13.8), Co_B 1.84 / Co_A 1.02; rho 22.6, P_sigma 0.78. Frozen criteria met; preferred mechanism (Ga weakens J) refuted.
- Family calibrated with two points; leave unless a verified Tc series becomes available.
