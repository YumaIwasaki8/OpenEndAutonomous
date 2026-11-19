# trend_review_027 - ten-material refresh (090-099): HEA soft magnets, disorder-tolerant electrodes, inverse Heuslers, Ge-based read-sensor electrodes (2026-10-01)

Trigger (Section 6.1): ten completed materials since trend_review_024 (090-099); event-driven reviews 025 (HEA family)
and 026 (electrode disorder family) were written inside the block. Re-checked against the block results and the sources
verified in it: S0116-S0125 (new), S0025/S0036/S0066/S0106/S0115 (reused). Recent (<= 24 months) verified sources in the
block: S0120 (Yamashita et al., PRB 111, 214424, 2025; Co2MnZ L21/B2 Tc and finite-T polarization), S0106 (2025,
CFGG CPP-GMR with low damping). Record sync in this block: 047 master row now carries its 2026-09-29 lattice
correction (lattice-conditional Pareto claim).

## Block results (0 K KKR-CPA, PBE, SRA)
| id | material | outcome | key numbers |
|---|---|---|---|
| 090 | Fe0.48Co0.48Mo0.04 B2 | supported | M 2.221, rho 57.2 (mesh-checked) - soft-magnet frontier |
| 091 | FeCoNi(AlSi)0.2 A1 | partial | M 1.300 (+15% vs RT Ms), rho 23.2 (1/3 of RT 69.5) |
| 092 | FeCoNi(AlSi)0.8 A2 | partial | M 0.815 (+77% vs exp 0.46 T), rho 56.8 |
| 093 | FeCoNi(AlSi)0.8 B2 | supported | M 0.224, Tc 79 K, E_order -15 mRy/atom |
| 094 | Co2Cr0.6Fe0.4Al B2 | partial | P_sigma 0.988, Tc 586 K, rho 124 |
| 095 | Co2Mn0.9Fe0.1Si B2 | partial | P_sigma 0.9975, Tc 728 K (0.76 x L21), rho 60.8 |
| 096 | Mn2Co(Al0.9Si0.1) XA | supported | M 2.08 muB/f.u., P_sigma 0.958, Tc 864 K, rho 361; Mn/Co antisite keeps P (0.98) |
| 097 | Mn2Co(Al0.5Si0.5) XA | not supported | P_sigma 0.920, Tc 618 K, rho 218 (rigid-band filling) |
| 098 | Co2(Mn0.6Fe0.4)Ge L21 | supported | P_sigma 0.995, Tc 988 K, rho 9.3; 10% D03: P_sigma 0.977, rho 32 |
| 099 | Co2(Mn0.6Fe0.4)(Ga0.25Ge0.75) L21 | not supported | P_sigma 0.942, Tc 947 K, rho 13.4 |

## Trend status after re-check
- T22 Fe-Co-X soft magnets: CLOSED at 090 (frontier 079 - 089 - 090 - 070, unchanged).
- T23 HEA soft magnets: CLOSED (091-093). Method lesson: random A2 CPA is unreliable for sp-rich (>= 25% Al/Si)
  Fe-Co-Ni alloys, where B2 chemical order (about -0.2 eV/atom) dominates both energy and magnetism (S0116 supports
  Al/Ni partitioning in AlCoFeNi). Conflicting evidence recorded: S0117 (Cr/Mn-based Al-rich HEAs) finds larger B2
  moments - the direction is family-specific.
- T24 B2-disordered electrodes: CLOSED (094-095). Y/Z disorder preserves transport polarization (0.988, 0.9975) but
  costs ~25% of Tc (S0120 predicts 16% for Co2MnSi with DLM) and multiplies rho by 8-12. Partial L21 order is needed.
- Inverse-Heusler (XA) low-moment class (new, 096-097): a low-Ms half-metal-like ferrimagnet exists at Mn2Co(Al0.9Si0.1)
  (2.08 muB/f.u., P_sigma 0.958, Tc 864 K), robust to its cheapest antisite (Mn/Co, ~0.8 eV/pair), but carrier-poor
  (rho 361); the Al->Si series follows rigid-band filling, not gap tracking (S0122 end-members). CLOSED as a resistive
  class; 096 kept as the low-Ms reference.
- Ge-based CPP-GMR electrodes (new, 098-099): Co2(Mn0.6Fe0.4)Ge, the read-sensor free-layer composition (S0124), is a
  new Pareto electrode (P_sigma 0.995, Tc 988 K, rho 9.3) and its bulk P_sigma tolerates 10% D03 disorder (0.977), which
  suggests that the D03-related MR loss in Ge-based devices (S0123) is interfacial or occurs at higher disorder levels.
  Ga hole doping (099), which raises PCAR polarization in Co2MnGe (S0125), lowers Kubo P_sigma in the Fe host because the
  narrow (~0.3 eV) PBE minority gap places valence-edge minority states, which conduct well, at E_F. Mechanistic rule:
  in CPA transport the disorder scattering of the minority states at E_F matters more than their DOS.
- Electrode Pareto front (P_sigma, Tc_tc, rho), validated L21 points: 010 (0.9998, 959 K, 7.3), 098 (0.995, 988 K,
  9.3), 075 (0.988, 1120 K, 8.1); C1b 047 (0.99996, 1249 K, 14.0) is lattice-conditional (at 10.98 bohr: 0.946, 905 K),
  061/062 (0.9999, 960-1035 K, 11-13) anchored to the experimental NiMnSb lattice.
- Method map additions: (i) sp-rich bcc alloys need ordered-sublattice models; (ii) C1b E(a) minima overshoot experiment
  by ~3% (empty-sphere bias, 045) - C1b lattices must be experimentally anchored; (iii) Fe-rich Co2 hosts place E_F at
  the minority conduction edge in PBE; the resulting P_sigma depends on minority-state scattering.

## Implications for the next block
1. The electrode front is now dense (010, 098, 075); remaining open questions there are interfacial (not CPA-accessible).
2. Candidate method-accessible questions not yet addressed: (a) partial L21/B2 order interpolation for the best electrode
   (internal-run type, not a new material), (b) a second soft-magnet route with high intrinsic rho at M > 2 muB/atom other
   than Mo (e.g. 5d W/Ta in B2 FeCo, with Ta motivated by the S0036 Fe-Co-Ni-Ta-Al MCA), (c) low-Ms ferrimagnetic
   electrodes with lower rho than 096, (d) benchmarks that calibrate mean-field Tc against measured values (S0120:
   Co2MnSi exp 985 K vs campaign 010 959 K).
3. Coverage limitation: only two verified primary sources from the last 24 months in this block (S0120, S0106); the next
   decisions should include at least one recent primary source per family.
