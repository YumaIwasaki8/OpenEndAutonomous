# trend_review_004 — interpretation challenge: sp-additive scattering ranking in bcc FeCo (2026-09-28)

Trigger: Section 6.1 "result that challenges the existing interpretation". Material_012 (Fe0.63Co0.27Si0.10)
gave rho 31.9 uOhm cm vs 17.4 for the Al analogue (material_011) at equal moment (2.007 vs 2.006 muB/atom),
confirmed by a same-lattice control (32.4). trend_review_003 Part A had carried forward the Heusler-derived rule
"larger valence contrast (Al) scatters more than Si"; this rule is refuted for the bcc FeCo host.

## What was re-checked
- T3 disorder scattering (trend_review_003 Part A): the Heusler ranking (Al > Si as Z-site scatterer,
  materials 002/009/010) remains valid for that host, in which E_F lies in a minority gap and the only carriers
  are majority states. In bcc FeCo, both spin channels carry current at E_F (sigma_dn ~0.14-0.16 a.u. is
  not negligible) and the majority carriers are s-p-d hybrids at the top of a nearly full majority d band.
  The ranking is therefore host- and carrier-specific. Unchanged: residual rho is set by the scattering
  potential contrast seen by the dominant carriers.
- T6 soft magnets (trend_review_003 Part B): unchanged research problem (Ms vs rho trade-off, S0024, S0025).
  New device-side context: Si/Al additions to FeCo reduce anisotropy and magnetostriction and raise rho, and
  combined Al+Si FeCo films show low coercivity/damping but lower Ms than Fe-Co-Al (search record, AIP Advances
  2023 / JMMM 2020 abstracts not opened; U0017). Fe-Co-Ti-Ge dual-phase (A2 + L21) alloys reach 202-252 uOhm cm
  with Tc > 1000 K (JALCOM 2023 snippet, publisher 403; U0016) - i.e. Ge is an active research additive for
  high-resistivity FeCo-based soft magnets, though the high rho there is microstructural (two-phase).

## Mechanism evidence (new)
- Two-current conduction with spin mixing in Fe- and Ni-based dilute alloys: impurity scattering is
  spin-dependent and each impurity has its own rho_up/rho_down ratio (S0028 Fert & Campbell 1976, abstract via
  IOP DOI page; S0029 Campbell, Fert & Pomeroy 1967, arXiv abstract). This provides the verified framework for
  why different sp impurities can rank differently in different hosts; the tabulated per-impurity values could
  not be accessed (Cornell PDF certificate error; arXiv PDF image-only) - no numerical comparator taken.
- First-principles Kubo-Greenwood residual resistivity (LSMS vs KKR-CPA) of bcc Fe-9 wt% Si (about 16.5 at.% Si):
  experiment (room temperature) lies between LSMS bounds; KKR-CPA and LSMS lower bound underestimate the RT value
  (S0030 Raghuraman et al. 2023, arXiv HTML Fig. 6; lower-bound fit extrapolates to ~98 uOhm cm in the stated fit).
  This establishes that CPA gives physically sensible, somewhat low residual values for Fe-Si.

## Unresolved gap -> implication
- Is the larger Si scattering a valence-count effect (Si 4 vs Al 3 sp electrons, closer to filling the host
  majority sp-d hybrid) or a level-depth/size effect (Si 3p deeper/more compact than Al 3p)? An isoelectronic
  heavier analogue (Ge, 4 valence electrons, shallower 4p, larger size) discriminates the two: rho_Ge ~ rho_Si
  favours valence count; rho_Ge ~ rho_Al favours level depth. Mixed Al+Si additivity and P (5 e) are the
  next-ranked tests. AkaiKKR-CPA evaluates rho, M and Tc directly; coercivity/magnetostriction remain outside scope.

## Conflicts / cautions
- A patent heuristic (U0015, unverified) weights Al ~1.15 x Si per wt% in Fe-Cr heating alloys (finite T), which
  per atom would favour Al - opposite to our CPA result; different host and temperature, so not a verified conflict.

## Recent-coverage statement
Recent (<= 24 months) verified: S0024 (2025), S0027 (2024). S0030 (2023) is slightly older than 24 months.
The 2023 AIP Advances Si/Al-in-FeCo paper and the 2023 JALCOM Fe-Co-Ti-Ge paper were not accessible (leads).

## Sources (stable IDs)
S0024, S0025, S0027, S0028 (new), S0029 (new), S0030 (new); leads U0016, U0017.
