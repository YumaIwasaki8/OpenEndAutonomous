# trend_review_079: Application change to rare-earth-free permanent magnets: the alnico spinodal two-phase system (2026-10-07 UTC)

**Trigger (Section 6.1):** change of target application and mechanism. The B2 FSMA family (trend_review_078, 221-222) closed with T88/T89. The new application is rare-earth-free permanent magnets (alnico), where the figure of merit is the saturation-magnetization contrast between two coherent bcc-based phases, not a single-phase property.

## 1. Re-check and new evidence
- **Campaign evidence that transfers:**
  - T88/T89: TM antisites on an sp sublattice carry the moment in Al/Ga B2 phases. J_Co(A)-Co(B) is about 14 meV; mean-field Tc is overestimated about 1.8x for dilute antisite networks.
  - T84: dense Fe-Co B2 backbones are calibrated, with a Tc ratio of about 1.15.
  - Fe-Co B2/A2 references: 158, 180, 200.
- **S0317 (Zhou et al., Acta Mater. 74, 224, 2014; Crossref metadata).** "Architecture and magnetism of alnico". The search summary (U0175, unverified) gives APT compositions for alnico 8:
  - alpha1 (Fe-Co-rich): Fe 46.4, Co 40.47, Ni 7.66, Al 4.66, Cu 0.3 at%.
  - alpha2 (L21-ordered): Fe 9.12, Co 28.24, Ni 24.07, Al 23.24, Cu 1.59, Ti 13.56 at%.
  - Alnico 8: Br 7.4 kG, Hci 1900 Oe.
- **S0318 (Zhou et al., Acta Mater. 153, 15, 2018; arXiv abstract).** Coercivity during the draw cycle involves isolation of the Fe-Co phase, Cu-rich precipitation and Ni-rich alpha3 formation.
- **S0319 (Nguyen et al., Phys. Rev. Applied 8, 054016, 2017; metadata) and S0320 (Nguyen et al., J. Appl. Phys. 117, 093905, 2015; abstract).** Cluster-expansion and Monte Carlo modelling. The alnico 5-7 master alloy decomposes into FeCo-rich and NiAl-rich phases with a sharp (about 2 nm) boundary.
- **Search summaries (U0176, unverified).** alpha2 is "nonmagnetic or weakly ferromagnetic", L21-ordered in alnico 8/9, with Tc below 400 K.

## 2. Problem -> evidence -> gap -> implication
- **Problem.** Alnico coercivity comes from the shape anisotropy of alpha1 rods, which scales with (Ms(alpha1) - Ms(alpha2))^2. Any residual magnetism of the alpha2 matrix reduces Hc.
- **Evidence.**
  - APT shows about 9% Fe and 28% Co dissolved in alpha2.
  - alpha2 is reported to be weakly magnetic, with Tc below 400 K (unverified).
- **Gap.** Whether the Fe/Co dissolved in the L21 alpha2 (Ni,Co)2(Ti,Fe)Al-like phase carries an ordered moment at room temperature, and on which sublattice, has not been verified here.
- **Implication.**
  1. Compute alpha2 of alnico 8 at the APT composition in L21 CPA. Place Ni/Co on X, Ti/Fe(+Co) on Y, and Al(+Cu) on Z.
  2. Then compute alpha1 (A2/B2 Fe-Co-Ni-Al) for the contrast.
  - CPA can compute M, Tc and site moments. Coercivity, shape anisotropy and interface effects cannot be computed; they are inferred from the Ms contrast only.

## 3. Limitations
- APT compositions come from summaries.
- The sublattice assignment in alpha2 is assumed (Ni2TiAl-like).
- The T89 Tc overestimate for dilute networks is expected to apply.

## 4. Coverage
- **Searches:** Q718-Q722.
- **New sources:** S0317-S0320 (metadata/abstract level).
- **Unverified:** U0175-U0176.
- **Recent (24 months):** alnico 8 matrix-composition refining (J. Alloys Compd. 2024, summary only, not opened). Recent coverage is thin.

## Addendum (2026-10-07T09:59:25 UTC, after material 223) - T90: alpha2 residual magnetism is Fe_Y-controlled
- 223 L21 alnico 8 alpha2 (APT composition): fit 10.989, M 0.505 muB/atom (0 K), Tc_tc 389 K (about 215 K with T89 factor; paramagnetic at RT), Fe on Ti sublattice 3.08 muB = 56% of M, J Fe_Y-Co_X 16.3 meV; rho 68. Partially supported (M above frozen 0.35 bound).

## Addendum (2026-10-07T10:54:36 UTC, after material 224) - T91: superlinear Fe_Y control; Co_X is induced
- 224 L21 alnico 9 alpha2 (Ni0.48Co0.52)2(Fe0.20Ti0.80)Al: fit 11.069 (extension), M 0.259 muB/atom, Tc_tc 148 K (about 80 K calibrated), Fe_Y 3.23, Co_X 0.39 muB (223: 0.70), J Fe_Y-Co_X 9.7 meV (223: 16.3). Supported. Design rule: minimize Fe in alpha2. Alnico excursion closed; return to core objectives.
