# trend_review_002 — refresh at family change: Co2(Mn,Fe)Z L21 -> equiatomic quaternary (Y-type) Heuslers (2026-09-28)

Trigger: Section 6.1 (change of alloy/structural family after iteration 006). Written new; trend_review_001
remains the record for iterations 001-006.

## What was re-checked from trend_review_001 and what changed
- T1 (electron-count E_F placement): re-checked against local results. Confirmed and quantified by the campaign
  itself: 29.0 / 29.25 / 29.5 e/f.u. -> P_DOS 0.87 / 0.55 / 0.17 and mean-field Tc 851 / 991 / 1099 K
  (materials 004/005/001). Literature basis unchanged (S0005, S0006 2025, S0011).
- T3 (disorder destroys half-metallicity): refined. Local evidence: the resistivity and minority in-gap weight
  depend on the chemical contrast of the disordered species, not on disorder per se:
  Si/Ge (isovalent) rho 6.3 < Mn/Fe 8.6-9.0 < Al/Si 19 < Cr/Mn 42 < weakly polarized Mn_Co 68 uOhm cm.
  Literature: Mn_Co antisites keep the gap while Co_Mn destroy it (S0018, S0017); experiment on FeRuCrSi shows
  random Fe/Ru disorder squanders polarization (S0003, 2024/2026) - consistent with "which pair is disordered".
- T2 (device need, low damping CPP-GMR/STT): unchanged; S0016 (2021) CFMS/CFGG damping 1-4.5e-3; S0002 (2025).

## New trend T5. Equiatomic quaternary (LiMgPdSn, Y-type) Heuslers: SGS/half-metal claims vs disorder
- Problem: EQHAs (CoFeMnSi, CoFeMnGe, CoFeCrAl) are proposed as half-metals or spin-gapless semiconductors
  with fewer antisite channels than ternaries, but experiments systematically find partial DO3/B2 disorder.
- Evidence: CoFeMnSi - LiMgPdSn-type with some disorder, M = 3.7 muB/f.u. (Slater-Pauling 4), Tc ~620 K,
  PCAR P = 0.64 "robust against structural disorder", SGS transport signatures (S0019, Bainsla 2015).
  CoFeMnGe - L21/Y with considerable DO3 disorder, PCAR 0.70, Tc ~711 K (S0004). Ordered-cell predictions of
  many high-Tc quaternary half-metals exist (S0001) but disorder is rarely modelled. Search snippets (unverified):
  CoFeMnSi-electrode MgO MTJs reach 101% TMR at RT / 521% at 10 K with B2 + partial L21 order; theoretical
  claims that ~5-7% Co_Mn and 14% Mn_Co antisites reduce polarization of CoFeMnSi.
- Conflict: SGS character (near-zero majority gap) implies a low majority carrier density, which competes with
  the low-resistivity objective; PCAR (0.64) far below ideal.
- Gap: no CPA transport (P_sigma, rho) study separating the weak Co/Fe-swap channel from Mn/Co or Mn/Si
  swaps in CoFeMnSi was found in the documented search scope.
- Implication: AkaiKKR-CPA can test whether the campaign's "weak-contrast disorder is harmless" rule transfers
  to the Y-type structure (Co/Fe swap between 4c/4d), and how an SGS-like band structure affects rho and
  P_sigma. Tc can be benchmarked against the measured 620 K.

## Recent-coverage statement
Recent (<= 24 months) verified sources: S0002 (2025), S0003 (2024/2026), S0006 (2025), S0009 (2025).
No verified 2024-2026 primary paper specifically on CoFeMnSi disorder/transport was found; this is recorded as a
coverage gap, not as absence of work.

## Sources used (stable IDs)
S0001, S0002, S0003, S0004, S0006, S0016, S0017, S0018, S0019 (new: Bainsla 2015 PRB 91 104408).
