# trend_review_029 - family change: T25 closed; T26 compensated ferrimagnetic half-metals (Mn2RuxGa) opened (2026-10-01)

Trigger (Section 6.1): the search changes family, mechanism and application, from Ni2MnGa-based magnetocaloric
austenite (T25: Tc placement) to compensated ferrimagnetic half-metals for zero-stray-field spintronics (T26). The
ten-material refresh remains due after material 109.

## T25 closure (104-106)

| id | material | outcome | key numbers |
|---|---|---|---|
| 104 | Ni2(Mn0.75Cu0.25)Ga L21 | supported | Tc_tc 253 K (k12: 259), Tc_j 308 K vs coupled transition about 308 K; M 3.15 muB/f.u. |
| 105 | Ni2MnGa L21 (benchmark) | supported | Tc_tc 368 K vs exp 376 K (-2%); M 4.12 vs 4.17; Cu slope 1.7x experiment |
| 106 | Ni2Mn(Ga0.8Mn0.2) L21 | supported | antiparallel Mn(Z) -3.64 muB, 2.05 meV/atom below the parallel state; M 3.29; Tc_tc 319 K |

Method-map additions:
1. Mean-field KKR-CPA Tc is accurate (within 2-20%) in robust-moment Ni2MnGa hosts.
2. Dilution slopes are about 1.7 times too steep in tc mode.
3. Antisite Mn on the Z site needs a strong (+/-0.10 Ry) seed and release; the default start and +/-0.02 seeds stay
   in a metastable parallel basin.

Why T25 is closed: its device-relevant quantities (TM, entropy change, hysteresis) are not CPA-accessible. The
calibrated Tc map is recorded for future use.

## T26 - Compensated ferrimagnetic half-metals (zero-moment spintronics)

Research problem: spintronic layers with no net magnetization (no stray field, THz-range dynamics) but full spin
polarization at E_F, so that a ferrimagnet can serve as an electrode or an oscillator layer.

Evidence:
- S0138 (Kurt et al. 2014, PRL 112 027201, abstract): cubic Mn2Ga films (Mn on 4a/4c, Ga on 4b, 4d empty) are soft
  ferrimagnets with Tc 225 K and 1.65 muB/f.u. Adding Ru on 4d raises Tc to 550 K (x = 0.33) and collapses the net
  magnetization. Mn2Ru0.5Ga (valence electron count 21) is a zero-moment ferrimagnet with high spin polarization and
  evidence of half-metallicity.
- S0139 (Zic et al. 2016, PRB 93 140202, abstract): designing full compensation in Mn2RuxGa requires electron doping,
  achieved with Mn/Ga < 2. This is conflicting evidence that ideal-stoichiometry Mn2RuxGa is not exactly compensated.
- S0140 (Banerjee et al. 2020, Nat Commun 11 4444, full text): 19 MRG films; compensation temperature 165 K
  (x = 0.65) to 390 K (x = 1.0); Tc about 550 K; a spin gap of about 1 eV near E_F (half-metal); single-pulse
  all-optical toggle switching.
- Earlier campaign family: S0067 (Mn3Al, compensated), S0075 (Mn3Ga), S0065 (Mn2V0.5Co0.5Z); calculations 050-053
  and 066-067.

Recent coverage: no Mn2RuxGa primary study within the last 24 months was verified in this search (Q291-Q294). The
2020-2021 SOT/THz/all-optical work is the latest verified device evidence. This is a coverage gap; the device need
(zero-moment half-metal) is established but not freshly re-verified.

Unresolved gap: how Ru/vacancy disorder on 4d controls compensation and transport polarization. The real films have
a partially vacant 4d sublattice, which KKR-CPA can model as Ru_x Vac_(1-x).

Implication: the first T26 calculation should be Mn2Ru0.5Ga with 4d = Ru0.5Vac0.5 CPA, the composition reported as
zero-moment. Test whether: (i) the antiparallel Mn(4a)/Mn(4c) state is the zero-field ground state (seed-release
mandatory, per the 052/106 lessons); (ii) the 0 K moment is near compensation; (iii) P_sigma is high despite the
vacancy disorder.

Stopping rule for T26: at most three materials unless the compensation and P_sigma are both reproduced.
