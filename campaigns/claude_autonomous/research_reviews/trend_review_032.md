# trend_review_032 - family change: T28 closed (method-limited Tc); T29 tetrataenite-type L1_0 Fe(Ni,Co) opened (2026-10-03)

Trigger (Section 6.1): T28 (L1_0 Mn(Al,Ga) with antisite Mn, 113-114) closes, and the search changes alloy family
(Mn-based ferrimagnetic to Fe-Ni ferromagnetic L1_0) while keeping the application (rare-earth-free permanent magnets).
The next ten-material refresh is still due after material 119.

## T28 closure (113-114): what was learned
| material | B site | M (muB/cell) | Mn(A) / Mn(B) (muB) | in-plane J Mn(A)-Mn(A) (meV) | Tc_tc / Tc_j (K) |
|---|---|---|---|---|---|
| 113 | Al0.60Ga0.25Mn0.15 | 1.96 | +2.51 / -3.32 | -3.65 | 245 / 333 |
| 114 | Ga0.75Al0.10Mn0.15 | 2.00 | +2.57 / -3.36 | -7.96 | 129 / 261 |

What was reproduced:
- The antiparallel antisite Mn is the ground state, but it is reachable only by seed-release.
- Its moments are close to neutron values (S0149: 2.45(3) / about 3 muB).
- Ms of Mn1.15Ga agrees within 1% (S0150).

What failed:
- Mean-field Tc is far below experiment, and the Al->Ga lever goes the wrong way: the in-plane AFM shell
  strengthens with Ga.

Diagnosis, re-checked against local records:
- This is the same method limit already recorded in the D022 calibration. 067 Mn3Ga gave Tc_tc 365 K against
  >730 K measured (S0075).
- 066/067 established that collinear mean-field CPA Tc underestimates frustrated Mn ferrimagnets by >= 50%.
- That lesson should have been carried into the T28 opening (trend_review_031). It is recorded here as a correction.

T28 therefore closes under its stopping rule:
- The Tc trend is not reproduced.
- A third material would only re-measure a known method limit.

Durable T28 findings (calculated):
- Antisite-Mn moments and Ms are quantitatively reliable in KKR-CPA.
- Tc for antisite-frustrated Mn-rich L1_0 phases is not.

## T29 - Tetrataenite (L1_0 FeNi) with ternary Co: Ms and Tc versus chemical order

Research problem:
- L1_0 FeNi is the leading rare-earth-free magnet candidate made of abundant elements.
- Its limitation is kinetic: the chemical order is hard to reach (order-disorder near 593 K, snippet-level).
- Ternary additions and partial order change Ms, Tc and Ku. Which of these the method can evaluate decides
  usefulness.

Evidence (verified at abstract or record level):
- S0154 (Lewis et al. 2014, JPCM): meteoritic tetrataenite (about Fe55Ni44); Tc >= 830 K; RT coercivity
  95.5 kA/m; theoretical (BH)max > 335 kJ/m^3.
- S0151 (Izardar & Ederer 2020, PRM): first-principles; magnetic order strongly affects the chemical order-disorder
  temperature; conversely chemical order strongly enhances the magnetic Tc; MAE robust to slight disorder.
- S0152 (Izardar & Ederer 2022, PRB): disorder spreads the Fe-Fe NN coupling to about 5-37 meV (27 meV ordered);
  the variation lowers Tc by about 10% relative to the average-coupling model. This bears directly on CPA (average)
  Tc.
- S0153 (Kojima et al. 2014, JPD): Co added to L1_0 FeNi films on Fe layers, Ni layers, or both. Ku is not reduced
  for <= 10% Co on Ni layers, although the order parameter falls. Co on Fe layers lowers both S and Ku.
- S0155 (Zine et al. 2024, SSC; recent): DFT of Co-doped L1_0 FeNi; Co modifies moments and stability; positioned
  as a RE-free magnet. The Ni-site Ms enhancement is snippet-level only (U0087).
- S0156 (Qiao et al. 2023, JMMM): SQS study of moments and anisotropy versus the L1_0 order parameter in FeNi and
  Fe2Ni2N.
- S0157 (Hernando et al. 2026, Sci Rep; recent): in meteoritic FeNi-based nanocrystals the high coercivity comes
  from shape anisotropy and magnetic isolation, not from the L1_0 order itself. This is a caution against equating
  L1_0 order with coercivity.

What CPA can and cannot evaluate:
- Can: Ms and site moments, mean-field Tc for this unfrustrated ferromagnet (method calibrated as reliable for
  FM hosts: 105 Ni2MnGa -2%, 068 Sendust Ms), and the Tc/Ms response to the L1_0 order parameter through CPA
  occupancies.
- Cannot: MAE/Ku (no SOC in SRA), the kinetics of ordering, or coercivity (microstructure).

Unresolved gap:
- A same-method, quantitative map of how Ni-layer Co and partial chemical order trade off Ms and Tc.
- This matters because Kojima's films keep Ku while the order falls.

Implication for the next calculation:
- Fe(Ni0.9Co0.1) L1_0 (Fe0.5Ni0.45Co0.05), fully ordered, with a registered same-composition partial-order
  internal run.

Stopping rule for T29:
- At most three materials unless a Ms/Tc gain over the binary L1_0 benchmark survives partial order.
- No MAE claims.

Limitations:
- All evidence is abstract- or record-level.
- The tetrataenite lattice and c/a are not from a verified source in this review (assumption, documented in the
  decision).
- Tc of ordered tetrataenite is a lower bound (it disorders on heating).
