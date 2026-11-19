# trend_review_009 — ten-material refresh after iterations 021-030 (2026-09-28)

Scope: materials 021-030 (FeCo+Si+Cr B2 soft magnet 021; permalloy family 022-025; fcc Co-Fe-Al 026; bcc/B2 Fe-Co-(Al,Si)
027-030 for CPP-GMR layers). Earlier reviews re-checked: trend_review_006 (permalloy; closed, unchanged), trend_review_007
(CPP-GMR device need; still valid, re-searched by the refresh queries logged as Q092-Q093 with iteration 031), trend_review_008 (order-controlled minority transport; extended here).
New sources checked in this refresh: S0045 (2025), S0046 (2025); registered at iteration 031.

## Part A. Campaign evidence consolidated (calculated, 0 K KKR-CPA)
| id | material | P_sigma | rho (uOhm cm) | Tc_tc (K) | M (muB/at) |
|---|---|---|---|---|---|
| 026 | Co0.80Fe0.15Al0.05 A1 | 0.62 | 8.2 | 1342 | 1.63 |
| 027 | Fe0.50Co0.45Al0.05 A2 | 0.86 | 10.3 | 1683 | 2.07 |
| 028 | Fe0.50Co0.45Al0.05 B2 (Co|Fe,Al) | 0.99 | 9.8-10.1 | 1748 | 2.10 |
| 029 | Fe0.50Co0.45Si0.05 B2 (Co|Fe,Si) | 0.97 | 20.6 | 1715 | 2.12 |
| 030 | Fe0.45Co0.45Si0.10 B2 (Co|Fe,Si) | 0.98 | 31.5 | 1552 | 1.92 |
Rules now supported by several calculations:
R1 (host structure): fcc Co-rich hosts leave the minority channel conductive (026); bcc Fe-Co blocks it (027).
R2 (order): B2 Co|Fe order closes the minority channel further (027 -> 028), and Co/Fe antisites reopen it (028 run_003).
R3 (sp lever): under fixed order, the A-site sp atom sets majority scattering and rho (Al < Si, ~x2; rho grows with Si
content 0/10/20% A-site) with little P_sigma penalty; cost: ~0.2 muB/atom and ~160 K Tc per +5% Si overall.
R4 (soft-magnet side, 011-025): majority-channel d blockers (V, Cr, Mo) give high rho but destroy asymmetry - the opposite
design; this separates the two applications cleanly.

## Part B. External trends (problem -> evidence -> gap -> implication)
T8 (CPP-GMR layers, re-checked): problem - read heads need ferromagnets with large bulk asymmetry and high rho; evidence -
S0041 (2024) CoFe/CFGG bilayers 22.7% MR, CoFe 18 vs CFGG 139 uOhm cm; S0002 (2025) CFGG lowers STT critical current via
spin-scattering asymmetry; snippet (unverified) Co2Fe(Al0.5Si0.5) spin valves with bulk asymmetry ~0.77 at 14 K. Gap: an
intermediate-rho, high-asymmetry, easily ordered alloy between CoFe and full Heuslers. Implication: the dilute B2 Co|Fe,Si
alloys (029/030) address this gap at the bulk-screen level.
T9 (order vs polarization, extended): evidence - S0046 (Pathak et al., PRB 112, 064207, 2025): in B2-disordered Co2MnAl-type
alloys the spin polarization varies from ~71% to ~90% depending on the specific atomic configuration of the B2 disorder, and
resistivity is dominated by electron-electron and magnon scattering at finite temperature; S0043 (2026) B2-type partial
disorder in Fe-Co-Al; S0044 (2023) B2 order observed in Fe-Co with 27-49 mass% Co. Gap: which B2 configuration forms in
dilute Fe-Co-Si and whether D03/L21-type order appears near 10% Si. Implication: the order model is the main uncertainty of
028-030; a Heusler-type (L21/D03) configuration at higher Si is the relevant structural test.
T10 (finite temperature, new): evidence - S0045 (Yamashita et al., arXiv 2512.18270, Dec 2025): DLM-CPA with Kubo transport
for Mn2VZ Heuslers shows that spin fluctuations degrade DOS half-metallicity at elevated temperature while conductivity spin
polarization can even improve because of competing spin-disorder scattering - i.e. DOS and transport polarization respond
differently to temperature. Conflict/caution: our 0 K P_sigma cannot be assumed to survive at RT; the direction of change is
material-specific. Implication: a finite-temperature (DLM) check is a candidate internal validation for the best B2 point
if the toolchain supports it; otherwise state the limitation.

## Part C. Negative/conflicting findings retained
- 020 vs 019: B2 order raised rho in Fe-rich FeCo+Cr/Si, unlike 027 -> 028 (order effects are additive-specific).
- 030's rho margin over its target (5%) is comparable to the known mesh uncertainty (~3%).
- Tc and moment decrease with Si (030), so the Si lever is not free.

## Recent-coverage statement
Verified within 24 months: S0041 (2024), S0002 (2025), S0043 (2026), S0045 (2025), S0046 (2025). Older foundations: S0042
(2009), S0044 (2023). Unverified leads: U0031-U0036.

## Implication for the next calculations
(1) Test the Heusler-type ordered configuration at higher Si (L21/D03-type prototype) to see whether rho keeps rising while
P_sigma stays ~1; (2) test a heavier sp atom (Ge) at 20% A-site to decouple rho from moment loss; (3) consider exploring a
different application or family within the next ten materials to avoid over-exploitation once the B2 family saturates.
