# trend_review_030 - ten-material refresh (100-109); T26 closed; T27 negative-polarization Mn2VZ opened (2026-10-03)

Trigger (Section 6.1): ten completed materials since trend_review_027 (100-109), plus closure of T26 and a change of
family/mechanism. Event-driven reviews 028 (T25 magnetocalorics) and 029 (T26 compensated half-metals) were written
inside the block. Re-checked against the block results and a fresh recent-literature probe (Q301-Q304, 2024-2026).

## Block results (0 K KKR-CPA, PBE, SRA)
| id | material | outcome | key numbers |
|---|---|---|---|
| 100 | Fe0.48Co0.48W0.04 B2 | partial | M 2.206 muB/atom, rho 56.7 (same as Mo, 090) |
| 101 | Mn2V(Al0.5Ga0.5) L21 | partial | P_sigma -0.84, rho 33.8, Tc 622 K, M 1.98 muB/f.u. |
| 102 | CoFeMnGe Y (benchmark) | inconsistent | Tc 424 K vs exp 711 K; tetrahedral Fe quenched |
| 103 | Co2(Mn0.3Fe0.7)Ge L21 | partial | P_sigma 0.991, Tc 1071 K, rho 8.7 (front point) |
| 104 | Ni2(Mn0.75Cu0.25)Ga L21 | supported | Tc_tc 253 K vs coupled transition about 308 K |
| 105 | Ni2MnGa L21 (benchmark) | supported | Tc_tc 368 K vs exp 376 K |
| 106 | Ni2Mn(Ga0.8Mn0.2) L21 | supported | antiparallel Mn(Z), M 3.29, Tc 319 K |
| 107 | Mn2Ru0.5Ga XA (vacancy CPA) | inconclusive | SCF not converged after 5 retries (vacancy component) |
| 108 | Mn2(Ru0.5Cr0.5)Ga XA | partial | compensated M -0.008; P_sigma 0.155, rho 121 |
| 109 | Cr2Mn(Sb0.75Bi0.25) L21 | partial | compensated M 0.09; P_sigma 0.68, rho 31.6 |

## Trend status after re-check
- **T21/T24 electrode front (unchanged):** 010 (0.9998, 959 K, 7.3) - 098 (0.995, 988 K, 9.3) - 103 (0.991, 1071 K, 8.7) -
  075 (0.988, 1120 K, 8.1). The Sakuraba review (S0145, 2026) re-confirms that room-temperature MR loss from disorder
  and finite-temperature effects is the main bottleneck. These are interface/finite-T questions that 0 K CPA cannot
  settle; no new front work is planned.
- **T25 magnetocaloric (closed at 106):** calibrated Tc map. Mean-field CPA Tc is accurate (2-20%) in robust-moment
  Ni2MnGa hosts; dilution slopes are about 1.7 times too steep; Z-site Mn needs a strong seed.
- **T26 compensated half-metals (closed at 109):** Nv = 24 compensation by CPA is reproducible (108, 109; also 052).
  The decisive lesson is that transport polarization survives sp-site disorder (052: 0.925; 109: 0.68 with E_F at a
  gap edge) but not TM-site disorder (051: 0.11; 108: 0.155). A 50% vacancy CPA component does not converge (107).
- **T27 (new) - negative spin-polarization Mn2VZ electrodes for inverse CPP-GMR:** research problem: an electrode with
  negative polarization, low Ms and metallic rho, for inverse-MR spin valves and STT current reduction.
  - Recent evidence: Mn2VGa/Ag/CoFe CPP-GMR with negative MR (S0128, 2024); Mn2VAl -4.4% and Mn2VGa -1.8% RT
    (snippet, U0083); Li et al. 2024 (S0144, Acta Mater, record) on improving atomic ordering of Mn2VGa films for
    negatively spin-polarised injection; Yamashita et al. (S0045, arXiv Dec 2025) DLM finite-T transport of Mn2VZ:
    B2 has higher Tc than L21, the half-metallic gap collapses with transverse spin fluctuations, and conductivity
    spin polarization improves especially for L21 Mn2VGa.
  - Snippet-level: excess Mn (Mn2+xV1-xGa) preserves high spin polarization by suppressing detrimental antisites
    (U0083).
  - Campaign evidence: 101 Mn2V(Al0.5Ga0.5) gave P_sigma -0.84 at rho 33.8 and Tc 622 K, limited by residual
    majority conduction through the pseudogap. The off-stoichiometry (Mn on V) lever and the Ga-rich end were never
    tested.
  - Unresolved gap: whether Mn-on-V off-stoichiometry or a Z-site electron change raises |P_sigma| in CPA, and how B2
    disorder affects it (S0045 finite-T).
  - Implication: the first T27 material should test the Mn-excess lever reported experimentally (U0083, S0144) at
    fixed Z. Stopping rule: at most three materials unless |P_sigma| >= 0.9 at rho <= 50.

## Method-map additions in this block
(1) Tetrahedral-site Fe in Y-type EQH: Tc underestimated by about 40% (102).
(2) Ni2MnGa-type hosts: mean-field Tc within about 2% (105); dilution slopes 1.7 times too steep.
(3) Antiparallel-Mn states need seed-release (+/-0.10 Ry); default starts fall into metastable basins (106, 108).
(4) Vacancy CPA components (50%) do not converge (107).
(5) Sb/Bi Z sites need ewidth 1.2 and pmix 0.003ch to avoid SCF oscillation (109).
(6) Operational: the host now limits background jobs to 10 minutes; long stages run via tools/detach.ps1.

## Sources re-checked / added
S0045 (2025 preprint, reused), S0128 (2024), S0144 (Li 2024, Acta Mater, record), S0145 (Sakuraba 2026, J Phys D
review, record), S0141, S0142. Recent-source target met: S0045 2025, S0145 2026, S0128 2024, S0144 2024.

Limitations: S0144 and S0145 are bibliographic records only; the Mn-excess antisite claim and the Mn2VAl -4.4% MR are
snippet-level (U0083).
