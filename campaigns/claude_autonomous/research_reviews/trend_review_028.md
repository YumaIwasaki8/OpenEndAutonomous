# trend_review_028 - family change: Ni-Mn-Ga magnetocaloric Heuslers (T25 opened) (2026-10-01)

Trigger (Section 6.1): the search changes alloy family, target property and application. It moves from Co2(Mn,Fe)Z
spin-polarized electrodes (T21/T24, front 010 - 098 - 103 - 075, exploitation discharged at 103) to Ni2MnGa-based
ferromagnetic shape-memory / magnetocaloric alloys. The target becomes a Curie temperature placed near room temperature
rather than maximized. Re-checked: the electrode front and method map in trend_review_027 are unchanged by this move.
The next ten-material refresh is still due after material 109.

## T25 - Room-temperature magnetocaloric Ni2(Mn,M)Ga

Research problem: solid-state magnetic refrigeration needs a large magnetic entropy change at about 300 K. In
Ni2MnGa, the first-order martensitic transition (TM) and the second-order Curie transition of the austenite (TC) are
separated. The largest effects occur when the two coincide (a coupled magnetostructural transition).

Evidence:
- S0134 (Webster et al. 1984, record) is the foundational structural and magnetic study of Ni2MnGa. The commonly
  quoted values (TC 376 K, 4.17 muB/f.u.) are snippet-level only and recorded as U0077.
- S0129 (Stadler et al. 2006, abstract): Ni2Mn1-xCuxGa shows a maximum entropy change of about 64 J/kg K at 308 K for
  5 T, and the transition temperature can be tuned by composition. The specific x = 0.25 coincidence is snippet-level
  (U0078).
- S0131 (Khan et al. 2007, abstract) uses Ni2Mn0.75Cu0.25Ga as the parent of Fe- and Ge-doped variants. Fe on the Mn-Cu
  subsystem lowers the magnetostructural transition and Ge raises it.
- S0130 (Sokolovskiy et al. 2013, abstract): ab initio exchange plus Monte Carlo finds that Cu weakens the Mn-Ni
  interactions and changes the Mn-Mn interactions non-monotonically. The calculated entropy change for x = 0.25 was
  much smaller than earlier experimental reports, while the calculated adiabatic temperature change matched direct
  measurements. This is conflicting evidence on the size of the effect.
- S0132 (Segui et al. 2021, abstract): atomic order, controlled by heat treatment, shifts both transformation
  temperatures upward. Ordering kinetics include a Cu-specific process (activation energy 1.35 eV).
- Recent work (S0133, Tiwari et al. 2025, J. Mater. Chem. C; abstract): CALPHAD-assisted composition selection in
  Mn-rich Mn-Ni-Ga alloys for room-temperature magnetocalorics, with first-principles validation.

Unresolved gap: there is no verified same-method (KKR-CPA mean-field) calibration of how well TC of Cu-substituted
austenite is placed. The local method map shows family-dependent mean-field TC bias. For example, the 102 benchmark
underestimated TC by 40% because Fe on a tetrahedral site was quenched, so a Ni-based host needs its own calibration. TM, entropy change and martensite properties
cannot be calculated with cubic CPA.

Implication: the first T25 material should be the composition at the experimental coincidence point (x = 0.25), with
Cu modelled as CPA disorder on the Mn (Y) sublattice. TC_tc and the Mn/Ni moments are the CPA-accessible observables.
The test is whether the austenite TC lands within a frozen window around about 308 K, given the Cu-induced weakening of
Mn-Ni exchange reported in S0130. If the mean-field bias is large, a ternary Ni2MnGa benchmark is the registered
follow-up.

Stopping rule for T25: at most three materials unless TC placement is reproduced within about 20%. Leave the family if
the method cannot rank TC shifts reliably.

Limitations: every T25 source above is abstract-only or a database record, and the experimental numbers at x = 0.25
are snippet-level. The 2025 source is about Mn-rich Mn-Ni-Ga, not Cu substitution.
