# trend_review_064: Closing the closed-shell-solute family (184-188) and transferring the rule to the 30-e Heusler front (2026-10-06)

**Triggers (Section 6.1):**
- The research mechanism changes: the closed-shell-solute family on B2 Fe-Co is closed, and the next decision moves to the L21 Heusler host.
- This is the ten-material refresh due by 194, written early because of that change.

**What was re-checked:**
- The device trend: CPP-GMR read heads and spin-injection layers.
- The Heusler front benchmarks.
- Prior art for Cu on the Y site of Co2Fe(Si,Ge).

**What is new:** the family results for 184-188 (T56-T59) and three sources (S0277, S0278, S0279).

## 1. Results 184-188 (cnd 60 values unless noted)

| ID | Material | P_sigma | rho (uOhm cm) | Tc_tc (K) | M (muB/atom) | Role |
| --- | --- | --- | --- | --- | --- | --- |
| 184 | B2 Co50Fe45Zn5 | 0.9953 | 5.83 | 1770 | 2.084 | Zn: cleaner minority, majority penalty |
| 185 | B2 Co50Fe45Cu2.5Zn2.5 | 0.9962 | 5.13 | 1754 | 2.072 | Campaign P_sigma maximum (front) |
| 186 | B2 Co50Fe45Cu3.75Zn1.25 | 0.9935 | 4.43 | 1757 | 2.073 | Front, on the 180-185 tie line |
| 187 | B2 Co50Fe45Cu2.5Ga2.5 | 0.9945 | 7.37 | 1749 | 2.086 | Mechanism control; dominated |
| 188 | B2 Co50Fe47.5Cu1.25Zn1.25 | 0.9832 | 4.24 | 1810 | 2.181 | Overshoot; dominated by 181 |

## 2. Mechanism map T55-T59 (calculated, campaign-internal)

- **T55.** Cu on the Fe sublattice with an all-Co first shell is non-magnetic and minority-selective. Fe neighbours polarise Cu and destroy the effect (180-183).
- **T56.** Majority scattering scales with the solute's s-p valence excess: Cu < Zn < Ga/Al. The minority selectivity of Zn exceeds that of Cu (184).
- **T57/T58.** Cu carries a minority resonance just below E_F. Any valence donor (Zn, Ga) pushes E_F above it, and sigma_dn saturates at a floor of about 0.016 (185, 187). P_sigma is then capped by the donor's majority scattering, so Zn is the best tested co-donor.
- **T59.** The donor benefit is conditional on the Cu resonance carrying weight at E_F. At low Cu content the extra electrons push E_F up the steep Fe minority edge, and sigma_dn rises (188 vs 181).

**Final B2 Fe-Co front (P_sigma / rho / Tc / M):**
- 180: 0.990 / 4.07 / 1760 / 2.08
- 186: 0.9935 / 4.43 / 1757 / 2.07
- 185: 0.9962 / 5.13 / 1754 / 2.07
- 181: 0.987 / 4.26 / 1812 / 2.18 (cnd 44)

## 3. Trends: research problem -> evidence -> gap -> implication

### A. Transport spin polarization in half-metallic Heuslers is now measured directly
- **Evidence.**
  - S0278 (Solano Cordova et al. 2026, PRB 114, 094436; abstract): the current in MgO/Co2MnSi/MgO films is fully spin polarized (spin-wave Doppler shift).
  - S0006 (Toyama et al. 2025, STAM, full text PMC11721931): composition-spread Co75-xMnxSi25 films (500 C anneal, L21 for x >= 18) show the most half-metallic behaviour at x = 27 (HAXPES and AMR), supported by KKR-CPA. Campaign 086 (Co48Mn27Si25) sits exactly at this optimum (P_sigma 0.9996).
- **Gap.** The Co2MnSi front is benchmarked and saturated. The higher-Tc Co2FeZ (30 e) front reaches only P_sigma about 0.99 with antisites (170/173/177), and its ordered state carries edge-state minority current (Co2FeSi control 0.950).
- **Implication.** The campaign's highest-Tc half-metallic family still has headroom on P_sigma.

### B. CPP-GMR / spin-injection stacks combine Fe-Co, Heuslers and Cu-based spacers
- **Evidence.**
  - S0041 (2024, full text): CoFe/CFGG bilayers in read heads.
  - S0106/S0002 (Barwal et al. 2025): CoFe/CFGG spin-injection layers lower the STT critical current. CoFe/CFGG interdiffusion is reported in a snippet only (U0139).
  - S0276 (2015) and S0269 (2026): CuZn spacers with CFGG.
  - S0274 (2007): Cu solutes in Fe-Co change spin-dependent scattering.
  - S0279 (2005, metadata): CPP-GMR depends on the Co-Fe composition of the layer (ranking snippet-only, U0140).
