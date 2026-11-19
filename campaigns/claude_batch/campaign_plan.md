# Campaign Plan — AKKR_WEB300_20261008 (frozen set CANDSET_WEB300_v1)

Specification: `AkaiKKR_AI_agent_v4_4_web_300_materials.md`, revision v4.4, sha256 `237c649802d023884b4f8297f7c70208d379b19f156664975d5a94fefa579211`.
Execution model: fixed set and non-adaptive. Phase A (this document plus the proposals) is completed and frozen before any AkaiKKR invocation. Phase B traverses the frozen queue exactly once.

## 1. Portfolio justification

The objective is multi-component (at least 3 elements) disordered or partially ordered metallic alloys, screened for:
- spin polarization (P_DOS, P_σ);
- moment;
- mean-field Tc;
- resistivity.

The web review (`research_reviews/web_review_001.md`) supports two complementary strategies.

**A. Half-metal / high-P electrodes (171 entries).** These use ordered Heusler-type prototypes with CPA on selected sublattices. The verified Slater–Pauling rules (S003 for full Heuslers, S009 for C1b) and the CPA Fermi-level tuning results (S006, S007) make electron-count series the most informative design. Each series has a defined step, purpose and comparator.

| Group | Entries |
|---|---|
| L21 Co2-based | 82 |
| D03 Fe3-based | 21 |
| XA | 13 |
| Y | 13 |
| C1b | 20 |
| B2 Heusler disorder contrasts | 15 |
| A2 Heusler disorder contrasts | 5 |
| B2 Fe(Co0.5M0.5) Heusler-composition contrasts | 2 |

**B. Soft-magnetic, high-Bs and sensor alloys (129 entries).** These are random A2/A1 solid solutions and ordered variants. The evidence here is mostly method-level (S011, S012, S015, S018, S020), so most of these entries are labeled `limited` or `theory_only`.

| Group | Entries |
|---|---|
| A2 FeCo–M, FeCoNi, FeSiAl, CoMnFe, FeGa and HEA | 52 |
| A1 FeCoNi HEA / invar / permalloy | 40 |
| B2 FeCo–M ordered and B2 HEA | 16 |
| L12 Ni3Fe-type | 11 |
| Ni2MnZ (L21) | 10 |

**Counts.**
- Roles: discovery 244; preplanned_comparison 45; benchmark 11.
- Prototypes: L21 92, A2 57, A1 40, B2 33, D03 21, C1b 20, XA 13, Y 13, L12 11.
- Evidence status: web_verified 21, limited 232, theory_only 47.
- Novelty status: known_prior_art 41, not_assessed 259.
- 53 comparison groups (see `candidate_proposals.csv` → `comparison_group_id`).

**Contrast designs.**
- Composition series:
  - Co2Mn(Al,Si), Co2Fe(Al,Si), Co2(Mn,Fe)Si/Al, Co2Mn(Ga,Ge), Co2Fe(Ga,Ge), Co2(Cr,Fe)Al;
  - Fe3−xMnxSi/Al, Fe3−xCoxSi/Al, (Ni,Co)MnSb, NiMn(Sb,Sn);
  - FeCo–M at 2 and 6 at.%, and others.
- Isocompositional prototype contrasts: L21 vs B2 vs A2 for 15 Co2YZ compositions; A2 vs B2 for HEA and FeCoNi; XA vs B2 for Fe2CoAl and Fe2CoSi.
- Cost and heavy-element substitutions: Pt/Pd at ≤ 10 at.%. The maximum in the frozen set is 8.33 at.% for (Ni0.75Pt0.25)MnSb, (Ni0.75Pd0.25)MnSb and (Co0.75Pt0.25)MnSb; it is verified in the freeze gate.
- Mechanism contrasts: Mn vs Cr on the D03 B site; Co-site vs Fe-site M in B2 FeCo; TM vs sp substitution in C1b.

**Benchmarks (queue 1–11).** These diagnose the method early. They do not feed back into candidate selection.

| Queue | Material | Anchor |
|---|---|---|
| 1 | Co2MnSi L21 | S017 |
| 2 | Co2FeSi L21 | S013 |
| 3 | Co2FeAl B2 | search lead |
| 4 | Fe2MnSi D03 | S006 |
| 5 | Mn2CoAl XA | S005/S024 |
| 6 | CoFeMnSi Y | S014 |
| 7 | NiMnSb C1b | S009 |
| 8 | Fe49Co49V2 A2 | Hiperco-type, lead |
| 9 | CoCrFeNi A1 | lead |
| 10 | Ni79Fe17Mo4 A1 | S015 |
| 11 | Ni2MnGa L21 | lead |

