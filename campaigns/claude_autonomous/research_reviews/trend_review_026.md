# trend_review_026 - family change: HEA soft magnets closed (T23) -> disorder-tolerant Co2(Cr,Fe)Al electrodes (T24) (2026-10-01)

Trigger (Section 6.1): change of alloy family and target application (soft magnet -> MTJ/CPP-GMR electrode) after
the HEA calibration 091-093 closed under its frozen stopping rule. Re-checked: trend_review_024 electrode section
(T1-T5: Co2(Mn,Fe)(Si,Al,Ge) L21 and NiMnSb-based C1b; Pareto set 010, 075, 061/062), local electrode results
001-010, 042-047, 057, 061-065, 074-076, 085-086. New sources: S0118 (Miura 2004, PRB, KKR-CPA of Co2(Cr1-xFex)Al),
S0119 (Inomata 2006, J Phys D, Co2(Cr,Fe)Al films and TMR).

## T23 closure (091-093)
FeCoNi(AlSi)x: fcc x = 0.2 Ms reproduced within the thermal correction (091, M 1.30, rho 23); bcc x = 0.8 random A2
overestimates Ms by 77% (092, M 0.815, rho 57); B2 Fe,Co | Ni,Al,Si order is favoured by about -0.2 eV/atom and
quenches M to 0.22 muB/atom with Tc about 80 K (093). The experiment (0.46 T) lies between the random and fully
ordered limits, so the real alloy is partially ordered or decomposed. No HEA state is on the M-rho frontier.
Method-map addition: random A2 CPA is unreliable for sp-rich (>= 25% Al/Si) Fe-Co-Ni alloys, where B2 order dominates.

## Electrode trends re-checked (unchanged)
- Co2(Mn,Fe)Si-type L21 electrodes: half-metallic P_sigma >= 0.999 with Tc 900-1000 K (009, 010); Fe-rich
  Co2Fe-type hosts are biased by PBE gap placement (064, 076, 085).
- NiMnSb-based C1b: P_sigma 0.9999 with Tc up to 1249 K under Si substitution (047), but phase stability of
  Si-rich NiMnSb is unverified.
- Gap in the campaign: every Co2YZ electrode so far was modelled with ordered L21 (or small antisite CPA), while
  device films are often B2 or A2 disordered.

## New trend T24: disorder-tolerant Heusler electrodes (B2 Y/Z disorder)
- Research problem: MTJ/CPP-GMR electrodes are deposited at low temperature and are often B2 (Y/Z-disordered) or A2
  rather than L21; the electrode's spin polarization in the B2 state controls device MR.
- Evidence: S0119 (Inomata 2006, abstract): Co2(Cr1-xFex)Al films are A2 or B2 depending on heat treatment and
  substrate, with L21 only on heated substrates; max TMR 52% at RT and 83% at 5 K for Co2(Cr0.4Fe0.6)Al with
  Al-oxide barriers. S0118 (Miura 2004, abstract, KKR-CPA): Cr-Al disorder barely reduces the polarization of
  Co2CrAl while Co-Cr disorder reduces it strongly; polarization falls with Fe content in both L21 and B2.
- Unresolved gap: S0118 reports DOS polarization only; the transport polarization P_sigma, residual rho and Tc of
  B2-disordered Co2(Cr,Fe)Al have not been calculated within the searched scope, and the campaign has no B2-
  disordered Co2YZ electrode result to compare with the L21 set.
- Method capability: CPA treats Y/Z (B2) disorder exactly at the single-site level and gives P_DOS, P_sigma, rho, Tc;
  interface TMR, barrier matching and finite-temperature depolarization are outside the method. PBE may misplace
  E_F in the gap (known bias for Co2Fe-type hosts).
- Implication: calculate B2 Co2(Cr0.6Fe0.4)Al (A = Co; B = Cr0.3Fe0.2Al0.5) as a disorder-tolerance test against
  the S0118 qualitative result and the L21 Co2(Mn,Fe)Si set; stay in T24 only if P_sigma >= 0.95 survives B2 disorder.
- Coverage limitation: no primary Co2(Cr,Fe)Al source from the last 24 months was verified (a 2024 Co2FeAl/WSe2 MTJ
  hit is a different composition; a 2022 arXiv Co2CrAl film report was not opened).
