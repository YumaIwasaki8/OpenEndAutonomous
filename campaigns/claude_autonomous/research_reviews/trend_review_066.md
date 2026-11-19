# trend_review_066: Return to the B2 Fe-Co closed-shell front (high-M/Tc corner) after closing the Heusler transfers (2026-10-06 UTC)

**Trigger (Section 6.1):** a family change from L21 Co2MnSi (193-194) back to B2 Fe-Co. This also covers the 185-194 block, ahead of the refresh due by 203.

## 1. Block summary 185-194 (key values; cnd 60 for B2 and cnd 35/45 for L21)

| ID | Material | P_sigma | rho (uOhm cm) | Tc (K) | M (muB/atom) | Role |
| --- | --- | --- | --- | --- | --- | --- |
| 185 | B2 Co50Fe45Cu2.5Zn2.5 | 0.9962 | 5.13 | 1754 | 2.07 | Campaign P_sigma maximum (front) |
| 186 | B2 Cu3.75Zn1.25 | 0.9935 | 4.43 | - | - | Front |
| 187 | B2 Cu2.5Ga2.5 | 0.9945 | 7.37 | - | - | sigma_dn floor 0.016; donor majority penalty |
| 188 | B2 Cu1.25Zn1.25 | 0.9832 | - | - | - | Overshoot at low Cu (T59) |
| 189 | L21 Co2(Fe0.9Cu0.1)(Ga0.3Ge0.7) | 0.978 | - | - | - | Over-compensated (T60) |
| 190 | L21 Co2(Fe0.9Cu0.1)(Ga0.1Ge0.9) | 0.9916 | 6.74 | 1051 | - | Ordered-state front (T61) |
| 191 | L21 Co2(Fe0.9Cu0.1)(Al0.1Si0.9) | 0.9895 | 6.90 | 1102 | - | |
| 192 | L21 Al0.15 | 0.9879 | 8.06 | - | - | Al majority penalty |
| 193 | L21 Co2(Mn0.9Cu0.1)Si | 0.9859 | - | 771 | 1.12 | Cu in-gap states (T62) |
| 194 | L21 +Fe0.1 | 0.9883 | - | 828 | - | Gap states intrinsic |

**Mechanism status:**
- T55-T59 (closed-shell solutes in B2 Fe-Co) are mapped at 5% total solute and in the 2.5% Cu-only case (181: 0.987 / 4.26 / 1812 K / 2.18).
- T60-T62: in Heuslers, Cu is useful only where E_F can sit well above its minority resonance (Co2FeZ, not Co2MnSi).

## 2. Re-checked device evidence
- **S0106** (Barwal et al., Sci. Rep. 2025; full text now read via Europe PMC, PMC12804677) gives the verified annealing behaviour of CoFe/CFGG spin-injection layers:
  - "The decrease at Tp = 500 C might be related to the interdiffusion at the CoFe/CFGG interface";
  - 450 C gives the lowest critical current;
  - the anneal was shortened to 5 min "to minimize interfacial interdiffusion";
  - a 6 nm CoFe layer is used.
  - This resolves the earlier unverified lead U0139 and confirms that interdiffusion is a recognised bottleneck in Fe-Co/Heusler stacks.
- **S0041** (2024, full text) and **S0279** (2005): CoFe layers with about 50% Fe are standard in CPP-GMR electrodes.
- **New search Q616** found that B2 order raises spin polarization and CPP-GMR output in Heusler films. FeCo insertion layers can lower the Heusler ordering temperature to about 250-280 C, the practical range for read-head processing. These were patent/abstract-level hits, not opened (no source minted).

## 3. Research problem -> evidence -> gap -> implication

**Problem.** The B2 Fe-Co closed-shell front is the campaign's best high-Tc/low-rho region. Its high-M/Tc corner (dilute solute) is represented only by the Cu-only 181 (P_sigma 0.987).

**Evidence.**
- 184: Zn alone at 5% gives P_sigma 0.9953 / 5.83 / 1770 K / 2.08. It has no Cu resonance, Zn's deep d10 band adds no minority states at E_F, and sigma_dn is 0.0176.
- 188: with Cu present at low dose, Zn's extra electron pushes E_F up the Fe minority edge (T59). Whether Zn alone at low dose suffers the same overshoot is untested.

**Gap.** Zn-only at 2.5% (the 181 analogue) is uncomputed. It is the candidate for a high-M (about 2.18), high-Tc (about 1800 K) point with P_sigma about 0.99 and rho about 4.5. Such a point would dominate 181.

**Implication.** Compute B2 Co50Fe47.5Zn2.5 (A Co / B Fe0.95Zn0.05). This also discriminates the T59 overshoot (E_F shift by valence) from a Cu-specific effect: Zn alone has no resonance to clear, so any sigma_dn rise relative to 184 would come from E_F/edge physics alone.

## 4. Negative or limiting evidence
- Zn volatility and solubility remain unverified (U0137).
- B2 order is required (183).
- Interdiffusion at Fe-Co/Heusler interfaces is real (S0106) but concerns interfaces, not bulk solutes.

## 5. Coverage
- **Searches:** Q616 plus the re-checks above.
- **Sources:** S0106 (2025 full text), S0041 (2024 full text), S0269 (2026), S0203 (2025), S0276, S0274, S0279, S0031.
- **Counts:** at least 6 independent primary studies; 4 recent.
- **Next refresh** due by 204, or earlier on a family change.

## Addendum (2026-10-06 UTC, after material 195) - T63: dose threshold for closed-shell solutes in B2 Fe-Co
- 195 B2 Co50Fe47.5Zn2.5: cnd 60 P_sigma 0.9765, rho 4.73, Tc 1816 K, M 2.188. Not supported; sigma_dn 0.108.
- At 2.5% total dose, minority DOS at E_F rises with solute valence: Cu 9.60 (181) < Cu/Zn 9.97 (188) < Zn 10.16 (195); P_sigma 0.987 > 0.984 > 0.976. T59 is confirmed without Cu.
- At 5% dose, E_F sits in the minority dip (184: 5.94). High P_sigma needs about 5% closed-shell solute; the dilute high-M/Tc corner is closed.
- Implication: the B2 front (180/186/185/184) is final for discovery; remaining checks are robustness for the final ranking. Broaden the family at 196 (trend refresh required).
