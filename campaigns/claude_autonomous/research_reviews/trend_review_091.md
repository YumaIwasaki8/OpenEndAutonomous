# trend_review_091 - Ge-host Mn Heuslers: the Co2MnGe end member and the Mn-rich CPP-GMR route (2026-10-08 UTC)

Trigger (Section 6.1): mechanism change after T105 (Co2MnSi Fermi-level engineering closed by 238); the Ge-host Mn L21 family is the next electrode family with open questions. The ten-material refresh remains due at 241.

## 1. Re-checked campaign evidence
- Ge-containing Mn hosts were computed only as alloys: 004 Co2MnSi0.5Ge0.5 (29.0 e; a 10.77 unrelaxed): P_sigma 0.99879, rho 6.30, Tc_tc 851 K, minority DOS at E_F 1.23 (133 Co2MnSi: 0.99); 098 Co2Mn0.6Fe0.4Ge (vertex about 10.91-10.93): 0.9954 / 988 K / 9.30; 103 Co2Mn0.3Fe0.7Ge (vertex 10.91): 0.9909 / 1071 K / 8.74; 099 Ga-Ge: 0.942 / 947 K / 13.4.
- The ternary Co2MnGe end member (29 e, ordered, no CPA disorder) has never been computed, so (i) the Ge-host intrinsic rho floor, (ii) the position of E_F in the Ge-host minority gap and (iii) the Ge-host Tc level used to rank 004/098/103/099 are all inferred by interpolation.
- T104: the mean-field Tc ratio of Mn-based L21 hosts depends on Z (Si 0.92, Al 0.60); a Ge value is missing.

## 2. External evidence
- S0202 Barwal et al. 2024 (APL Materials, registry): Co2MnxFe1-xGe composition-gradient films; CPP-GMR about 38% in the Mn-rich region (x = 0.85) after 250 C annealing and about 45% with STT efficiency about 0.6 for 0.2 <= x <= 0.7 after 350 C (NIMS MDR record read, Q789).
- Q790 summary (MRS Fall 2024 abstract, page not accessible, U0191): machine-learning-guided compositional-spread films and XMCD indicate higher spin polarization in Mn-rich Co2MnGe, consistent with first-principles calculations.
- S0014 Sharma 2014, S0018 Picozzi 2004 (registry): Co2MnGe half-metal with about 0.4 eV indirect minority gap (PBE); Co antisites are the defects most harmful to half-metallicity; M = 5 muB.
- S0341 Webster 1971 (Crossref record): magnetic and chemical order in Co2Mn-based Heusler alloys (the classic measurement set; Tc values not read here). The commonly quoted Co2MnGe Tc of about 905 K is a search-summary-level lead only (U0192), so a Ge-host calibration will be reported as approximate.

## 3. Problem -> evidence -> gap -> implication
Problem: Ge-host Co2(Mn,Fe)Ge is the CPP-GMR electrode system with the most recent device optimisation (S0202), and Mn-rich compositions are reported to be favourable (U0191). Evidence: campaign Ge alloys all carry Fe or Si/Ge CPA disorder. Gap: ordered Co2MnGe parent not computed. Implication: compute L21 Co2MnGe (benchmark/parent) and then test Mn-rich Co2Mn1+xGe1-x against it.

## 4. Coverage
Searches Q788-Q791. New source S0341. Unverified U0191, U0192. Re-used S0202, S0014, S0018, S0022.

## Addendum (2026-10-08T07:48:00 UTC, after material 239) - T106: the Ge host narrows the Co2Mn minority gap
- 239 L21 Co2MnGe at 10.92 (vertex 10.911): M 5.03 (SP), minority DOS at E_F 2.27 (133: 0.99; no sub-1 window), P_sigma 0.968, rho 5.79 (lowest L21 rho), Tc_tc 771 K (Mn-Co 11.2 vs 15.6 meV in 133). Not supported (2/4). Leave condition applied: the Mn-rich Co2Mn1+xGe1-x route is not pursued (electron doping would cross the conduction edge at +0.02 Ry). Ge-host Tc ratio about 0.85 if the 905 K lead (U0192) is confirmed.

