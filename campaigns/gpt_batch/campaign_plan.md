# Fixed 300-material campaign plan

Campaign `akaikkr_web300_20261008` / set `web300_fixed_v1`. Evidence cutoff: `2026-10-08T07:58:20Z`.

## Portfolio and order

The frozen queue contains exactly 300 distinct composition+prototype identities in this order: A1 random solutions, A2 random solutions, B2 sublattice-ordered alloys, C1b half-Heuslers, D03 Fe-rich alloys, L12 ordered alloys, L21 full Heuslers, and XA inverse Heuslers. Allocation: A1=45, A2=45, B2=40, C1b=40, D03=35, L12=35, L21=35, XA=25. The order groups planned composition ladders so each family contrast has a predeclared partner; calculation outcomes cannot change membership, hypotheses, or order.

The portfolio deliberately balances low-cost Fe/Co/Ni-centered disordered conductors, high-risk half/full/inverse-Heusler polarization candidates, and Fe-rich D03/L12/B2 order contrasts. No radioactive elements or Pt/Pd/Ir are used. Benchmarks diagnose method behavior and are not exempt from the three-element/disorder objective.

## Baseline and bounded numerical policy

All candidates begin with the frozen ideal prototype, explicit site occupancies, an estimated unrelaxed lattice, collinear magnetic PBE/SRA, `edelt=0.001 Ry`, `ewidth=1.0 Ry`, the prototype template k-mesh, `maxitr=500`, and `pmix=0.005ch`. A zero-field converged and geometry-valid `go` is required before properties. SCF recovery is capped at five retries using the prescribed ewidth/pmix sequence. Below 0.05 muB/real atom, j/tc are skipped unless a candidate's frozen compensated-order rationale explicitly supports an exception; this initial campaign declares no such exception.

Each candidate may receive at most one DOS mesh check and one transport-broadening check, triggered only if a validated result lies within 0.05 of a polarization threshold or within 15% of a resistivity comparison boundary. No unplanned composition, phase, strain, magnetic-order, or structure optimization may run. A failed or unrealizable proposal remains resolved with limitations.

## Interpretation and ranking

Primary targets are validated DOS and conductivity polarization, tc-mode Curie temperature, moment per real atom, resistivity/conductivity, and exchange provenance. Missing quantities are inconclusive. Ranking will use only geometry-valid, converged, provenance-complete results and will expose the polarization/order/transport trade-off rather than collapse missing data to zero. Device and synthesis statements remain bulk-screening recommendations with explicit missing requirements.
