# trend_review_034 - ten-material refresh (110-119): T27-T30 outcomes, method map, and the low-Ms half-metal front (2026-10-03)

Trigger (Section 6.1): ten completed materials since trend_review_030 (110-119). Event-driven reviews 031 (T28),
032 (T29) and 033 (T30) were written inside the block. Re-checked against the block results, with a fresh probe of
recent and device-need literature (Q346-Q348).

## Block results (0 K KKR-CPA, PBE, SRA)

| id | material | outcome | key numbers |
|---|---|---|---|
| 110 | Mn2.2V0.8Ga L21 | partial | P_sigma -0.57, rho 49, Tc 558 K (Mn on V = transport-killing) |
| 111 | Mn2VGa L21 (+10% swap) | partial | ordered P_DOS -0.91; swap P_sigma -0.70, rho 82 |
| 112 | Mn1.8V1.2Ga L21 | partial | P_DOS -0.60 but P_sigma -0.84 (V on Mn = DOS-killing, transport-neutral) |
| 113 | Mn(Al0.6Ga0.25Mn0.15) L1_0 | partial | antisite Mn -3.32 muB; Tc_tc 245 K (in-plane AFM J) |
| 114 | Mn(Ga0.75Al0.10Mn0.15) L1_0 | partial | Ms matches experiment (-1%); Tc_tc 129 K; Ga lever refuted |
| 115 | Fe(Ni0.9Co0.1) L1_0 | partial | M 1.68 muB/atom, Tc_tc 1090 K; S = 0.6: Tc -6.6% |
| 116 | Fe(Ni0.8Fe0.1Co0.1) L1_0 | supported | M 1.77, Tc_tc 1058 K, no frustration |
| 117 | Fe(Ni0.65Fe0.25Co0.1) L1_0 | supported (borderline) | M 1.91, Tc_tc 1002 K, exchange softening |
| 118 | CoFeCr(Al0.5Si0.5) Y | partial | P_sigma 0.999 at 2.49 muB/f.u., rho 60, Tc 478 K; Cr-Fe swap: P_sigma 0.92, rho 138 |
| 119 | CoFeCr(Al0.25Si0.75) Y | partial | P_sigma 0.999 at 2.74 muB/f.u., rho 71, Tc 497 K |

Material count: 119 resolved. In this block: 10 converged, 0 failed. One internal-run concurrency deviation is
logged (114).

## Trend status after re-check

- **T27 (closed at 112):** defect map for Mn2VZ. Y-sublattice (Mn on V) antisites kill transport polarization;
  X-sublattice V antisites kill only the DOS polarization.
- **T28 (closed at 114):** Mn-rich L1_0 Mn(Al,Ga).
  - CPA reproduces antisite-Mn moments and Ms quantitatively (S0149, S0150).
  - Mean-field Tc is method-limited for frustrated Mn ferrimagnets. This is the same limit as the D022 calibration
    (066/067), and it was recorded late (correction in 032).
- **T29 (closed at 117):** L1_0 Fe(Ni,Fe,Co).
  - Ms rises linearly with Fe on the Ni layer while Tc softens; the best balance is about 10% B-site Fe.
  - The composition at about 32 at% Ni lies inside the meteoritic low-spin window (S0161).
  - Ku is uncalculable, so no permanent-magnet ranking is possible.
- **T30 (open, 118-119): low-Ms Y-type half-metals.** CoFeCr(Al,Si) gives P_sigma 0.999 at 2.5-2.75 muB/f.u., the
  campaign's lowest-moment half-metals.
  - The Si lever keeps the gap margin (S0162 vs S0166).
  - Rho (60-71) is not controlled by Z disorder.
  - Tc is about 480-500 K, limited because Fe on 4d is non-magnetic.
  - The Cr-Fe antisite doubles rho but keeps bulk P_sigma >= 0.9.
  - Next lever (from 119): change the X/Y sublattices.

## Recent / device-need probe (this refresh)

- He et al. 2017 (S0168, PRMaterials, abstract): in Fe2Cr1-xCoxSi half-metallic films, Co doping engineers the band
  structure. The intrinsic damping is tuned from about 1e-2 to about 8e-4, comparable to YIG, at high Co.
  Isotropic/anisotropic extrinsic damping drops at x = 0.5-0.75.
  - STT switching current scales with damping x Ms / efficiency (S0002), so the damping-Ms product, not Ms alone,
    is the figure of merit.
- Jayashire et al. 2024 (S0169, SSRN preprint record): annealing of bulk Fe2Cr1-xCoxSi; L21 ordering is the focus.
  This is a recent synthesis record; snippet-level claims (single-phase L21 for x >= 0.5; Fe2Cr0.5Co0.5Si has the
  largest magnetization) are recorded as U0094.
- S0002 (2025) re-confirmed as the device-need anchor.

## Method-map additions in this block

1. Antisite-Mn moments and Ms are reliable, but frustrated-Mn Tc is not (113/114, with 066/067).
2. L1_0 Fe-Ni-Co: Tc_tc and Tc_j agree within 1-3% until exchange softening (10% gap at 117).
3. Y-type Co-based half-metals: Kubo P_sigma is about 1 whenever E_F is inside the minority gap.
   Rho is set by the majority d states, not by sp disorder (119).
4. Seed protocol: +/-0.05 Ry with pmix 0.003ch works where +/-0.10 oscillates (113/114).

## Implication for the next decision

T30 has one material left under its stopping rule. The decisive question is whether an Fe-based L21 analogue can
combine half-metallicity with a magnetic X sublattice: in CoFeCr(Al,Si), Fe on 4d is quenched, which caps Tc.
Fe2(Cr,Co)Si puts Fe on both tetrahedral sites, with a low-damping window reported at x = 0.5-0.75 (S0168).

Limitations:
- S0168 abstract-level; S0169 record only.
- No verified Tc or rho values for Fe2Cr1-xCoxSi.
- Damping is not calculable here; it enters only as a literature-reported co-objective.
