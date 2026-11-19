# trend_review_046 - ten-material refresh (materials 130-139); T39 closed over two hosts; map for material 140 (2026-10-04)

Trigger (Section 6.1): mandatory ten-material refresh after material 139; T39 (order sensitivity of the device
compositions) closed after 138-139.

What was re-checked:
- the spintronic Pareto front (tools/pareto.R spin, 2026-10-04);
- calibration status (Tc benchmarks 132/133);
- a recent-literature probe on Co-sublattice disorder, KKR-CPA transport benchmarks and device needs
  (WebSearch + OpenAlex, from 2024-10; queries Q419-Q421, logged with material 140).

What stays unchanged: the uncalibrated front leaders are still:

| Material | P_sigma | Tc_tc (K) | rho (uOhm cm) |
| --- | --- | --- | --- |
| C1b 132/045/047 | about 0.9999 | 880-1249 | 6-14 |
| L21 133/010/009 | 0.9998-0.9999 | 908-959 | 6-10 |
| 134 CFMS | 0.994 | 1076 | 8.9 |

With the Tc calibration (calibrated Tc = Tc_tc / f; f(C1b) = 1.35, f(L21) = 0.92), the C1b Tc values shrink to about
650-925 K. The L21 Co2(Mn,Fe)Si members rise to about 1000-1200 K and become the most balanced points:
- 134: about 1170 K, rho 8.9;
- 010: about 1040 K, rho 7.3;
- 001: about 1195 K, rho 8.6.

## Block summary 130-139

| Family / topic | Materials | Result | Lesson |
| --- | --- | --- | --- |
| T36 InAs-matched Co2(Ti,Mn)Sn | 130 | P_sigma 0.81, rho 112, Tc 521 K | Ti/Mn Y-site mixing of a contrasting pair scatters strongly; closed |
| T37 C1b Mn-site Fe | 131 | P_sigma 0.994, rho 7.4 | Refutes the claimed Fe strengthening (S0206); low-contrast disorder tolerated |
| Calibration | 132, 133 | f(C1b) = 1.35 (NiMnSb 983 vs 730 K); f(L21) = 0.92 (Co2MnSi 908 vs about 985 K) | Mean-field Tc overestimates C1b and slightly underestimates L21 Co2MnSi |
| CFMS device composition | 134 | P_sigma 0.994, Tc 1076 K (about 1170 K calibrated), rho 8.9 | Front member |
| C1b Ni-rich | 135 | not_converged (30% Ni/vacancy CPA) | CPA noise floor for large vacancy fractions in C1b |
| T38 Co-free NiCrMn(Si,Al) | 136, 137 | Ferrimagnetic; Tc 1011-1288 K ordered; P_sigma -0.37/-0.49 with Ni/Cr antisites | High-Tc low-M metals, not electrodes; closed |
| T39 B2 order of device hosts | 138, 139 | CFMS: P_sigma 0.994 -> 0.992, Tc -197 K, rho x6.5. CFGG: P_sigma 0.968 -> 0.995, Tc -120 K, rho x4 | Y/Z (B2) disorder never lowers bulk P_sigma; costs rho and some Tc |

## Method-map additions (130-139)
1. Calibration: f(C1b) = 1.35 and f(L21) = 0.92 (calc/exp, mean-field tc mode). Apply them only within the
   prototype class; B2 and Y-type remain uncalibrated.
2. Disorder rule, refined over 130/131/136-139:
   - Bulk P_sigma survives disorder when either the mixing pair has low potential contrast (Mn/Fe, 131/134), or the
     minority states at E_F are heavy and already damped.
   - Strong sp-d contrast on the merged B2 site can *raise* P_sigma (139) by localising dispersive minority
     carriers, at the cost of a higher rho.
   - High-contrast TM pairs on gap-carrying tetrahedral sites (Ti/Mn 130, Ni/Cr 136/137) destroy both.
3. B2 order energetics: E(B2)-E(L21) is +3.0 mRy/f.u. for CFGG and +8.2 for CFMS, consistent with the easier B2
   formation of Ga/Ge hosts.
