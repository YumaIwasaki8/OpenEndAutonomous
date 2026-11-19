# trend_review_008 — mechanism change: chemical order (B2 Co|Fe,sp) as the control parameter for transport spin polarization in dilute Fe-Co-sp alloys (2026-09-28)

Trigger (Section 6.1): material_028 challenged the interpretation in trend_review_007. The T8 design rule there was
"keep the majority channel fast, scatter the minority channel with sp additives" in random alloys. Material_028 showed that
at fixed composition Fe0.50Co0.45Al0.05, B2 order (Co | Fe,Al) changes P_sigma from 0.86 (A2, 027) to 0.99 while rho stays
~10 uOhm cm; 10% Co/Fe antisite exchange gives 0.97 (run_003). The control variable is order, not additive content.
trend_review_007 (CPP-GMR device need, S0041/S0002) is re-checked and remains valid for the application requirements.

## T9. Order-controlled minority transport in Co-Fe-(Al,Si) B2/Heusler-type alloys
- Research problem: CPP-GMR layers and lateral spin-valve injectors need large bulk spin asymmetry; half-metallic Co2Fe(Al,Si)
  Heuslers provide it but have high processing/ordering demands (L21/B2 annealing at ~500 C, S0041 context; snippets for
  Co2Fe(Al0.5Si0.5) spin valves ordered by 500 C anneal - unverified).
- Evidence (verified): S0043 (Abegail et al., Nanoscale Adv. 2026): Fe2-xCo1+xAl nanoparticles form B2-type partially disordered
  structures; DFT spin polarization rises for Co-rich compositions (80% for Co2FeAl) and falls for Fe-rich ones through minority
  hybridization. S0042 (Kota 2009): disordered Fe50Co50 P_sigma 86% from Kubo-CPA (majority s conduction, minority s-d scattering).
- Leads (unverified): U0035 - in Co2FeSi, Fe-Co disorder destroys half-metallicity while Fe-Si (B2) disorder preserves it
  (J. Phys. Chem. Solids 2013, ScienceDirect snippet); U0036 - injected spin polarization of Co2FeSi reverses sign between L21 and
  Fe-Si-disordered B2 injectors (ETDEWEB snippet); U0034 - Co2FeAl film P ~53% insensitive to chemical order.
- Campaign evidence: 027 -> 028 -> 028/run_003: sigma_dn 0.297 (A2) -> 0.065 (10% Co/Fe antisites) -> 0.019 a.u. (B2), i.e.
  Co/Fe antisite disorder is what opens the minority channel - the same qualitative statement as lead U0035 for Co2FeSi, but in
  a dilute alloy far from Heusler stoichiometry.
- Unresolved gap: whether a stronger sp scatterer on the Fe sublattice (Si instead of Al; 011/012 showed Si scatters ~1.9x more
  per atom in random bcc FeCo) raises rho via the majority channel while the B2 minority blocking persists; and how far toward
  Co2Fe(Al,Si) stoichiometry the dilute-sp B2 alloys can go before the benefit saturates. CPA can compute these channel
  conductivities at 0 K; it cannot compute spin-flip/magnon scattering at RT, which will reduce a near-unity P_sigma.

## Conflicts / cautions
- 020 vs 019: in Fe-rich FeCo with Cr, B2 order raised rho; order effects are additive- and channel-specific.
- A near-zero minority conductivity (0.02 a.u.) is a fragile quantity: short-range order beyond single-site CPA, lattice
  relaxation and finite temperature may all reopen the minority channel.

## Recent-coverage statement
Verified within 24 months: S0043 (2026), S0041 (2024), S0002 (2025). Order-disorder transport leads U0034-U0036 unverified
(Nature login, ScienceDirect, OSTI 502).

## Implication for the next calculation
Test the A-site sp scatterer identity (Si vs Al) at fixed B2 order and Fe/Co content: this separates majority-channel rho
tuning from minority-channel order blocking.

## Sources (stable IDs)
S0041, S0002, S0042, S0043; leads U0033-U0036.
