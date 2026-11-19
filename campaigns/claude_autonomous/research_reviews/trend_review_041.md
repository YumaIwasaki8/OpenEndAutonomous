# trend_review_041 - family change: T36 closed (Co2(Ti,Mn)Sn); T37 Mn-site electron doping of the C1b NiMnSb front opened (2026-10-04)

Trigger (Section 6.1): T36 met its own exit rule after one material (130: P_sigma 0.81 < 0.95). The search returns to
the campaign's best front family (C1b NiMnSb, materials 045-063) with a sublattice not yet varied: the Mn (4a) site.

## T36 closure (130)
- Co2(Ti0.5Mn0.5)Sn: the Slater-Pauling moment is exact (3.48 vs 3.5). However, E_F sits at the minority
  conduction-band edge, giving P_DOS 0.51, P_sigma 0.81 and rho 112 uOhm cm.
- Tc_tc rises to 521 K, compared with 358 K measured for Co2TiSn (S0201).
- Refined Y-site rule. Y-site disorder in Co2YZ keeps P_sigma only when both hold:
  - (i) the mean electron count puts E_F well inside the minority gap;
  - (ii) the Y-pair d-level contrast is small (Mn/Fe, Mn/Cr: 010, 003, 033, 035).
  Ti/Mn violates both.

## Re-check of the C1b front (unchanged since trend_review_034; re-read now)
- Electron-count map of NiMnSb in this method:
  - 060 (Fe on Ni, hole-doped): E_F sits at the LOWER edge of the minority gap (gap from -0.005 to +0.021 Ry).
  - Hole doping strengthens ferromagnetism: 060 Tc_tc 982 K; 061 Sb0.9Sn0.1 1035 K.
  - Electron doping weakens it: 045 Ni0.9Cu0.1MnSb, Tc_tc 880 K, P_sigma 0.99997, rho 8.4.
- This matches S0060 (Galanakis 2008, abstract): Cu doping drives a magnetic phase transition in NiMnSb/CoMnSb,
  i.e. extra electrons destabilise the ferromagnetism.
- Unvaried so far: substitution on the Mn sublattice itself.
- Device relevance unchanged: NiMnSb films with tunable low damping for STT/STO free layers (S0059).

## New evidence (this step)
- S0206 Kessas et al. 2026 Phys. Scr. 101, 055911 (abstract; FP-LAPW, GGA/GGA+U/TB-mBJ+U, ordered x = 0.25
  supercell):
  - Mn0.75Fe0.25NiSb is half-metallic with a spin-down gap of about 0.46-0.66 eV.
  - "Fe doping markedly enhances ferromagnetism", with a total moment rising from about 4 to 7 muB "per formula
    unit".
  - Thermoelectric/elastic benefits are also claimed.
  - Conflict: a half-metal with 22.25 valence electrons per f.u. must carry 4.25 muB/f.u. (Slater-Pauling
    M = Z - 18). The reported 7 muB is not compatible with half-metallicity per f.u. It may refer to a different
    normalisation (not resolvable from the abstract).
- S0207 Galanakis 2007 JPCM 19, 315213 (abstract, review): small doping and disorder have little effect on the
  Heusler gap; temperature effects can quickly destroy half-metallicity.

## Gap -> implication
The Mn-site Fe substitution has a recent ordered-supercell claim of enhanced ferromagnetism (S0206). That claim
conflicts with Slater-Pauling counting and with the campaign's own electron-doping trend (045 vs 060/061).
KKR-CPA with random Fe on Mn can decide three things:
- whether M follows Slater-Pauling (4.25);
- whether E_F moves from the lower gap edge to mid-gap (P_sigma -> 1);
- whether Tc_tc rises (S0206) or falls (S0060 / 045 trend).
Mn/Fe is a low-contrast pair (the refined rule from 130), so the gap should survive.

Stay in T37 if P_sigma >= 0.999 with Tc_tc >= 950 K and rho <= 15 (a front-level point). Then optimise the Fe
fraction or combine it with hole-doping Z substitution (Sn), which raises Tc. Leave if the Tc drop exceeds 15% of the
045/061 range.

Sources: S0206, S0207 (new); S0059, S0060, S0062 (reused); campaign 045, 060, 061, 062, 063, 130.
