# trend_review_059 - Family change back to Co2Fe(Z,Z') L21: locating the electron-count crossover of the Co/Fe antisite effect (T47 benefit at 30 e vs T48 harm at 29 e) on the device-relevant Co2Fe(Ga,Ge) line (2026-10-05)

Trigger (Section 6.1): the family changes from 18-e compensated Heuslers (174/175, T49/T50; trend_review_057/058) back to Co2FeZ. The next ten-material refresh is due by 184.

## What the 18-e excursion established, and why it ends
- In Ti2MnAl (174) and CrVTiAl (175), antisite disorder destroys the spin gaps.
- In Ti2MnAl it also decompensates the moment; in CrVTiAl compensation survives.
- In CrVTiAl the gapped configuration is 23 mRy/cell above a nonmagnetic metallic configuration.
- With 150 (Co2FeAl), this makes three gapped or in-gap Heuslers in which antisites create states at E_F.
- The only beneficial case remains the 30-e edge regime (170-173: P_sigma about 0.99, rho 5.5-6.5).

## Re-checked from trend_review_056 (unchanged)
- f_rho 0.88-0.94.
- No Tc calibration for Co2FeZ (measured within 1-3%).
- cnd 35 -> 45 mesh effect below 0.002 in P_sigma and 0-11% in rho.
- Z-site sp disorder scatters the majority channel: 169 (Z-site Al) and 151 (B2 CFAS, rho 40).

## Problem -> evidence -> gap -> implication

**Problem.** The Heusler that devices actually use for CPP-GMR is Co2Fe(Ga0.5Ge0.5) (CFGG, 29.5 e). Device evidence:
- read heads: S0041 (2024);
- STT critical-current reduction: S0002 / S0106 (2025);
- spacer engineering: S0203 (2025) and S0269 (2026).

Whether the campaign's antisite mechanism helps or harms at 29.5-29.75 e is unknown. 150 (29 e) showed P_DOS turning negative (+0.42 -> -0.27), with P_sigma only 0.976 -> 0.982. 170/173 (30 e) showed P_sigma rising from 0.950 to 0.992.

**Evidence.**
- **S0058** (Varaprasad 2012): Ga/Ge ratio series of Co2Fe(GaxGe1-x), registered.
  - Snippet-level (U0130): P(PCAR) 0.58 for Co2FeGe, 0.59 for Co2FeGa and 0.69-0.75 for intermediate compositions.
- **S0222** (Kurniawan 2021, KKR-DLM, abstract): CFGG loses less spin polarization at finite T than Co2MnSi. Improving it further requires "modulation of the Fermi level position through varying the Y and Z site compositions". This directly motivates Ga/Ge tuning.
- **U0129** (snippet, unverified): Co_Fe antisites produce in-gap DOS in CFGG.
- **U0130** (snippet, unverified): CFGG is stable as L21 with some DO3 disorder.
- **S0224** (Chen 2022): phase stability and half-metallicity of off-stoichiometric CFGG.
- **S0095** (Bhat 2025): atomic order lowers damping and raises half-metallicity in off-stoichiometric CFGG films.
- **S0269** (Simalaotao 2026, JAP 139, 173902): Cu-Zn spacers for CFGG junctions; majority-spin conductance is maximised at 30-50 at.% Zn. This is current device-design activity.

**Local evidence.**
- 042 (ordered L21 CFGG, Ga/Ge random on Z): P_sigma 0.968, rho 9.5, Tc 1210 K, P_DOS +0.09.
- 043 (Ga0.75Ge0.25, 29.25 e): P_sigma 0.938, rho 8.6, P_DOS +0.20.
- 173 (Co2FeGe, 30 e, with swap): 0.992 / 6.42 / P_DOS -0.28.

**Gap.** The antisite effect has not been computed between 29 and 30 e, in particular at Z = Ga/Ge, where E_F sits near the minority conduction edge. In S0222's terms, the question is whether the Fermi-level position relative to the edge (tuned by Ga/Ge) decides whether DO3-type antisites help or harm.

**Implication for 176.** Co2Fe(Ga0.25Ge0.75) L21 (29.75 e) with the 170/173 swap (4a Fe0.8Co0.2, 4c/4d Co0.9Fe0.1), plus an ordered control at the same lattice:
- if the swap raises P_sigma by >= 0.02, the benefit extends below 30 e (next: reopen 042 at 29.5 e);
- if not, the crossover lies between 29.75 and 30 e, and CFGG devices should minimise Co/Fe antisites.

## Coverage
- Q547-Q551 (WebSearch, Crossref).
- New: S0269 (2026).
- Reused: S0058, S0222 (2021), S0224 (2022), S0095 (2025), S0106 (2025), S0041 (2024), S0203 (2025), S0221, S0256.
- Unverified: U0129, U0130.

## Addendum (2026-10-06, after 176; used for the 177 decision)
- **176 result (T51 closed).** Co2Fe(Ga0.25Ge0.75) at 29.75 e:
  - swap 0.980 / 9.49 vs ordered control 0.979 / 8.43;
  - gain +0.001;
  - the Co(4a) resonance sits at E_F (54 states/Ry/atom);
  - the antisite benefit is confined to E_F on the flat edge, i.e. 30 e.
- **Open confound.** sigma_up fell by about one third relative to 173 (4.54 vs 6.75). Part of this may be Z-site sp randomness (Ga/Ge) rather than electron count. 169 (Z-site Al) points the same way.
- **Implication for 177.** Use an isoelectronic Z mixture at exactly 30 e: Co2Fe(Si0.5Ge0.5) with the same swap. If sigma_up stays near the 170/173 level (about 6.7) and P_sigma about 0.99, Z-site alloying is free at 30 e. That would allow lattice tuning (a between 10.64 and 10.86 bohr) for spacer matching (S0203, S0269). If sigma_up drops by more than 15%, random-Z sp scattering is intrinsic, and 176's loss is partly Z disorder.
- **New sources:**
  - S0270 (Nedelkoski 2026, AIP Adv. 16, 035016): Z-composition (Si/Al) control of Co2FeSixAl1-x/Ge interface spin polarization (40% -> 24% with increasing Si). This is current work on Z-site tuning.
  - S0271 (Luo 2013, JPCM 25, 156003): bibliographic record only, on Z-site substitution in Co2Mn(Ga1-xZx) with temperature-dependent half-metallicity.
- **Unverified.** U0131 (FLAPW study of Co2FeGe1-xSix, x = 0, 0.5, 1; not located) and U0132 (Luo 2013 snippet claims).
