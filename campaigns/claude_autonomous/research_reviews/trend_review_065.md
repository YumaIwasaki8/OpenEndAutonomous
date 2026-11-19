# trend_review_065: Low-magnetization, high-polarization layers for STT-MRAM, and transfer of the closed-shell Y-site rule to the true half-metal Co2MnSi (2026-10-06 UTC)

**Triggers (Section 6.1):** a change of target application (low-Ms STT free layers) and of host family (Co2MnSi). The Cu-on-Y transfer family (189-192) is closed. This review is written before material 193. The ten-material refresh due by 199 is satisfied by this review together with trend_review_064.

## 1. What was re-checked and what changed
- **Device trend (new evidence).** S0282 (Garg et al., Nature Nanotechnology 20, 360 (2025); Crossref abstract): ferrimagnetic Heusler Mn3Ge storage layers in MTJs switch with nanosecond write pulses at a write-error rate of 1e-7, with 87% TMR at room temperature. The authors attribute the low switching currents to low magnetization, a route to scaling MRAM beyond ferromagnetic memory layers.
- **Heusler STT background (re-checked).** S0002/S0106 (2025): the CFGG low-damping/high-asymmetry route to lower the STT critical current. S0278 (2026): fully spin-polarized current in Co2MnSi films. S0006 (2025): composition-optimised Co48Mn27Si25.
- **Mn-site substitution in Co2MnSi (new source).** S0283 (Burzo et al., PRB 80, 214422 (2009); arXiv abstract): Ho on Mn sites preserves half-metallicity, while Ho on Co sites puts states into the minority gap. This is precedent that the Mn (Y) site tolerates foreign atoms without gap closure.
- **Campaign facts carried forward (unchanged, re-checked).**
  - Co2MnSi-type points: 133 Co2MnSi 0.99994 / Tc 908 K / M about 1.25; 010 Co2Mn0.9Fe0.1Si 0.9998 / 7.29 / 959 K; 086 Co48Mn27Si25 0.9996 / 871 K.
  - Low-M XA class (096: Mn2Co(Al0.9Si0.1) 0.958 / 361 uOhm cm / 864 K / M 0.52) is limited by rho > 200 uOhm cm.
  - D022 Mn3(Ga,Ge) is method-limited (Tc 365-384 K vs > 730 K measured; 066/067).

## 2. Trends: research problem -> evidence -> gap -> implication

### A. Lower Ms at high spin polarization for STT layers
- **Evidence:** S0282 (2025: Mn3Ge, low M gives fast, low-current STT); S0106/S0002 (2025: low damping and spin asymmetry in CFGG).
- **Gap:** cubic, method-reliable Heuslers in the campaign either have high M (Co2FeSi 1.25-1.32 muB/atom; B2 Fe-Co 2.1) or high rho (XA Mn2CoAl class). No cubic point combines M below about 1.0 muB/atom, P_sigma >= 0.99, rho below 20 and Tc above 800 K.
- **Implication:** dilute the magnetic Y site of a robust half-metal with a closed-shell, non-magnetic solute. This lowers M roughly linearly. T55/T60/T61 show that Cu in an all-Co shell stays non-magnetic, but its minority resonance must lie below E_F.

### B. Closed-shell Y-site solutes in Heuslers (campaign mechanism, T60/T61)
- **Evidence:** 189-192 (Co2Fe(Ga,Ge)/(Al,Si) hosts). With effective-count compensation, Cu on Y gives ordered-state P_sigma of 0.990-0.992. With over-compensation, the Cu minority resonance sits at E_F (0.978).
- **Gap:** all tested hosts had E_F at the minority conduction edge (30-e Co2FeZ). In Co2MnSi, E_F lies inside a real minority gap (S0278 current fully polarized; campaign 133 P_sigma 0.99994).
- **Implication:** Cu on the Mn site tests whether a closed-shell solute keeps a true half-metal half-metallic (the resonance below the gap) and how M scales. Cu adds electrons (nominal +4 vs Mn, effective fewer, T60). In Co2MnSi, E_F sits low in the gap, so there is headroom for added electrons before the conduction edge. Hence no compensation is needed for the first point.

### C. Negative or limiting evidence
- Antisites (Co on Mn) are detrimental in Co2MnSi (search summary in Q610; S0283 shows Co-site substitution is detrimental). The calculation assumes Cu stays on Mn sites.
- T59/T61: extra electrons can push E_F onto the minority edge; Cu's resonance can land in the gap.

## 3. Coverage and integrity
- **Searches:** Q608-Q611 (compensated ferrimagnets and MRG, low-Ms STT Heuslers 2025, Co2Mn1-xCuxSi prior art, Mn-site substitution).
- **New sources:** S0282 (2025, Nature Nanotechnology; Crossref abstract) and S0283 (2009, PRB; arXiv abstract).
- **Reused sources:** S0278 (2026), S0006 (2025), S0106 (2025), S0002 (2025), S0281, S0011.
- **Counts:** at least 6 independent primary studies; 4 recent (2025-2026).
- **No prior art** was found for Cu on the Mn site of Co2MnSi (Q610).
- **Next refresh** due by 203, or earlier on a family or mechanism change.

## Addendum (2026-10-06 UTC, after material 193) - T62: Cu on the Mn site of Co2MnSi
- 193 L21 Co2(Mn0.9Cu0.1)Si: P_sigma 0.9859, rho 9.61, Tc 771 K, M 1.123 (4.49 muB/f.u.). Not supported.
- M falls by dilution and does not follow Slater-Pauling. The Cu minority resonance sits inside the gap at E_F (Cu minority DOS 7.0), and the minority minimum lies 0.01 Ry above E_F.
- Mn-site tolerance is solute-specific (Ho preserves the gap, S0283; Cu does not).
- Implication: a donor such as Fe on the Mn site (010-type) could raise E_F above the Cu resonance while keeping M low. One mechanism-guided follow-up is justified.