The benchmark budget is 11 of 300 entries, about 3.7%.

## 2. Fixed execution order

The queue is the benchmarks first (1–11), then the families in the order F01 … F28 as listed in `candidate_proposals.md`. The order is frozen and is independent of results.

## 3. Baseline numerical settings (all materials)

Derived from the local templates:
- **go:** edelt 0.001, ewidth 1.0, reltyp sra, sdftyp pbe, magtyp mag, record init, outtyp update, maxitr 500, pmix 0.005ch. bzqlty: 6 for 4-site fcc cells (L21, D03, XA, Y); 7 for C1b and L12; 8 for B2; 10 for A1 and A2.
- **All sites:** mxl 3, rmt 0 (automatic), field 0.0 Ry. The C1b vacancy site is Vc with ncmp 1, anclr 0, mxl 0.
- **Property stages:** fixed-potential post-processing against the selected converged go, using the same `dat/` potential. Settings: record 2nd, outtyp quit, maxitr 1, ewidth equal to the selected go. bzqlty for dos/j/tc/cnd follows the templates: 10/6/6/35 for 4-site fcc cells; 10/7/7/35 for C1b and L12; 10/8/8/35 for B2; 10/10/10/40 for A2; 15/10/10/40 for A1. j uses the default range of 1.5a.
- **Magnetic branching:** j and tc run only if |μ| ≥ 0.05 μB per real atom; dos and cnd always run.

## 4. Predeclared finite internal policy (identical for all 300)

1. **SCF retries.** At most 5 after the initial go, each with record=init:
   - r1: ewidth 1.1, pmix 0.010ch
   - r2: ewidth 0.9, pmix 0.003ch
   - r3: ewidth 1.2, pmix 0.002ch
   - r4: ewidth 0.8, pmix 0.010ch
   - r5: ewidth 1.0, pmix 0.001ch, maxitr 800

   After 5 failures the material is `not_converged` and no property stages run.
2. **Property-stage repair.** If a dos/j/tc/cnd stage ends with a fatal error or incomplete output, that stage alone is re-run once with maxitr 0. The cap is 1 extra stage run per stage. Nothing else is triggered.
3. **No other sensitivity runs** (mesh, broadening, lattice) are executed in this campaign. Unresolved sensitivity becomes a stated limitation and a future-work recommendation.
4. **Input-translation fixes.** If a shared input-implementation defect is discovered, only the translation is corrected, so that the frozen model is realized faithfully. Earlier attempts are preserved, and the fix is documented in `campaign_events.jsonl`. Candidates are never redesigned.

## 5. Concurrency (execution resource, not a scientific choice)

Materials are dispatched strictly in frozen queue order by a local driver (`tools/driver.py`). Each material runs entirely inside its own folder, with isolated `runs/run_XXX/dat/`.

The default is sequential execution. If the measured wall time of the first benchmarks indicates that sequential traversal would exceed about 24 h, the driver may run up to 16 materials concurrently on this 32-core host, with OMP_NUM_THREADS=2 per process. The worker count is recorded in `campaign_state.json`.

Concurrency never changes membership, order of dispatch, inputs, or interpretation. No result of one material is used to modify another material's inputs.

## 6. Analysis and ranking rule (declared before calculation)

**Eligibility.** Converged SCF, `parser_validation_status` of `valid` or `valid_SCF_with_property_limitations`, zero-field state, and a net moment of at least 0.05 μB per atom.

**Scores per objective.** Each is used only when the property is calculated.
- **Half-metal / electrode track:** P_DOS (higher is better), P_σ (higher), Tc_tc (higher, ≥ 800 K target), ρ (lower).
- **Soft-magnet track:** μ per atom (higher), Tc_tc (higher), ρ. Lower ρ is preferred for electrode and interconnect use; higher ρ for high-frequency cores. ρ is reported, not scored, in this track.

**Ranking.** Pareto non-domination within each track, computed only over materials that have all of that track's scored properties. Differences smaller than the declared uncertainties are not ranked: 0.02 for P, 0.05 μB/atom for μ, 5% for Tc, 10% for ρ. Missing values are never treated as zero.

**Recommendations.** Top 3–5 per track among non-dominated eligible entries, with a qualitative tie-break by evidence status and synthesis risk.

**Hypothesis outcomes.** Recomputed from the frozen criteria. Planned comparisons whose partner failed are left `inconclusive`.

## 7. Stopping conditions

The campaign stops when one of the following happens:
- all 300 entries are resolved, followed by the final audit and `final_summary.txt`;
- the user stops it;
- a genuine integrity or runtime blocker occurs.

There is no second proposal phase. Follow-up ideas go only to `future_work.md`.