- **Gap.** Cu interdiffusion into the Heusler electrode is the realistic defect, but its effect on the Heusler's bulk spin asymmetry is unknown. Q596 found no Cu-on-Y study of Co2Fe(Si,Ge).
- **Implication.** Test Cu on the Y (Fe) site of a 30-e Co2FeZ Heusler. The Y site has an all-Co first shell, which is exactly the T55 condition. The +3 e per Cu must be compensated on Z (Ga for Ge) to stay at 30 e (T51).

### C. Y-site substitution in Co2FeSi
- **Evidence.** S0049 (Rani et al. 2018, PR Applied, abstract): Cr on the Y site of Co2FeSi raises the spin polarization of films. Campaign materials 003, 033 and 035 show Cr is a strong majority scatterer (rho 42-87).
- **Gap.** No closed-shell Y-site solute has been tested.
- **Implication.** Cu is the natural closed-shell Y candidate, and it is device-relevant.

## 4. Negative or limiting evidence
- In the B2 family, every solute adds majority scattering, and the donor rule reverses at low Cu content (T59). The transfer to Heuslers may likewise fail if Z-site Ga disorder dominates: 176 showed sigma_up falling by about one third.
- The heterovalent Z-site penalty (T54) applies to the compensation.

## 5. Coverage and integrity
- **Searches.** Q578-Q596 in this block. The tandfonline and Nature publisher pages were blocked, so Europe PMC full text was used for S0006. No outage.
- **Sources used.**
  - Recent (2024-2026): S0278 (2026), S0269 (2026), S0006 (2025), S0106 (2025), S0002 (2025), S0041 (2024).
  - Foundational: S0276, S0274, S0049, S0279, S0031.
  - At least 6 independent primary studies; 6 recent.
- **Registry note (flag for review, not altered).** S0012 and S0049 refer to the same paper (Rani et al. 2018, Co2Fe1-xCrxSi; S0012 lacks the DOI). Use S0049 going forward. S0012 is kept for historical records (materials 003 onwards).
- **Next refresh due by 199**, or earlier on a family or mechanism change.

## Addendum (2026-10-06, after material 189) - T60: effective vs nominal electron count for closed-shell solutes
- 189 L21 Co2(Fe0.9Cu0.1)(Ga0.3Ge0.7), nominal 30 e: cnd 45 P_sigma 0.978, rho 9.05, Tc 1072 K, M 1.211. sigma_dn 0.052 equals the Cu-free 29.75-e control (176). The swap run gave 0.964.
- Cu stays non-magnetic in its all-Co shell, but its minority resonance sits at E_F. Ga compensation counted Cu as +3 e, yet Cu's d10 shell does not donate to the host bands, so the host is effectively hole-doped (E_F 0.015 Ry below the minority edge, swap behaviour as in sub-30-e 176).
- Implication: if the transfer is pursued, use less Ga (for example Ga0.1). Otherwise leave the transfer. B2 Fe-Co (rho, Tc) and Co2MnSi (P_sigma) fronts remain superior.

## Addendum (2026-10-06, after material 190) - T61: ordered-state near-half-metallic transport with Cu on Y
- 190 L21 Co2(Fe0.9Cu0.1)(Ga0.1Ge0.9), nominal 30.2 e: P_sigma 0.9916, rho 6.74, Tc 1051 K, M 1.235. Supported.
- The Cu minority DOS at E_F fell from 3.20 (189) to 0.91, and sigma_dn halved (0.052 to 0.027). E_F sits just below the steep minority edge (+0.01 Ry: 40.6).
- T60 confirmed: Cu needs less compensation than nominal.
- The ordered L21 ground state reaches the level of the antisite-assisted front (170/173/177 swap about 0.992 / 6.4-6.7) without a metastable state.
- Exploitation interrupt: next compare the Si-host analogue, a Cu dose series and swap robustness. The E_F window is narrow.

## Addendum (2026-10-06, after material 191) - T61 in the Si host
- 191 L21 Co2(Fe0.9Cu0.1)(Al0.1Si0.9), nominal 30.2 e: cnd 45 P_sigma 0.9895, rho 6.90, Tc 1102 K, M 1.202. Partially supported ((a) missed by 0.0005).
- The Cu resonance is cleared (0.66). E_F sits closer to the minority edge than in Ge (+0.01 Ry: 64.5 vs 40.6). The ordered state improves from 0.950 (170) to 0.9895.
- The offset is host-dependent: Si about +0.1-0.15 e, Ge about +0.2 e. Next: Al0.15 in the Si host, then close and re-broaden.
