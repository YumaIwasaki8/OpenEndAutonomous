# Trend Review 033 — Experimentally quantified disorder after the Co–Ru–Mn–Si branch

Created for material 109 after material 108 closed the Ru-dose crossover. Scope: experimentally realized disordered Heuslers with explicit occupancy/prototype mappings, recent transport evidence, and transition-temperature constraints suitable for AkaiKKR CPA.

## Research problem → evidence → gap → calculation implication

1. **A2 disorder can enhance magnetization while destroying ideal half-metallicity.** Ahmad et al. 2025 (S0235) report stoichiometric Co2FeAl nanoalloy in the A2 phase at 5.72 Å, with about 6.5 μB/f.u., Tc about 1262 K, and room-temperature GMR. Their disorder calculations show polarization falling from the ordered limit to about 42% at 25% and 9.43% at 50% A2 disorder. A one-site bcc CPA calculation is therefore an exact disorder-topology stress test: it should reproduce robust ferromagnetism/high Tc but need not preserve high DOS/current polarization.
2. **Ordered and weakly disordered Co2FeAl evidence is not interchangeable with full A2 disorder.** Miao et al. (S0001) directly measured high spin polarization in Co2FeAl thin films, while the 2025 nanoalloy work attributes dramatically different moment/transport behavior to A2 disorder. AkaiKKR must model the reported A2 topology rather than transfer ordered-film polarization to it.
3. **Recent Co-site substitution work shows order and composition co-evolve.** Bhat et al. 2025 (S0059) report Ti-substituted Co2FeAl changing from partially disordered B2 at low Ti to highly ordered L21 at higher Ti, warning that a composition trend cannot be interpreted independently of disorder state. The present decision holds composition fixed and tests disorder explicitly.
4. **Quantified quaternary disorder can preserve DOS polarization but may fail the thermal target.** Gupta et al. (S0122) report FeMnVGa with Fe/Mn 50:50 on the tetrahedral sites and calculated polarization 81.3%, but experimental Tc near 293 K. It is an important disorder-tolerance comparator, not the best immediate high-temperature candidate; it was already screened as material 047.
5. **The completed Ru series establishes why exact occupancy matters.** Materials 104–108 show that high DOS polarization alone did not guarantee high current polarization: x=1 CoRuMnSi had P_sigma 0.244/Tc 485.8 K, whereas low-Ru x=.125 reached P_sigma 0.999824/rho 19.17/Tc 853.2 K. This motivates selecting a new family only when its disorder topology is experimentally explicit and testing both DOS and Kubo current.
6. **Disorder-enabled device claims remain interface- and microstructure-dependent.** Co2FeAl A2 nanoalloy GMR and thin-film spin polarization are different observables from bulk CPA P_sigma. The current calculation can screen disorder-limited electronic, exchange and bulk-current behavior, but not nanoparticle boundaries, junction interfaces, or device GMR.

## Coverage and limitations

Five primary records were rechecked: S0235 (2025 exact Co2FeAl A2 nanoalloy), S0001 (2018 Co2FeAl thin-film polarization), S0059 (2025 Ti-substituted Co2FeAl order/composition trend), S0122 (2023 FeMnVGa quantified disorder), and S0233 (2020 Ru-series comparator). Two are within the preceding 24 months. The precise atom-by-atom randomness of the experimental A2 nanoalloy is inferred from diffraction and modeled disorder fractions; a one-site single-site CPA is the fully random A2 limit and may not reproduce nanoscale clustering, boundaries, GGA+U, or finite-temperature transport.

## Decision implication

Select stoichiometric Co2FeAl in the fully random A2/bcc CPA limit at the reported 5.72 Å lattice. Freeze the expectation of strong ferromagnetism/high Tc but degraded polarization; require zero-field release and full DOS/exchange/Kubo properties. Compare the calculated primitive-cell moment per site only after converting to the four-atom formula-unit basis, and do not call agreement with a nanoparticle experiment direct.
