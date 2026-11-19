# trend_review_033 - family/application change: T29 closed (Ms-Tc frontier mapped); T30 low-moment quaternary half-metals for STT free layers opened (2026-10-03)

Trigger (Section 6.1): T29 (L1_0 Fe(Ni,Fe,Co), 115-117) closes at its three-material stopping rule. The search now changes:
- family: Fe-Ni L1_0 -> Y-type quaternary Heusler;
- application: permanent magnet -> STT-MRAM free layer / CPP-GMR;
- target: Ms/Tc -> transport polarization at low Ms.

The ten-material refresh (110-119) remains due after material 119. It will re-rank the full Pareto set.

## T29 closure (115-117), same method, cell and c/a; 10% Co on the Ni layer throughout

| material | B-layer Fe | M (muB/atom) | Tc_tc / Tc_j (K) | Fe(A)-Fe(A) J (meV) | note |
|---|---|---|---|---|---|
| 115 | 0 | 1.682 | 1090 / 1077 | 13.8 | S = 0.6 run: Tc -6.6%, M -0.4% |
| 116 | 0.10 | 1.774 | 1058 / 1087 | 13.0 | Fe(B) 2.41 muB, all FM |
| 117 | 0.25 | 1.911 | 1002 / 1100 | 11.5 | tc/j gap 10%, exchange softening |

Durable findings:
- Ni-layer Co and B-layer Fe raise Ms linearly (+0.9 muB/atom per unit B-site Fe), while the exchange softens progressively.
- The best balance is at about 10% B-site Fe.
- About 25% B-site Fe lies inside the low-spin gamma-FeNi window found in meteorites (S0161).
- Tc and Ms are robust to partial L1_0 order.
- Ku remains uncalculated, so no permanent-magnet ranking is possible.

## T30 - Low-moment, high-polarization Y-type quaternary Heuslers for STT free layers

Research problem:
- The STT switching current scales with damping, Ms and inverse STT efficiency. Low-Ms half-metals reduce the
  current.
- Recent low-damping Heusler work on CFGG (S0002, 2025) addresses the damping and spin-asymmetry route.
- Low-moment ferrimagnetic Heuslers address the Ms route (IBM IEDM 2024 on Mn3Ge; snippet only, U0092).

Evidence (verified):
- S0162 (Choudhary et al. 2016, AIP Adv., abstract): melt-spun CoFeCrAl and CoFeCrSi0.5Al0.5 show substantial
  B2-type disorder.
  - Si reduces the disorder.
  - In theory, Si converts spin-gapless CoFeCrAl into a half-metallic ferrimagnet with a 0.12 eV larger gap.
  - The moment rises from 2.01 to 2.50 muB/f.u., in agreement with experiment.
- S0163 (Chen et al. 2022, Acta Mater., abstract): in CoFeCrAl thin films, Cr-Fe site disorder (anomalous XRD)
  explains the SGS-like transport.
- S0164 (Wang et al. 2021, JALCOM, abstract): Co-Cr antisites are suppressed in CoMCrAl (M = Mn, Fe), and
  half-metallicity is robust; the moments are compensated ferrimagnetic.
- S0165 (Bainsla et al. 2015, JMMM, record only): numbers are snippet-level (U0091) — Ms about 2 muB/f.u. at
  8 K, Tc 540 K, PCAR P = 0.67.
- S0002 (reused): STT critical current is proportional to damping and inversely proportional to STT efficiency.
  This verified device-need source is recent.

Unresolved gap:
- A same-method transport (Kubo P_sigma, rho) map of which antisite (Cr-Fe versus Co-Cr) destroys transport
  polarization in the Si-stabilised half-metal.
- This mirrors the T27 lesson (110-112): P_DOS and P_sigma can rank defects oppositely.
- What CPA can evaluate: P_DOS, P_sigma, rho, M, mean-field Tc.
- What it cannot: damping, interface TMR, STT efficiency.

Method caution from local records:
- Y-type CoFeMnGe/CoFeMnSi (102/007) gave Tc_tc 40% below experiment.
- In ferrimagnets with compensating sublattices the mean-field Tc is unreliable (066/067, T28).
- Tc of CoFeCrAl-type alloys is therefore reported as a calibration point, not as a selection criterion.

Implication for the next calculation:
- Y-type CoFeCr(Al0.5Si0.5): S0162 composition, ordered type I (Al/Si 4a, Co 4c, Cr 4b, Fe 4d).
- A registered same-composition internal run with Fe-Cr (4b/4d) swap disorder (S0163).
- Stopping rule for T30: at most three materials unless P_sigma >= 0.85 survives realistic disorder at M <= 3 muB/f.u.

Limitations:
- All new sources are abstract-level; the IBM low-moment STT result is unverified (certificate error).
- The experimental Tc and PCAR of CoFeCrAl are snippet-level.
