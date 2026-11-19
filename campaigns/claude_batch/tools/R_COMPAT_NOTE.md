# R environment compatibility adapter (implementation fix, 2026-10-08)

**Defect:** The host's only R is Cygwin R 4.3.3. Its `stats` package and LAPACK module fail to load because `cyglapack-0.dll` is absent. As a result, `parse_akaikkr.R` failed inside `.structure()` at `det()`. `approx()` (used for DOS at EF) and `setNames()` were also unavailable.

**Consequence:** In material_001, the baseline go converged, but the worker read the parser crash as an SCF failure. It then started `run_002_scf_retry1`. That run was killed after the defect was found and is preserved as `run_002_scf_retry1_interrupted`. It is an implementation-induced attempt, not a scientific retry.

**Fix:**
- `tools/r_compat.R` defines pure-R `det` (exact cofactor expansion; the parser only needs 3×3), `approx` (linear, rule=1: NA outside the sampled interval, no extrapolation) and `setNames`. They are defined only when the originals are unavailable, and are sourced before the unmodified `parse_akaikkr.R` (sha256 unchanged, as recorded in the manifest).

**Checks:**
- det of the fcc primitive vectors = 0.25.
- det of [[2,1,0],[1,3,1],[0,1,4]] = 18.
- approx interpolation is exact, with NA when x = 0 lies outside the sampled range.
- setNames is identical to the base behaviour.

No software was installed.
