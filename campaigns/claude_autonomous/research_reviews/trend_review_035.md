# trend_review_035 - family/application change: T30 closed; T31 Fe3-xMnxSi spin injectors for group-IV semiconductor spintronics opened (2026-10-03)

Trigger (Section 6.1): T30 closes at its three-material stopping rule (118-120). The search now changes in four ways:
- family: Co-based Y-type -> Fe-rich D03/L21;
- application: STT free layer -> spin source/drain on Ge/Si;
- target: lower Ms -> half-metallicity versus Tc along a substitution line;
- mechanism question: whether TM-site disorder of chemically similar elements (Fe/Mn) also destroys P_sigma.

## T30 closure (118-120)

| id | material | ordering / disorder | M (muB/f.u.) | P_sigma | rho (uOhm cm) | Tc_tc (K) |
|---|---|---|---|---|---|---|
| 118 | CoFeCr(Al0.5Si0.5) Y | sp disorder only | 2.49 | 0.999 | 60 | 478 |
| 119 | CoFeCr(Al0.25Si0.75) Y | sp disorder only | 2.74 | 0.999 | 71 | 497 |
| 120 | Fe2(Cr0.5Co0.5)Si | Co-tetrahedral; Fe/Cr and Fe/Co TM-site CPA | 3.34 | 0.565 | 151 | 583 |

The durable rule, now confirmed in three families (T26: 051/108 vs 052; T30: 120 vs 118/119):
- CPA disorder among different transition metals on the Heusler d sublattices smears the minority gap and
  collapses Kubo P_sigma.
- sp-site disorder preserves it.

Open question (motivates T31): is the rule about *chemically dissimilar* TM pairs (Fe/Cr, Fe/Co, Ru/Cr, Co/V), or
does even a similar pair (Fe/Mn, adjacent in the d series) destroy the gap? Note that 110 (Mn on V sites) already
reduced |P_sigma| to 0.57.

## T31 - Fe3-xMnxSi (D03/L21) spin injectors for Ge/Si spintronics

Research problem:
- Spin MOSFETs and Ge/Si spin-transport devices need a ferromagnetic source/drain that is epitaxially compatible
  with group-IV semiconductors, highly spin-polarized, and has Tc well above room temperature.

Recent and foundational evidence:
- S0171 (Hamaya et al. 2009, PRL 102 137204, abstract): Fe3-xMnxSi epilayers on Ge(111) keep L21 order for
  nonstoichiometric x.
  - Tc exceeds 300 K at x about 0.6.
  - Half-metallicity is predicted for 0.75 < x < 1.5.
  - This is the core trade-off: P rises with x while Tc and M fall.
- S0172 (Hiroi et al. 2026, J. Alloys Compd. 1080 190442, abstract; recent): at x = 1.65-1.7, Fe3-xMnxSi shows
  ferromagnetic plus two antiferromagnetic phases. Pressure stabilises AF2, and the FM phase vanishes above
  about 0.7 GPa.
- S0173 (Mishra et al. 2025, arXiv 2502.09910, abstract; recent): in Mn1.7Fe1.3Si, Tc = 85 K, with canted
  antiferromagnetism below 55 K and magnetoelastic coupling.
- Together, S0172 and S0173 show that the Mn-rich half-metallic window is magnetically frustrated and has low Tc.
  This is the method-risk region identified in T28 (frustrated Mn: mean-field Tc unreliable).
- Co-based injectors (Co2FeSi, Co2FeSi0.5Al0.5 on Ge) are the competing approach (snippet-level, U0096). The
  campaign front (004/010/064) already covers that space.

What CPA can evaluate:
- M, the half-metallic gap, Kubo P_sigma with Fe/Mn B-site disorder, mean-field Tc on the Fe-rich (ferromagnetic)
  side, and rho.
- It cannot evaluate the interface spin-injection efficiency into Ge or the frustrated Mn-rich phases.

Unresolved gap:
- A same-method bulk test of whether the Fe/Mn B-site CPA disorder at the half-metal onset (x = 0.75) keeps
  P_sigma high while Tc stays above room temperature.
- This is the experimentally used composition window (S0171).

Implication for the next calculation:
- Fe2.25Mn0.75Si = Fe2(Fe0.25Mn0.75)Si, with Mn on the octahedral B site.

Stopping rule for T31:
- At most three materials, unless P_sigma >= 0.9 is found together with Tc_tc >= 400 K on the Fe-rich side.
- Avoid x > 1.2, where frustration (S0172, S0173) makes mean-field Tc unreliable.

Limitations:
- All sources abstract-level.
- The theoretical half-metal window in S0171 is from ordered (not CPA) calculations.
- Experimental Tc values are only given qualitatively ("> 300 K at x about 0.6").
