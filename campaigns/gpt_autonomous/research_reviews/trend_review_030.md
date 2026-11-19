# trend_review_030 — Disorder robustness must be tested in transport, not inferred from DOS

Date: 2026-09-28 UTC

## Trigger

Material 098 separated chemical ordering from magnetic stability in V2FeAl. The 25%XA production state converged to 0.8455 muB/f.u., P_DOS=-0.0085, P_sigma=-0.2413, rho=136.81 micro-ohm cm and Tc=101.99 K, while an ordered-XA seed with robust opposing V moments collapsed to a nonmagnetic zero-field state. The ordered control was energetically preferred, so chemical-order energetics and magnetic-state fidelity are demonstrably different questions in this workflow.

## Research problem -> evidence -> gap -> implication

1. **Disorder-robust half-metallicity.** S0225 reports synthesized FeMnVAl with the experimentally inferred Type-2 arrangement Al@4a, V@4b and 50:50 Fe/Mn on both 4c/4d. Its DFT DOS polarization changes only from 92.4% ordered to 90.4–90.5% disordered, with a calculated disordered moment near -0.91 muB/f.u.; experiment gives 0.84 muB/f.u. and Tc=213 K. However, DOS polarization is not velocity-weighted current polarization. **Implication:** use the exact measured CPA disorder and make P_sigma, local-moment survival and Tc the decisive observables.

2. **Matched campaign comparator.** S0122 and material 047 provide the Ga analogue FeMnVGa with the same 50:50 Fe/Mn disorder. Material 047 reproduced robust ferrimagnetic moments and Tc=334.7 K but found P_DOS=-0.8538 and P_sigma=+0.0958, proving that large DOS polarization need not yield a polarized current. **Implication:** FeMnVAl is a controlled Z-site Al/Ga comparison, not an isolated literature benchmark.

3. **Current device trend.** S0226 (Toyama et al., 2025) uses composition-spread Co2MnSi films, HAXPES, DOS and anisotropic magnetoresistance to locate the best half-metallic composition experimentally. The recent trend is toward directly resolving composition/disorder sensitivity rather than treating an ideal stoichiometric band gap as sufficient. **Implication:** prioritize experimentally specified disorder and keep device claims conditional on transport polarization and interfaces.

4. **High-Tc alternative.** S0227 reports synthesized CoFeRuSn with small D03 disorder, 4.15 muB/f.u. and soft ferromagnetism above room temperature; newer calculations predict a high transition scale. The exact disorder fraction/site map is not sufficiently resolved for a clean CPA benchmark, and 25 at% Ru raises cost/scarcity concerns. **Implication:** retain it as a high-Tc finalist but defer until a defensible occupancy model is available.

5. **Return to an old Pareto branch.** Materials 027/028 in Co2Mn0.8Fe0.2Sn1-xSbx already established P_sigma>=0.995, rho about 12 micro-ohm cm and Tc about 910 K, and the local sequence was deliberately stopped after the nearest neighbor failed to improve the Pareto front. **Implication:** do not reopen it without new composition-specific evidence; use it as the performance comparator for FeMnVAl.

## Decision consequence

Select disordered FeMnVAl as material 099. It directly tests whether a published disorder-robust DOS state also survives zero-field AkaiKKR and carries spin-polarized current. The stopping rule is one opposed seed, one zero-field release and eligible properties; an ordered Type-2 control is reserved only if the released state creates a bounded contradiction that cannot be interpreted against material 047 and S0225.

Sources: S0225, S0122, S0226, S0227; campaign materials 047, 027, 028 and 098.
