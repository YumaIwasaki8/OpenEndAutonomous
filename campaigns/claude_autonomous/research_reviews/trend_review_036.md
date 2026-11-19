# trend_review_036 - family/application change: T31 closed early (Tc-limited); T32 rare-earth-free compensated ferrimagnet Mn4N (antiperovskite) opened (2026-10-03)

Trigger (Section 6.1): T31 (Fe3-xMnxSi spin injectors) closes after one material, inside its stopping rule, with an
explicit reason. The search now changes:
- family: D03/L21 Heusler -> E21 antiperovskite nitride;
- application: spin injection -> current-driven domain-wall racetrack / SOT devices;
- target: P_sigma/Tc -> magnetization compensation.

## T31 closure (121)

- 121 Fe2(Fe0.25Mn0.75)Si: M 3.22 muB/f.u. (Slater-Pauling), P_sigma 0.81, Tc_tc 186 K.
- The B-site Mn couples to the weakly magnetic tetrahedral Fe at only 0.23 meV, so Tc collapses toward the
  Mn-rich side.
- The Mn-rich side is frustrated experimentally (S0172, S0173).
- A second T31 material can, at best, trade P back against Tc:
  - Fe2Mn(Si,Ge) with only sp disorder would very likely restore P_sigma about 1 (T30 rule), but at Tc_tc well
    below room temperature.
  - A Fe-richer x would raise Tc but lose P (068: P_sigma 0.50).
- Neither can meet the T31 target (P_sigma >= 0.9 with Tc_tc >= 400 K), so the family is closed as Tc-limited.

Rule update (calculated, three families): TM-site CPA disorder degrades the half-metallic gap in proportion to the
chemical contrast of the mixed elements. Minority DOS at E_F:
- sp disorder: 1.2 (118/119);
- Fe/Mn: 4.2 (121);
- Fe/Cr + Fe/Co: 6.4 (120).

## T32 - Compensated rare-earth-free ferrimagnet Mn4N for current-driven domain walls

Research problem:
- Racetrack/SOT devices need perpendicular magnets with very small net magnetization and, ideally, angular-momentum
  compensation near room temperature.
- Rare-earth transition-metal ferrimagnets (GdFeCo) work, but are rare-earth-based.
- Mn4N is a rare-earth-free antiperovskite ferrimagnet with perpendicular anisotropy (about 1e5 J/m^3),
  Ms about 100 kA/m and P about 0.8 (S0176).

Evidence (verified):
- S0174 (Ghosh et al. 2021, Nano Lett. 21 2580, arXiv abstract): Mn4-xNixN films near compensation show
  domain-wall velocities approaching 3000 m/s. The motion direction reverses across the compensation point,
  which is linked to the spin polarization versus net magnetization (band-structure analysis).
- S0175 (Yasuda & Suemasu 2026, STAM, review; recent): compensation at RT occurs for
  - Ni: x = 0.10-0.25;
  - Cu and Ag: x = 0.10-0.15;
  - Au: x = 0.15-0.20;
  - Cr: none for x = 0.13-0.66;
  - Co: XMCD sign reversal.
  Impurities prefer the corner Mn(I) site. Moments quoted: Mn(I) +3.07, Mn(II) -2.29 (A) and +0.64 (B)
  muB/atom (non-collinear model).
- S0176 (Suemasu, Vila & Attane 2021, JPSJ 90 081010, review abstract): Mn4N properties and doping routes
  (Ni, Co) to RT compensation, with switching current reduction near compensation.
- Snippet-level (U0097):
  - Ni(I) is antiparallel to Mn(I);
  - DFT gives Mn(I) 3.3 and Mn(II) -0.8 muB, total about 1 muB/f.u.;
  - CPA and supercell treatments of Mn4-xNixN exist;
  - compensation is predicted at x = 0.18.

What CPA can evaluate:
- Collinear site moments, the compensation composition (net M versus x) and the Ni site/spin alignment.
- Kubo P_sigma (sign relative to net M), which is relevant to the domain-wall reversal in S0174, and rho.

What it cannot evaluate:
- The non-collinear Mn(II) component (the collinear cell has three equivalent Mn(II));
- finite-temperature compensation (RT vs 0 K), anisotropy and domain-wall dynamics.

Method caution:
- Ferrimagnetic Mn Tc is method-limited (067, T28), so Tc is a calibration point only.
- A small net moment may trigger the compensated branch (j/tc skipped; Tc NA by rule).

Implication for the next calculation:
- Mn3.8Ni0.2N with Ni on the corner site (Mn0.8Ni0.2 at (0,0,0)), inside the experimental compensation window.
- Test: Ni(I) antiparallel to Mn(I); net |M| <= 0.3 muB/f.u.

Stopping rule for T32: at most three materials (for example Ni, Cu or Co dopants) unless the CPA compensation
composition matches the experimental window within 0.1 in x.

Limitations:
- The reviews are partly abstract-level.
- The quoted moments come from a non-collinear model that is not comparable one-to-one with a collinear CPA cell.
- Experimental compensation is at RT, the calculation at 0 K.