4. Large-vacancy CPA in C1b (30%) fails to converge within 5 retries (135); keep vacancy fractions small (048: 5% Mn).
5. Resistivity is still uncalibrated. Campaign rho values are 0 K residual, Kubo-CPA values.
   - S0223 (Shinya 2020 APL, abstract): KKR-CPA + Kubo-Greenwood reproduces the measured temperature-dependent
     resistivity of Co2MnSi only after adding phonon displacements, local-moment disorder and Mn-Co antisites.
   - So the campaign's clean-limit rho (133: 6.3) is a lower bound of real films, and relative rankings within a
     prototype are the meaningful use.

## Recent research / device-need probe (2024-10 to 2026-10)
- S0145 Sakuraba et al. 2026 J. Phys. D 59, 253003 (review, abstract): half-metallic Heusler alloys deliver
  outstanding MTJ, CPP-GMR and STO performance in vertical devices; the remaining challenges are interface and
  integration issues. This confirms that device emphasis is on Co2-based full Heuslers.
- S0009 Zhou et al. 2025 STAM (abstract, reused): ANE/AMR of Co2FeSi films indicate U_Co of about 1-2 eV. PBE
  (U = 0) misplaces E_F in Fe-rich Co2 hosts. This is consistent with the campaign's recurring PBE edge placement
  (042, 064, 134) and is a standing limitation of every Fe-rich P_DOS value.
- S0095 Bhat et al. 2025 JAP (abstract, reused): order lowers damping and enhances half-metallicity in
  off-stoichiometric CFGG films.
- S0106 Barwal et al. 2025 Sci. Rep. (abstract, reused): CFGG as an STT free layer and in CoFe/CFGG injection
  layers.
- S0221 Li et al. 2013 APL (abstract): L21 CFGG bulk beta 0.93 (10 K), 0.83 (RT).
- Foundational, Co-sublattice disorder: S0048 Hasnip et al. 2014 Materials 7, 1473 (abstract, full text in PMC).
  In DFT+U, Co<->Fe/Mn and Co<->Si swaps are always detrimental to the polarization at E_F (sign change possible).
  S0219 finds B2-type mixing the most likely defect.
- Snippet-only (U0110, plus the Q419 summary): Fe-on-Co disorder in CFGG has a lower formation barrier than Ga/Ge
  on Co. Not verified; not used as evidence.

## Research problem -> evidence -> gap -> implication
Problem: device experiments attribute the gain from L21 order to better bulk/interface spin asymmetry (S0218, S0221,
S0095). The campaign finds B2 Y/Z disorder harmless or beneficial for bulk P_sigma (138, 139).

Evidence: DFT+U shows that Co-sublattice antisites are the harmful defect (S0048, S0219), and off-stoichiometric
CFGG films are where order matters most (S0095).

Gap: neither the campaign nor the verified literature gives bulk transport polarization, rho or Tc for Fe-on-Co (or
Co-on-Fe) antisites in CFGG/CFMS. DOS-level DFT+U results cannot answer this, because heavy in-gap states may not
conduct (the 124/125 decoupling).

Implications for material 140 (evaluated in its decision gate, not pre-selected here):
(a) an off-stoichiometric CFGG with Fe on the Co sublattice, i.e. Co2-xFe1+x(Ga,Ge), which is a new composition and
    therefore a new material, testing the Co-site defect in transport;
(b) an equivalent Co-site test in CFMS;
(c) an exploration outside Co2-based Heuslers to restore family diversity. Since 120 the campaign has stayed mostly
    in Heuslers. Families still open include L12/A1 soft-magnetic and Mn-based tetragonal PMA alloys (113/114 tau-MnAl
    lines). They need a stated question.

Any Co-site follow-up must use the 042-compatible lattice protocol (scan) and the fcc 4-site cell.

Sources: S0145, S0009, S0095, S0106, S0221, S0048, S0219, S0223 (new), S0218; U0110. Coverage: 8 verified sources,
of which 6 are primary research; 4 are from the last 24 months (S0145, S0009, S0095, S0106). All are abstract-level
except S0048 (PMC full text available, abstract read).
