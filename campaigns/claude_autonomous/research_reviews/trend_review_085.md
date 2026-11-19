# trend_review_085 - Objective change: leave the low-moment Cr-host line and calibrate the high-moment low-rho front against device-standard CoFe electrodes (2026-10-08 UTC)

Trigger (Section 6.1): target-objective change after T96-T98 closed the low-Ms objective in Cr-based Heuslers (229-231); the next decision returns to the high-moment, low-rho front (B2 Co-Fe(Cu,Zn)) and its comparison with prior-art electrodes.

## 1. Re-checked campaign state (unchanged numbers, new question)
- Low-rho high-P front: B2 180 Co50Fe45Cu5 (P_sigma 0.9905, rho 3.86, Tc 1760 K), 185 Cu/Zn (0.9964, 4.83), 184 Zn (0.9953, 5.81); A2 144 Co50Fe45Ni5 (0.919, 3.80); A1 143 Co65Ni12Fe23 (0.78, 3.81), 148 Ni75Fe20Co5 (0.884, 4.26), 026 Co80Fe15Al5 (0.62, 8.25).
- Gap: no same-method value for the industry-standard fcc Co90Fe10 electrode, so the final report cannot quantify how the B2 candidates compare with the electrode they would replace, nor whether Kubo P_sigma discriminates fcc vs bcc CoFe as CPP-GMR experiments do.

## 2. External evidence
- S0331 Ahn, Shin, Loloee, Bass, Pratt 2010 (JAP 108, 023908; Crossref abstract): CoFe alloy/Cu multilayers give bulk scattering asymmetry about 0.88 and l_sf about 10 nm; interface gamma about 0.6 (search summary names Co50Fe50 and Co70Fe30). Supports the high bulk spin asymmetry of bcc CoFe that the campaign reproduces (B2/A2 P_sigma 0.92-0.99).
- S0233 Shiokawa 2015 (registry): bulk beta of Co1-xFex peaks near x = 0.5.
- S0332 Kim et al. 2010 (IEEE TMag 46, 1374; Crossref metadata): CPP parameters of Co90Fe10/Cu interfaces; U0186 (summary): gamma 0.8.
- Recent device need re-checked: S0106/S0002 (2025) - CPP-GMR STT devices seek larger bulk spin-scattering asymmetry and low damping; CoFe remains the reference layer material.
- Gap/conflict: the Bass 2016 critical review (arXiv 1511.07387) tabulates beta for many alloys, but the table was not readable here; no verified bulk beta for fcc Co90Fe10 (coverage gap).

## 3. Problem -> evidence -> gap -> implication
Problem: rank campaign electrodes against device-standard CoFe. Evidence: bcc CoFe beta 0.88 (S0331), peak near Co50Fe50 (S0233). Gap: method behaviour for fcc Co-rich CoFe unknown. Implication: compute A1 Co90Fe10 as a benchmark with a one-material stopping condition; P_sigma <= 0.85 confirms that the method ranks fcc Co-rich CoFe below bcc CoFe (consistent with S0233), P_sigma >= 0.90 would call the B2 advantage into question.

## 4. Coverage
Searches Q756-Q762 (WebSearch, Crossref, KIST repository - certificate failures). New sources S0331, S0332. Unverified U0186. Re-used S0233, S0279, S0106, S0002.

## Addendum (2026-10-08T03:28:10 UTC, after material 232) - T99: method reproduces the bcc > fcc CoFe spin-asymmetry trend
- 232 A1 Co90Fe10 at 6.69 (vertex 6.702): M 1.74, P_sigma 0.449 (sigma_up 9.36, sigma_dn 3.56), rho 3.37, Tc_tc 1494 K. Far below B2 180/185 (0.990-0.996) and A2 144 (0.919) at equal rho; fcc P_sigma rises with Fe content (143: 0.78 at 23% Fe). Supported; B2 Co-Fe(Cu,Zn) gain over the standard electrode is meaningful in-method. Benchmark closed.

## Addendum (2026-10-08T03:31:35 UTC, before material 233) - minority-scattering solutes in the fcc Co-rich electrode
- Re-checked after T99: fcc Co90Fe10 P_sigma 0.45 is set by weak minority scattering (sigma_dn 3.56 a.u.); the campaign fcc trend (232 -> 026 -> 143) shows P_sigma rising with Fe content. Open question: can a dilute solute with strong minority-channel scattering and a parallel moment (Mn) raise fcc P_sigma without the Fe-rich bcc transition?
- New evidence: S0333 Peterson & Idzerda (arXiv 2412.02812, 2024/2025): Co-rich bct CoMn films reach 2.52 muB/atom, above the Fe-Co Slater-Pauling maximum, contrasting with bulk fcc Co-Mn (Mn coupling controversial; U0187 summary: XMCD shows parallel Mn in dilute Mn:Co films versus antiparallel from bulk neutron data). S0334 Chimata et al. (PRB 95, 214417, 2017): first-principles exchange and damping in Co-rich CoMn. Conflict recorded: bulk antiparallel vs film parallel Mn.
- Implication: compute A1 Co85Fe10Mn5; a parallel Mn with P_sigma rising above 0.6 would identify a solute route for fcc electrodes; antiparallel Mn or P_sigma <= 0.45 would close it.

## Addendum (2026-10-08T03:44:07 UTC, after material 233) - T100: Mn is a majority-channel scatterer in fcc Co(Fe)
- 233 A1 Co85Fe10Mn5 at 6.70 (vertex 6.719): Mn +2.63 muB parallel (exchange field +7 meV, marginal), majority DOS at E_F 1.74 -> 2.59, sigma_up 9.36 -> 3.68, sigma_dn 3.56 -> 2.43 a.u., P_sigma 0.204, rho 7.11, Tc 1365 K. Not supported. fcc Co-rich electrodes improve only with late-3d solutes (143) and stay far below B2 Co-Fe(Cu,Zn); leave the fcc class.
