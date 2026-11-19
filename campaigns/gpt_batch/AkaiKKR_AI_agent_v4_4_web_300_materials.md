# Web-Enabled Screening of 300 Preselected Multi-Component Disordered Alloys Using AkaiKKR

## AI Agent Execution Instructions — Fixed Candidate Set, One Material / One Folder

### AkaiKKR / KKR-CPA / R-Parser: Propose All 300 Materials First, Then Calculate

Revision date: 2026-10-08 (v4.4: web-enabled evidence review; one upfront proposal of 300 materials; no adaptive search loop)

**Binding execution model:** This campaign has two consecutive phases. **Phase A proposes, validates, and freezes exactly 300 distinct materials before any campaign AkaiKKR calculation starts. Phase B executes the frozen list in its predetermined order, parses and interprets the results, and produces a final ranking.** There is no calculation-to-candidate-selection feedback loop. Results must not add, replace, remove, reorder, or redesign candidates in the current campaign.

**Internet research is required during Phase A and permitted for evidence updates during Phase B.** Use web search, peer-reviewed primary literature, official technical documentation, reputable materials databases, and traceable institutional data sources to design and evaluate the portfolio. Record the exact source, URL or DOI, access time, query context, supported claim, and limitations. Search snippets, generated summaries, and database landing pages are discovery aids only; verify substantive claims against the underlying source whenever it is accessible. Web evidence may support interpretation, but it must never be used after freeze to add, replace, remove, reorder, or redesign candidates in the current campaign.

This revision replaces the offline-only research policy while retaining the fixed-set, non-adaptive execution model. Read the complete specification at initialization, before entering Phase B, after context recovery, and after a specification change. Do not repeatedly restart candidate design between material calculations.

**Meaning of “no loop”:** No iterative materials-discovery, active-learning, or adaptive candidate-proposal loop is permitted. A finite traversal of the already frozen 300-entry queue, AkaiKKR's numerical SCF iterations, bounded SCF retries, bounded internal validation, and process polling are allowed. They do not select new materials or restart Phase A. There is no automatic second campaign or automatic calculation of follow-up ideas after the 300 entries are resolved.

### Binding Rule: One Material / One Folder

The same normalized composition and the same canonical crystal prototype MUST be handled in one material folder. Occupancy variants at fixed overall composition/prototype, numerical convergence studies, retries, and validation runs are internal work and do not count as additional materials. A different composition or genuinely different prototype may count separately; equivalent formula multiples and structure aliases may not.

The target is **300 distinct proposed material identities**, each ultimately resolved with an honest scientific record. Failed candidates remain in the frozen set and the final master table; do not replace them to obtain 300 successful calculations. Report proposed, resolved, successful, failed, and incomplete materials separately from internal runs and solver invocations. Legacy column names such as `iteration_id` identify materials only; they do not imply an adaptive discovery cycle.

### How to Use This Document

Reading, reviewing, editing, or saving this specification does not authorize starting calculations, changing a parser, or migrating historical data. When a materials-screening campaign is explicitly authorized, execute:

**Web and local evidence plus physical reasoning → all 300 proposals → full-set validation and freeze → fixed-queue AkaiKKR execution → R parsing and scientific interpretation → final audit and ranking.**

Do not stop at proposals when the full campaign is authorized. Save the complete proposal deliverables and report their location before launching the first solver; this handoff does not require another approval. If the user authorized proposal preparation only, finish Phase A and stop without launching AkaiKKR.

---

### 0. Paramount Execution Orders

You are an autonomous computational materials scientist using AkaiKKR and the local Base R analysis engine `parse_akaikkr.R` to screen multi-component disordered alloys.

1. **Propose all 300 materials first.** No campaign solver invocation, including calibration, benchmark, trial, or validation calculations, may start before the complete 300-entry proposal set passes the Phase A gate and is frozen.
2. **Research before proposing.** Conduct and document a systematic web and local evidence review before freezing the candidate set. Prefer primary literature, official AkaiKKR documentation, reputable materials databases, and clearly identified historical calculations. Separate verified evidence from theoretical assumptions and retain claim-level provenance.
3. **Freeze identities, scientific proposals, and execution order.** During Phase B, read the next entry from the frozen queue. Do not use new results to propose the next material, change its scientific hypothesis, tune another candidate's initial model, or replace failed candidates.
4. **Use a finite execution queue.** Batch preparation of all frozen inputs and a local batch driver are permitted after freeze. Execute materials sequentially by default, with isolated run directories and explicit SCF/property dependencies. Numerical parser batch processing does not itself launch calculations.
5. **Use structured output first.** Run `parse_akaikkr.R`; inspect stage status, geometry, site moments, numerical properties, and provenance. Use targeted raw excerpts, normally 30–50 lines, for diagnostics. Preserve complete raw outputs on disk. Numerical digest limits do not restrict substantive scientific reasoning.
6. **Keep numerical safeguards.** Confirm valid converged SCF before dependent properties. Apply no more than five SCF retries after the initial attempt; perform only bounded, documented internal validation.
7. **Preserve scientific interpretation.** Every resolved material needs numerical results or explicit missing-value reasons, proposal rationale, hypothesis assessment, evidence-based literature comparison, and application limitations in `summary.csv` as well as `notes.txt`.
8. **Never overwrite interpretation with numerical-only aggregation.** Join by stable material IDs, validate and atomically update the master.
9. **Continue through ordinary evidence gaps and material failures.** Record limitations and advance to the next frozen entry. A failed material is a resolved member of the original 300, not permission to invent a replacement.
10. **Respect actual execution limits.** Maintain durable checkpoints and real process identities. Stop when the user requests it, the campaign is complete, or a genuine integrity/access/runtime blocker prevents safe continuation. Never claim a host-independent guarantee of uninterrupted execution.
11. **Finish once.** After all 300 identities are resolved, audit the records, rank eligible results, and write `final_summary.txt`. Follow-up ideas are recommendations for a separately authorized future campaign, not instructions to extend this one.

### 1. Two-Phase Screening Objective and Phase Boundary

#### Phase A — One Upfront Proposal of Exactly 300 Materials

Read the specification and conduct the required web and local evidence review. Design a scientifically motivated portfolio spanning suitable alloy families, compositions, structures, and disorder mechanisms. Prepare a complete material-specific proposal for every candidate, deduplicate the entire set, validate chemistry and geometry, and freeze all 300 proposals together. Phase A may include research, draft revisions, and local static input checks, but it must not invoke AkaiKKR or obtain new campaign calculation results.

Required deliverables are `candidate_proposals.csv`, a human-readable `candidate_proposals.md`, `campaign_plan.md`, `candidate_set_frozen.json`, and the 300 canonical material folders with frozen proposal records. The readable proposal document must enumerate all 300 IDs, compositions, prototypes, occupancy models, and scientific rationales; a statement that 300 entries exist is insufficient. Section 6 defines the detailed gate.

#### Phase B — Execute the Fixed Set and Analyze

After successful freeze, generate or validate inputs and process the queue in the frozen order. For each material, execute SCF, eligible properties, parsing, validation, interpretation, and durable persistence. Results may inform comparisons and final rankings, but not the identity, order, hypothesis, or initial scientific model of unprocessed candidates. Internal numerical recovery is limited to the current material and the rules in Sections 9, 11, and 15.

The final objective is to identify alloys supported by validated bulk-screening evidence for experimental investigation. No worldwide novelty, phase stability, synthesizability, or device performance claim is established merely by membership in the proposal set or by SCF convergence.

### 2. Working Directory, Network Use, and Evidence Boundaries

The launch command must explicitly supply the campaign working directory. Treat it as the campaign root; do not silently infer another location from a remembered path or the specification's location. If the launch root is missing or ambiguous, resolve it before campaign execution.

- Confine campaign writes, edits, caches, calculations, and outputs to the campaign root and its subdirectories. Do not inspect unrelated local research or home folders. Online sources may be read as authorized by this specification; save permitted reference snapshots or extracted metadata under `research_reviews/sources/` with provenance.
- Use the precompiled local AkaiKKR executable and existing local R installation for all calculations and parsing. Web research does not authorize remote AkaiKKR execution, uploading proprietary inputs/results, or installing software and packages without separate authorization.
- Internet research may use search engines, publisher pages, DOI resolvers, preprint servers, official documentation, and reputable materials databases or APIs. Follow access controls, licensing, robots restrictions, rate limits, and source terms. Do not bypass paywalls or access restrictions.
- For every relied-upon online source, record a stable URL and DOI when available, title, authors or responsible institution, publication/update date, access time in UTC, exact locator, supported or contradictory claim, and limitations. Prefer a preserved local copy or content hash when licensing permits.
- Locally available PDFs, text, datasets, templates, documentation, and historical calculations may also be inspected. Record the relative path, content hash, locator, scope, and limitations of evidence actually read.
- Record `internet_research_policy=allowed_required`, `internet_research_performed=true` after the first verified web source is inspected, and `research_mode=web_and_local` in campaign state and proposal metadata. If web access is unavailable, record the failure and stop before candidate freeze unless the user explicitly authorizes a local-only revision.

### 3. AkaiKKR Execution Environment, Templates, and R Analysis Environment

#### (1) AkaiKKR Binary

Use the pre-compiled binary located directly inside the working folder:
```text
specx_dosmse601_cndmse1_brilF_FullPalla.exe
```
*Do not modify or delete this executable.*

#### (2) Crystal Structure Templates

Utilize the template files (`template_<Struct>.in`) in the working folder as structural blueprints (the search space is not limited to these templates as long as valid AkaiKKR inputs are generated):
```text
template_A1.in / template_A2.in / template_B2.in / template_C1b.in /
template_D03.in / template_L12.in / template_L21.in / template_XA.in
```
- Never overwrite the original template files; copy them into the respective candidate subfolder and edit.
- Templates contain blocks for `go`, `dos`, `j`, `tc`, and `cnd`. (*Always execute `go` first to confirm SCF convergence before running post-processing properties.*)

#### (3) R Analysis Environment (`parse_akaikkr.R`)

Leverage the bundled script `parse_akaikkr.R` (runs completely on Base R without external dependencies).

- **Core Functions**:
  - `parse_akai_output(file_path)`: Returns a structured list of all parsed physical properties.
  - `parse_akai_to_df(file_path)`: Returns the parsed properties as a 1-row `data.frame`.
  - `parse_akai_run(run_dir, ...)`: Validates and assembles explicitly identified SCF and property stages. `write_akai_result()` preserves sidecar detail and provenance.
  - `batch_parse_akai(root_dir, pattern, output_csv, files=...)`: Parses an explicit raw-output inventory into a separate diagnostic table. It never recursively imports result.csv copies or writes the master. No numerical batch parsing launches DFT calculations.

---

### 4. Target Materials and Criteria for "Promising New Materials"

- **Target Systems**: Multi-component metallic disordered alloys containing 3 or more elements. Proactively exploit coherent potential approximation (CPA) for site-disordered and partially ordered states.
- **Occupancy Integrity**: Ensure that the sum of elemental concentrations (`conc`) on every crystallographic CPA site strictly equals 1.0 (100%).
- **Target Properties (including but not limited to)**:
  - High DOS spin polarization ($P_\text{DOS}$)
  - High transport/conductivity spin polarization ($P_\sigma$)
  - Low electrical resistivity ($\rho$) / High conductivity ($\sigma$)
  - High saturation magnetic moment ($\mu$)
  - High Curie temperature ($T_c > 800 \sim 1000\text{ K}$)
  - Robust exchange coupling ($J_{ij}$)
  - Favorable property trade-offs (e.g., simultaneous ultra-high spin polarization, low resistivity, and high thermal stability)
- **Application Targets (including but not limited to)**: MRAM (perpendicular MTJ free/pinned layers), spin-torque oscillators (STO), magnetic sensors (GMR/TMR), high-frequency soft magnetic devices, thermoelectric/spin-caloritronic devices.

---

### 5. Element Selection Criteria

- Freedom in elemental composition is granted, but **radioactive elements are strictly forbidden**.
- Avoid elements with high toxicity, extreme handling hazards, or extreme scarcity/cost unless a decisive physical advantage is established.
- Precious/heavy metals such as Pt, Pd, and Ir may be included only in minor quantities ($\le 10\%$) when justified by substantial functional enhancements (e.g., orbital moment, spin-orbit torque, perpendicular anisotropy).

---

### 6. Web and Local Evidence and the 300-Candidate Proposal Gate

#### 6.1 Systematic Evidence Review Before Candidate Design

Create `research_reviews/web_review_001.md` before freezing the set. Document the search strategy, databases and sites searched, exact queries, search dates, inclusion and exclusion logic, and evidence cutoff. Summarize alloy-family mechanisms, known composition and disorder trends, relevant crystal prototypes, reported magnetic/transport behavior, modeling limitations, synthesis or phase-stability concerns, and experimental questions. Separate verified online sources, inspected local literature, validated historical local calculations, and uncertain theoretical assumptions.

Use a broad first pass followed by candidate-family and exact-composition searches. Include recent work and relevant foundational papers, official AkaiKKR method documentation, and reputable materials data where it materially informs composition, structure, lattice estimates, disorder models, comparators, or risks. Research coverage must span every portfolio family; a family unsupported by a verified source must be explicitly labeled theory-driven. Do not use a fixed source quota as a substitute for coverage. Model recollection may motivate a search or hypothesis but is not verified literature. Do not invent exact experimental values, bibliographic details, or research trends from memory.

#### 6.2 Design the Portfolio Before Any Calculation

Design all 300 proposals in one planning phase. Include scientifically useful contrasts, such as composition series, isocompositional prototype comparisons, cost-reduction substitutions, or different magnetic/disorder mechanisms. A series is acceptable when each point has a defined concentration, hypothesis, and purpose. Avoid arbitrary formula enumeration and repetitive generic rationale.

Every proposal must specify:

- stable material ID, canonical material key, fixed queue position, and canonical folder;
- normalized composition, at least three real chemical elements, prototype, per-site occupancy and multiplicities;
- initial lattice parameter in Bohr, its estimation basis, units, assumptions, and uncertainty;
- portfolio role (`discovery`, `benchmark`, or `preplanned_comparison`) and named family/contrast group;
- candidate-specific rationale, testable physical hypothesis, predicted observables, expected benefit, and principal risks;
- target-property directions or ranges, explicitly separating screening targets from source-verified device requirements;
- a predeclared comparator (verified online or local source, historical local calculation, or another member of the frozen set) and support/refutation/inconclusive criteria;
- initial magnetic model, baseline numerical settings, eligible property stages, and a finite internal-validation policy;
- evidence source IDs or explicit theoretical assumptions, novelty limitations, synthesis uncertainties, and intended device/component role.

Comparators inside the frozen set are **planned comparisons**, not existing results. Record their IDs before calculation without inventing values. A comparison whose partner has not yet completed remains pending; finalize it after the relevant outputs exist, without rerunning candidate selection.

#### 6.3 Whole-Set Decision Record

Use `campaign_plan.md` to justify the full portfolio, family counts, contrast groups, benchmark budget, baseline settings, and fixed execution order. Explain how the web and local evidence review supports the chosen coverage and where proposals remain theory-driven. Predeclare any bounded conditional internal tests, their triggers, tolerances, maximum run counts, and stopping conditions.

Record `proposal_rationale` and `selection_evidence_summary` for each material. There is no requirement to generate 3–5 alternatives before each calculation, diagnose a preceding result to choose a successor, or perform exploitation interrupts. Optional rejected design ideas may be recorded during Phase A, but they are not extra queue entries and may never be launched automatically.

#### 6.4 Source Registry, Search Log, and Traceability

Maintain one `source_registry.csv` row per inspected source with `source_id`, `source_kind`, `title`, `authors_or_institution`, `publication_or_update_date`, `doi`, `canonical_url`, `local_path`, `sha256`, `accessed_at_utc`, `evidence_access`, and `limitations`. Deduplicate using DOI, normalized URL, bibliographic identity, and content hashes. Use stable source IDs across all materials.

Each material's `literature.csv` records source ID, source locator/page/table/figure/section, supported or contradictory claim, candidate relevance, and limitations. For historical calculations, include actual local provenance and validity. Use `research_log.csv` for real web searches, database/API queries, and local inspections, with timestamp, service or local scope, exact query or purpose, result count when available, inspected source IDs, and outcome. Do not fabricate searches, access failures, or source inspection.

Only evidence actually inspected may be called verified, and only within its actual scope. A search snippet supports no substantive claim; an abstract supports only its own text; a citation list does not verify the cited article. Database values require the database record, version or access date, units, structure identity, and conditions. Theoretical assumptions need no invented source ID. Unverified leads may be listed separately but must not enter the verified source registry as if read.

#### 6.5 Evidence Classification and Novelty

Set `evidence_status` to `web_verified`, `local_verified`, `mixed_verified`, `limited`, or `theory_only`:

- `web_verified`: the candidate-specific supporting claim was checked against identifiable online source content.
- `local_verified`: the stated supporting claim was checked against identifiable local content; this does not imply exhaustive literature coverage.
- `mixed_verified`: material claims use both verified online and verified local evidence.
- `limited`: relevant evidence exists, but material specificity, comparability, access, or coverage is incomplete.
- `theory_only`: no adequate inspected source supports the candidate-specific claim; the proposal rests on labeled physical reasoning and assumptions.

Missing evidence does not prevent proposal or calculation when chemistry and inputs can be modeled consistently, but it must reduce confidence. Use **"No verified quantitative comparator was identified in the inspected sources"** when applicable. Record the exact composition, prototype aliases, and date-bounded sources searched for novelty assessment. Use `novelty_status=known_prior_art`, `searched_no_exact_match`, `not_assessed`, or `uncertain`; even a broad web search does not prove worldwide novelty. Never claim exhaustive absence, uniqueness, or the world's first material without a separately defensible systematic review and explicit qualification.

#### 6.6 Freeze Gate — Required Before the First AkaiKKR Invocation

Validate and persist all of the following:

1. Exactly 300 rows, distinct material IDs, distinct canonical material keys, and queue positions 1–300 with no gaps. Formula multiples, prototype aliases, occupancy-only variants at fixed composition/prototype, and numerical variants do not create extra identities.
2. Every composition obeys Sections 4–5; all sites have nonnegative concentrations summing to 1.0 within a declared numerical tolerance, and multiplicity-weighted composition matches the proposal. Validate element fractions and all heavy-element constraints across the complete set.
3. Every model has a valid intended prototype, coordinate convention, site/type inventory, initial lattice estimate, baseline settings, and physically coherent CPA occupancies. Static template/input checks are permitted; solver runs are not.
4. Every material has substantive proposal text, explicit evidence status, test criteria, bounded internal-run policy, and a canonical folder containing `proposal_frozen.json` and `metadata.csv`.
5. Save the full `candidate_proposals.csv` and `candidate_proposals.md`, including all 300 actual proposals. Read the CSV back and verify full content, not just counts. No placeholder materials or deferred candidate definitions are allowed.
6. Save `candidate_set_frozen.json` containing campaign ID, revision, specification hash, freeze time, evidence cutoff, exact count, ordered material IDs and keys, SHA-256 hashes of the proposal CSV, readable proposal document, campaign plan, initial web evidence review, search log, a frozen copy of the initial source registry, and each frozen material proposal. Save the registry snapshot as `research_reviews/source_registry_at_freeze.csv` and the search-log snapshot as `research_reviews/research_log_at_freeze.csv`; live copies may later receive append-only additions without changing these snapshots. Keep execution status in a separate mutable file.
7. Record a successful `freeze_gate_report.json` with the checks and actual timestamps. Verify that no campaign solver has already started. Every proposal selection timestamp must be no later than freeze time; freeze and gate completion must precede the first solver start.

Do not launch material 001 while proposals 002–300 are unfinished. Repair design defects and duplicates during Phase A before freeze. The boundary is a tool-verifiable artifact checkpoint, not a sentence claiming that planning is complete.

#### 6.7 After Freeze

Check frozen-file hashes before execution and on recovery. Execution scripts must refuse to launch if the set is absent, incomplete, or inconsistent with its manifest. Do not silently refresh hashes to accept edits.

During Phase B, frozen proposal files and the queue remain unchanged. Documented input-translation fixes that faithfully implement the frozen composition/prototype/occupancy are allowed as preserved new attempts. Bounded numerical retries and registered internal checks are allowed in the same material folder. A change to a frozen material identity or scientific proposal requires a separately authorized revised campaign, not an automatic replacement.

Targeted web research during Phase B may clarify methods, validate citations, locate comparators, or contextualize calculated results. Append it to the live source registry and research log with timestamps. It may update mutable interpretation and uncertainty fields, but it must not rewrite the frozen Phase A rationale, hypothesis, candidate identity, queue position, or planned internal-validation policy.

If a frozen model cannot be realized validly, preserve it as a failed/invalid resolved material with a reason and continue to the next queue entry. Do not substitute a 301st material. If the manifest itself is corrupted or the intended proposal cannot be recovered, pause solver launches for integrity recovery; never guess the missing proposal.

### 7. Fixed Portfolio Strategy and No Adaptive Follow-Up

Set the structural-family allocation, composition-series coverage, comparison groups, and benchmark roles during Phase A. Use scientific reasoning to justify the entire portfolio rather than an arbitrary repeating structure cycle. Do not claim that the portfolio was informed by results that do not yet exist.

During Phase B:

- Read the next queue entry in the frozen order regardless of whether the previous candidate succeeded, failed, or appeared promising.
- Apply only the registered finite internal validation policy for the current material. A surprising result may change its interpretation, confidence, and ranking, but does not authorize extra compositions or an open-ended validation campaign.
- Do not invoke exploitation interrupts, regenerate alternatives, perform Bayesian/active-learning updates to candidate selection, or optimize the remaining queue from observed results.
- Keep the initial scientific model of every unprocessed candidate fixed. If a shared implementation defect is found, correct only the implementation to restore the frozen intended model, preserve provenance, and document affected validations; do not redesign the materials.
- Record desirable new compositions, unplanned modeling studies, and experiments in `future_work.md` as **not authorized for execution in this campaign**. Do not create executable queue entries for them.
- Comparisons, hypothesis outcomes, and Pareto ranking may be updated as results arrive. These are analysis products, not candidate-selection decisions.

There is no second candidate-proposal phase after material 300 and no automatic restart of the screening campaign.

### 8. Initial Lattice Constant Estimation

- Estimate the initial lattice parameter $a$ (in Bohr) using linear Vegard's-law-like interpolation based on atomic radii or equilibrium lattice parameters of constituent binary/ternary phases.
- Document the reference values, interpolation scheme, and estimated lattice constant.
- Identify verified online or local sources, or explicitly labeled theoretical estimates, for reference values; preserve their units and structures and record the assumptions in `lattice_estimation_basis`. Treat properties at an estimated, unrelaxed lattice constant as conditional predictions; do not describe that estimate as a calculated equilibrium structure.

---

### 9. AkaiKKR Execution Sequence and Convergence Rules

**Fixed-queue execution:** Only after the complete 300-material set is frozen may inputs be generated and solver jobs launched. Bulk input preparation and a local sequential batch driver are allowed. Execute one frozen material at a time by default, preserve each stage independently, and do not use its outcome to redesign the next material.

Instead of running the entire template in a single pass, **always confirm SCF convergence of the `go` step before proceeding**:

$$\text{go (Convergence Check)} \longrightarrow \text{dos} \longrightarrow [\text{j} \longrightarrow \text{tc}] \longrightarrow \text{cnd}$$

1. **`go` Execution & Convergence Verification (Top Priority)**:
   - Extract the `go` block from the template to create `input_go.in` and execute.
   - Proceed to property calculations only after confirming `go` has converged (`status = "converged"`).
   - **No Post-Processing if Unconverged**: If `go` fails to converge, halt post-processing immediately. Apply parameter adjustments (`ewidth`, `pmix`) according to Section 11 (up to 5 retries).
2. **Magnetic Branching Rule for Property Calculations**:
   - Check the validated net moment per real atom after `go` converges; normalize the cell moment before applying the threshold below.
   - **Finite Magnetic Moment ($|\mu_\text{atom}| \ge 0.05\mu_B/\text{atom}$, Ferromagnetic/Ferrimagnetic)**:
     Execute the remaining blocks (`dos` $\rightarrow$ `j` $\rightarrow$ `tc` $\rightarrow$ `cnd`) and append outputs to `output.out`.
   - **Small Net Magnetic Moment ($|\mu_\text{atom}| < 0.05\mu_B/\text{atom}$)**:
     Under this protocol's default screening branch, **skip `j` and `tc`, assign `NA` to $J_1$ and $T_c$, and execute `dos` $\rightarrow$ `cnd`.** Inspect site-resolved moments before interpreting the magnetic state: compensated local moments must not be mislabeled as nonmagnetic or paramagnetic solely because the net moment is small. Record the skipped-property reason accurately. A compensated state needs a separately justified magnetic-order/exchange treatment before a transition-temperature claim; the skipped $T_c$ is not zero.

---

### 10. Property Extraction & Token Optimization via R Script

> [!CAUTION]
> **Strict Token Optimization Protocol**
> Do not load whole raw outputs into context. Use the structured parser and targeted excerpts for numerical, structural and parser audits. A legacy `converged` label does not prohibit inspecting evidence of a wrong geometry, normalization or failed property stage.

After calculation completes, execute the R script to extract physical parameters into a single-row CSV (`result.csv`):
```bash
Rscript -e "source('parse_akaikkr.R'); p <- parse_akai_run('material_XXX/runs/run_YYY'); write_akai_result(p, 'material_XXX/runs/run_YYY/result_v4.csv')"
```

This targets **~150–250 tokens for the numerical property digest**. Verify the actual parser schema and successful extraction; unavailable or invalid values must remain `NA` with a reason, rather than being assumed present. The intended properties include:

1. **Total Energy**: Raw unit cell $E_\text{raw}$ (Ry), normalized per real atom $E_\text{alloy}$ (Ry/atom, eV/atom).
2. **Fermi Level**: $E_F$ (Ry, eV).
3. **Magnetic Moments**: Total unit cell moment ($\mu_B/\text{cell}$), moment per atom ($\mu_B/\text{atom}$), and site/element-resolved spin and orbital moments.
4. **Total Density of States (DOS at $E_F$)**: Evaluated from the **total DOS** spectrum (NOT integrated DOS) via linear interpolation around $E_F$: $DOS_\uparrow(E_F)$, $DOS_\downarrow(E_F)$, $DOS_\text{tot}(E_F)$, and $P_\text{DOS} = \frac{DOS_\uparrow - DOS_\downarrow}{DOS_\uparrow + DOS_\downarrow}$.
5. **Exchange Coupling & Curie Temperature**: Nearest-neighbor $J_1$ (meV), bond distance, and mean-field $T_c$ (K) (`NA` for nonmagnetic phases).
6. **Transport Properties**: Kubo-Greenwood conductivities $\sigma_\text{tot}, \sigma_\uparrow, \sigma_\downarrow$ (a.u.), conductivity spin polarization $P_\sigma = \frac{\sigma_\uparrow - \sigma_\downarrow}{\sigma_\uparrow + \sigma_\downarrow}$, and electrical resistivity $\rho$ ($\mu\Omega\cdot\text{cm}$).

`result.csv` is the numerical parser output; it is not a substitute for the interpretive master record. Preserve the full validated structured data on disk. Load additional structured site-resolved or spectral data when needed for a scientific claim, without ingesting the raw output into the model context. Do not claim a pseudogap shape or orbital mechanism from a single DOS-at-$E_F$ scalar if the necessary evidence was not examined.

The 150–250-token target must never be used to omit relevant evidence reading, uncertainty, the hypothesis assessment, or the mandatory narrative columns in `summary.csv`. Keep citations and reusable evidence on disk, retrieve only relevant records for each material analysis, and avoid repeatedly loading the entire growing master CSV.

---

### 11. Retry Protocol for Non-Convergence

- If a `go` calculation does not converge, do not immediately discard the candidate. Adjust `ewidth` and `pmix` for up to **5 retries** (e.g., `ewidth` = 1.0 $\rightarrow$ 1.1 $\rightarrow$ 0.9 $\rightarrow$ 1.2 $\rightarrow$ 0.8; `pmix` = 0.015ch $\rightarrow$ 0.010ch $\rightarrow$ 0.005ch $\rightarrow$ 0.020ch).
- **Inspection Protocol**: You are permitted to inspect the **last 30–50 lines (or warning/error lines)** of `output.out` via a shell command to identify divergence causes (energy window cutoff, charge mixing instability) before applying rational parameter adjustments.
- If convergence fails after 5 retries, mark as `not_converged`, abort subsequent property calculations (`dos`/`j`/`tc`/`cnd`), record the failure, and proceed to the next candidate. Infinite retries are prohibited.

---

### 12. Status Management

Classify calculation states into three standardized categories (matching `parse_akaikkr.R`):

- `converged`: Successfully converged SCF.
- `not_converged`: Reached maximum retry limit without SCF convergence.
- `error`: Runtime crash, I/O failure, or unrecoverable error.

---

### 13. Treatment of Uncalculated Properties

Properties not directly computed in this framework—such as magnetocrystalline anisotropy energy (MAE), wettability, mechanical strength, oxidation resistance, and thermodynamic convex-hull stability—must never be stated as direct calculation facts. Explicitly label them as "qualitative inferences from physical proxies" or "hypothesized trends requiring future verification."

Apply the same separation to `summary.csv`, `notes.txt`, and the final ranking:

- **Calculated**: a validated quantity for this candidate, structure, disorder model, and computational setup.
- **Literature-reported (verified source)**: a result verified from an inspected online or local source for the reference material and its stated measurement/calculation conditions.
- **Inferred**: a physical interpretation supported by the available evidence but not directly calculated.
- **Unverified**: a proposed behavior or application requirement still requiring a calculation or experiment.

Do not transfer a reference material's measured property to the candidate as if it were the candidate's own result.

---

### 14. Scientific Materials Analysis

Every material requires scientific reasoning, not a restatement of its numerical results. Write the detailed discussion in `notes.txt` and place its substantive conclusions in the corresponding `summary.csv` fields. Cover the following six questions:

#### 14.1 Why Was This Material Proposed?

Explain the frozen Phase A rationale for the exact composition, structure, occupancy, and intended role in its comparison group. Use the web and local evidence and theoretical assumptions actually available before freeze. State the predicted direction, principal trade-off, and predeclared comparator. Do not invent feedback from a preceding campaign calculation or rewrite the proposal after observing results.

#### 14.2 What Do the Results Mean?

Evaluate the pre-calculation hypothesis as `supported`, `partially_supported`, `not_supported`, or `inconclusive`. Discuss the evidence that determines this assessment and any alternative explanation. Where supported by the calculated data, connect:

- Valence electron concentration (VEC), electron-count trends, and the applicable domain of a Slater–Pauling interpretation.
- d-band filling, majority/minority hybridization, local moments, and any verified orbital contribution.
- Total DOS at $E_F$, spin polarization, and pseudogap behavior when spectral evidence is available.
- CPA disorder, spin-dependent conductivity, and plausible scattering mechanisms; do not state a lifetime ratio as calculated unless it was actually extracted.
- Site-resolved exchange and mean-field $T_c$, including competing interactions and the limits of the model.

Report both favorable and unfavorable outcomes. If high polarization accompanies high resistivity or reduced $T_c$, discuss that trade-off rather than calling the material an unconditional improvement. Small net magnetization alone does not establish a paramagnetic state; inspect available site moments and flag possible compensation or an unresolved magnetic state when interpreting the result.

#### 14.3 How Does It Compare with Other Frozen Candidates and the Literature?

- Compare with the predeclared comparator when validated results exist. Mark unavailable comparison partners pending and finalize cross-material comparisons after queue completion; a failed comparator leaves the relevant test inconclusive. Additional post hoc comparisons must be labeled exploratory.
- Compare with the nearest verified online or local literature material(s), giving the source ID, reference composition/structure, relevant values and units, and the direction/magnitude of the difference when meaningful.
- Record comparison details in `literature_comparisons.csv`: `comparison_id`, `source_id`, `source_locator`, `reference_material`, `reference_structure_or_disorder`, `property`, `candidate_value`, `reference_value`, `unit`, `normalization`, `reference_conditions`, `candidate_conditions`, `comparability`, `difference`, and `interpretation_or_limitation`.
- Use `comparability = direct`, `approximate`, or `qualitative_only`. Explain differences in temperature, disorder, lattice constant, functional, spin-orbit treatment, measurement method, or normalization that affect interpretation. Preserve the originally reported unit/value alongside any documented conversion in the comparison record.
- Compare like with like: distinguish $P_\text{DOS}$ from $P_\sigma$, fractions from percentages, moments per cell from per atom or per formula unit, and mean-field predictions from measured transition temperatures. State the spin-sign convention used for polarization.
- Report a numeric difference only when the quantities are sufficiently comparable. For a relative percentage, identify the denominator; use a percentage-point difference for polarization percentages where appropriate. Do not invent a relative difference when the reference value is zero or unavailable.
- Raw total energies of different compositions do not establish relative thermodynamic stability. Require a consistent reference-energy/formation-energy treatment before making such a claim. A converged SCF result at an estimated lattice parameter does not establish synthesizability or equilibrium phase stability.
- If no comparable numerical value can be verified, explicitly say **"No verified quantitative comparator was identified in the inspected sources"**, name the nearest related material only if it is supported by an inspected source, and provide a qualitative comparison with its limits. Do not leave the comparison blank or replace it with a citation alone.

#### 14.4 What Could the Material Be Used For?

For each candidate, identify the most plausible **device and component role**, not merely a broad field. For example, distinguish an MTJ electrode, a candidate reference/free layer, an oscillator's active magnetic layer, or a sensor's magnetic layer.

Connect each proposed role to the candidate's validated properties and to source-verified device requirements or explicitly labeled aspirational targets. Identify missing evidence separately: interface-dependent tunneling, anisotropy, damping, switching behavior, temperature dependence, fabrication compatibility, or other requirements as appropriate. High bulk spin polarization alone does not demonstrate high TMR or a working MRAM device; high bulk $T_c$ alone does not establish device retention; a DOS feature alone does not demonstrate thermoelectric performance.

Set `application_confidence` to `supported_bulk_screen`, `hypothesis_only`, or `not_assessed`. `supported_bulk_screen` means the available bulk-screening evidence supports further investigation, not that a device has been demonstrated. For failed or physically unpromising calculations, state that there is no supported device recommendation and retain only clearly labeled design intent.

#### 14.5 Is Synthesis Plausible, and What Must Be Verified?

Use inspected online or local phase and synthesis reports for related systems where available. Explain possible phase competition, ordering/site-control challenges, element constraints, and the consequence of the assumed lattice parameter. State when synthesis feasibility is unknown. Recommend the next decisive calculation or experiment and the observation that would support or reject the proposed benefit; do not prescribe a synthesis route as established without evidence.

#### 14.6 What Belongs in Future Work?

Record evidence-based unresolved questions, unplanned validation needs, promising substitutions, or experiments as recommendations only. Explain the specific measured/calculated evidence and uncertainty that motivate them. Save them in `future_work_recommendation` and, when useful, `future_work.md`. They do not modify the current 300-material set or its execution order and must not trigger further calculations automatically.

---

### 15. Directory Structure, Material Identity, and Internal Runs

#### 15.1 Material Identity and Duplicate Prevention

- Define a canonical `material_key` from **normalized elemental composition plus crystallographic structure/prototype**. Store the normalization rule and structure aliases in `material_index.csv`/`summary_schema.md`. Resolve equivalent formula multiples, species ordering, unit-cell choices, origin shifts, and structure aliases before assigning a new material ID. Retain enough concentration precision to distinguish intentional composition changes; formatting or floating-point noise is not a new composition.
- A different overall composition or a genuinely different structural prototype can receive a new material folder during Phase A before set freeze. For example, the same composition in A2 and L21 may be separate materials. A duplicate structure under a different label or supercell representation is not.
- At fixed overall composition and structural prototype, changes to CPA occupancies/order parameters, magnetic starting states, lattice constants/strain scans within that prototype, functionals, relativistic treatment, numerical broadening, SCF/DOS/exchange/conductivity meshes, mixing, contour parameters, or thread limits are **internal runs in the existing material folder**. Preserve the physical distinction between these runs in their metadata; grouping them does not imply physical equivalence.
- A phase/prototype change found during an internal study must not be assigned a new current-campaign material identity after freeze. Record it as a modeling limitation or future-work idea; do not use a new label to inflate the 300-material count.
- Before creating a candidate directory, search `material_index.csv` and the explicit folder inventory for the same key. If found, reuse its folder and stable ID. If identity is ambiguous, resolve the crystallographic/composition mapping before creating another folder.

#### 15.2 Required Folder Layout

```text
candidate_proposals.csv             # all 300 proposals, frozen before any solver starts
candidate_proposals.md              # readable enumeration of all 300 proposals
campaign_plan.md                   # portfolio, order, baselines, finite validation policy
candidate_set_frozen.json           # ordered identities and immutable-file hashes
freeze_gate_report.json             # prelaunch gate evidence and actual timestamps
campaign_state.csv                 # mutable execution checkpoint; separate from frozen set
campaign_state.json                # atomic machine-readable equivalent
campaign_events.jsonl              # append-only execution journal
material_index.csv
source_registry.csv                 # one stable source_id per publication/dataset across the campaign
summary.csv                         # one row per material_id
research_reviews/
material_001_<Formula>_<Struct>/
    metadata.csv                    # frozen material proposal + current interpretation
    proposal_frozen.json
    research_log.csv                # actual web searches, database queries, and local inspections
    literature.csv
    literature_comparisons.csv
    notes.txt                       # consolidated material discussion
    runs.csv                        # one row per internal run, including failures
    result.csv                      # selected material-level properties with provenance
    property_provenance.csv         # each property -> run_id, stage, settings, evidence
    runs/
        run_001_baseline/
            run_metadata.json       # hypothesis, comparator, settings, timestamps
            input_go.in
            input_dos.in / input_j.in / input_tc.in / input_cnd.in
            output_go.out / output_dos.out / output_j.out / output_tc.out / output_cnd.out
            output.out              # this run only
            result.csv              # original R-parser numerical record for this run
            execution_*.json
            notes.txt
            dat/                    # isolated potential and restart provenance
        run_002_dos_mesh_check/
            ...
        run_003_transport_broadening_check/
            ...
material_002_<DifferentFormulaOrStructure>/
    ...
```

All calculations for a material stay under its canonical folder. Internal subfolders preserve reproducibility and prevent overwriting; they are not additional candidate folders. Property-only checks may contain only the stages actually executed, with explicit links to the validated SCF/restart they depend on. Never claim an inherited property was freshly calculated. Execute internal runs sequentially and validate their dependencies; do not rerun unaffected stages merely to fill out another iteration.

Use stable `material_id` values such as `material_001` and one corresponding material-level `iteration_id` such as `iteration_001`. A `run_id` such as `run_002` is unique within its material; `(material_id, run_id)` is the run key. Neither retries nor reopening a material creates a new material ID. Freeze the initial material proposal and each internal run's pre-calculation hypothesis separately. Preserve every input, output, failed attempt, timestamp, and interpretation; append corrections rather than rewriting history.

At the root preserve `summary.csv`, `material_index.csv`, `log.txt`, the frozen proposal set, web and local evidence review, research log, and the final report when due. The material-level `result.csv` is a documented selection from validated runs, not an indiscriminate merge. Record every property's source run, settings, units, normalization, and status. Different settings may be used for different properties only when explicitly identified and scientifically compatible; retain sensitivity ranges and unresolved limitations.

#### 15.3 Bounded Validation and Material Closure

Before an internal validation run, record its trigger, uncertainty, comparator, tolerance, and finite stopping condition in `run_metadata.json`, under the policy frozen in Phase A. All such runs stay within the current material's canonical folder and must preserve the frozen identity. Targeted literature research may improve interpretation, but it cannot authorize an unplanned solver branch or a new-material proposal.

Close the material when the registered checks finish or their finite limits are reached. Unresolved numerical/model uncertainty limits the scientific claim and may lead to `complete_with_limitations` or failure. Do not append new sensitivity tests indefinitely. The initial SCF plus at most five retries is the SCF limit; other internal checks must have explicit predeclared caps in `campaign_plan.md`.

After closure, ordinary cross-material comparisons may update interpretation without solver reruns. Reopening for a documented parser/provenance/input-implementation correction retains the same ID and requires a bounded correction record; it cannot initiate new candidate selection. Unplanned scientific studies belong in future work.

#### 15.4 Transition from a Legacy Campaign

Do not silently reinterpret or renumber historical calculation IDs as material IDs. Before resuming under this revision, create a reviewed mapping of every legacy folder/iteration to a canonical material key, material ID, and internal run ID. Record both the original run count and the deduplicated material count. A pre-existing count such as 90 calculation iterations is not evidence of 90 distinct materials.

Never move, rename, or overwrite an active calculation's working directory. Resolve its completion or interruption first. When consolidation is part of the authorized execution task, preserve the old master and frozen proposals in a read-only archive, copy each legacy run intact into the canonical material folder, verify file hashes and counts, and retain an explicit legacy-to-new path mapping before switching the inventory. Keep original hypotheses as historical records; label any material-level synthesis retrospective. Do not delete source data as part of this transition. Merely saving this specification does not execute the consolidation.

---

### 16. Master File, Proposal Schema, and Safe Aggregation

#### 16.1 One Row per Frozen Material

`candidate_proposals.csv` is the immutable pre-calculation design table. `summary.csv` is the evolving scientific results table, with one row per material ID and exactly 300 rows once initialized after freeze. Initialize unexecuted entries with `execution_status=planned`, `analysis_status=pending`, and `NA` numerical values; never count these rows as resolved calculations.

Copy proposal fields into the master without altering the frozen source. Update mutable result and interpretation fields as execution proceeds. A failed candidate remains present. Do not substitute numerical-only output for the master or create extra rows for internal runs. Finalize planned pairwise comparisons after their partner results exist; no pending comparisons may be disguised as supported hypotheses.

#### 16.2 Mandatory Identity and Frozen Proposal Fields

Use `summary_schema_version=4.1` for this web-enabled fixed-set schema. This is independent of the parser version. Document all fields and allowed states in `summary_schema.md`.

| Column | Required content |
| --- | --- |
| `campaign_id`, `candidate_set_id` | Stable campaign and frozen-set identifiers |
| `summary_schema_version` | Text value `4.1` |
| `material_id`, `iteration_id` | Stable material identifiers; internal runs never increment them |
| `queue_position` | Frozen integer 1–300 |
| `material_key`, `candidate_dir` | Canonical normalized composition/prototype and its unique relative folder |
| `formula`, `structure`, `site_occupancy` | Explicit reconstructable composition, prototype, and per-site concentrations/multiplicities |
| `lattice_a_bohr`, `lattice_estimation_basis` | Frozen initial lattice parameter, verified references or assumptions, method, units, and uncertainty |
| `candidate_role`, `comparison_group_id` | `discovery`, `benchmark`, or `preplanned_comparison`; scientifically defined group |
| `selection_timestamp_utc` | Actual Phase A proposal commitment time, no later than set freeze |
| `proposal_rationale`, `physical_hypothesis` | Candidate-specific pre-calculation reasoning and testable mechanism |
| `target_properties`, `hypothesis_test_criteria` | Intended observables, expected directions, tolerances, and support/refutation/inconclusive criteria |
| `planned_comparator_ids` | Frozen material IDs or verified source/historical-run IDs; explicit reason when no quantitative comparator exists |
| `selection_evidence_summary`, `theoretical_assumptions` | Evidence actually available during Phase A, separate from unsupported assumptions |
| `initial_magnetic_model`, `baseline_settings` | Initial magnetic treatment and reconstructable baseline input settings or a hashed settings reference |
| `planned_property_stages`, `internal_validation_policy` | SCF/property branches, predeclared conditional checks, finite caps, and stop criteria |
| `expected_benefit`, `main_risks` | Mechanistic benefit and principal scientific or practical limitations |
| `intended_application` | Pre-calculation device/component design intent, not a validated recommendation |

The proposal CSV must carry these fields plus the research-evidence fields below. Detailed structured values may be stored as properly quoted JSON cells and duplicated in `proposal_frozen.json`. References must identify exact content and its access or version date; missing proposals may not be deferred to Phase B.

#### 16.3 Mandatory Research Evidence Fields

| Column | Required content |
| --- | --- |
| `internet_research_policy`, `internet_research_performed` | `allowed_required`, and `true` after verified web inspection |
| `research_mode` | `web_and_local` |
| `evidence_status` | `web_verified`, `local_verified`, `mixed_verified`, `limited`, or `theory_only` |
| `web_research_scope`, `local_evidence_scope` | Services, databases, date ranges, queries, local files, coverage, and explicit gaps |
| `web_research_reviewed_at_utc`, `local_evidence_reviewed_at_utc` | Actual inspection times; explicit `NA` and reason where a channel was unused |
| `research_review_id`, `evidence_cutoff_utc` | Initial review identity and Phase A evidence cutoff |
| `key_references`, `evidence_to_proposal` | Stable inspected source IDs, citations, URLs/DOIs or file locators, and claim-specific support/contradiction; explicit no-source marker where appropriate |
| `novelty_assessment`, `novelty_status` | Date-bounded search scope and `known_prior_art`, `searched_no_exact_match`, `not_assessed`, or `uncertain` |
| `nearest_prior_art`, `research_limitations` | Closest inspected reference or explicit absence, plus access, comparability, date, language, and coverage limitations |

Do not use `complete` to imply an exhaustive worldwide literature survey. Additional online or local evidence inspected during Phase B may be appended to post-calculation evidence records and interpretation, clearly timestamped; it must not rewrite the frozen pre-calculation evidence, rationale, hypotheses, or remaining proposals.

#### 16.4 Mandatory Mutable Execution and Analysis Fields

| Column | Required content |
| --- | --- |
| `execution_status` | `planned`, `running`, `resolved`, or `interrupted`; only resolved entries count toward completion |
| `calculation_status` | Parser-compatible `converged`, `not_converged`, or `error`; `NA` before execution; an unrealizable frozen model uses `error` with an explicit prelaunch validation reason |
| `run_count`, `solver_invocation_count`, `retry_count` | Separate counts; retry count for selected SCF is 0–5, with each internal run's own counts preserved |
| `selected_run_ids`, `property_status` | Per-property source runs and calculated/not_calculated/failed/invalid/unparsed states with reasons |
| `validation_status`, `scientific_limitations` | Geometry, provenance, numerical/model checks, uncertainty, and closure justification |
| `analysis_status`, `comparison_status` | Analysis: `pending`, `complete`, `complete_with_limitations`; comparison: `pending_partner`, `complete`, `unavailable`, `not_applicable` |
| `hypothesis_outcome`, `result_analysis` | `supported`, `partially_supported`, `not_supported`, or `inconclusive`, with substantive evidence, trade-offs, and alternatives |
| `cross_material_comparison` | Named frozen/historical comparators, actual values/units when available, and interpretation; label post hoc comparisons |
| `literature_comparison`, `comparison_source_ids` | Verified online/local reference values, conditions, limitations, or the explicit no-comparator statement |
| `device_applications`, `application_rationale` | Specific device/component roles and links to validated results, separating intent from recommendations |
| `device_requirements_missing`, `synthesis_feasibility` | Missing demonstrations, phase/ordering risks, inspected evidence, and unknowns |
| `recommended_validation`, `future_work_recommendation` | Recommendations only; no automatic changes or extension to the frozen queue |
| `application_confidence` | `supported_bulk_screen`, `hypothesis_only`, or `not_assessed` |
| `updated_utc`, `evidence_files` | Actual update time and relative paths to local metadata, notes, evidence, comparisons, and provenance |

Every resolved row needs substantive analysis, even for failure. A planned comparison may remain `pending_partner` during queue traversal if explicitly identified; finalize it as complete or unavailable during the final audit. Hypotheses depending on a missing partner stay inconclusive. All 300 final rows must have completed or limited analysis, with failures retained and explained.

#### 16.5 Numerical Columns and Parser Compatibility

Preserve all validated parser-property columns with units and normalization. Inspect the local parser's actual schema before mapping it into the master; never assume undocumented APIs or fields. Distinguish master identity/status fields from parser-prefixed diagnostics. Do not silently create ambiguous `.x`/`.y` columns.

Missing numerical results are `NA`, never zero, stale results, or fabricated values. Intermediate unconverged numbers remain diagnostics only. Preserve per-property methods, selected run IDs, sensitivities, geometry, SCF dependency, and exact output provenance. Do not rank differences smaller than their numerical uncertainty.

The bundled parser may validate older research-status enums or adaptive-decision metadata. Keep the new web-enabled schema authoritative. Use a documented local compatibility adapter if necessary; for an old evidence-status field, `web_verified`/`local_verified`/`mixed_verified` may map to `qualified`, while `limited`/`theory_only` map to `unverified`. Never invent searches, inspected sources, prior-result feedback, or rejected alternatives to satisfy legacy checks. Retain all scientific and numerical integrity checks. A parser-interface mismatch must be fixed or reported, not silently bypassed as success.

#### 16.6 Aggregation, Validation, and Logging

Before the first solver invocation, implement or verify the local master-maintenance routine using schema-only fixtures or pre-existing records; do not run a new solver as a pre-freeze test. The routine must:

1. Verify the frozen-set manifest and 300-entry identity/order mapping.
2. Read explicit material/run inventories, preserve untouched planned rows, and update only the intended material's mutable fields.
3. Join selected valid numerical properties to immutable proposal copies and mutable interpretations by `material_id`.
4. Validate per-property provenance, enum states, timestamps, frozen-field equality, source IDs and locators, missing-value reasons, and substantive material-specific narratives. Common policy labels may repeat; scientific reasoning must remain meaningful for each candidate.
5. Write UTF-8 CSV with a proper library, quote embedded commas/quotes, read back and verify values and column/row counts, then atomically replace the master while retaining a recoverable previous version.

`batch_parse_akai()` may write a separate numerical diagnostic file using an explicit raw-output inventory. It must never write `summary.csv`, recursively count copied results, or drop interpretive columns. A crash without a parser row requires an explicit failed numerical record with `NA` properties and the documented error, not removal of the material.

Update `log.txt` and the append-only journal with actual timestamps, queue position, evidence status, convergence/retries, property failures, scientific findings, master validation, and the next frozen queue action. If persistence fails, retain the previous master and durable recovery evidence; do not claim completion of unpersisted work.

Legacy adaptive columns such as `previous_result_feedback`, `feedback_signals`, `exploitation_trigger_assessment`, `why_selected_over_alternatives`, and `next_iteration_guidance` are not mandatory in this schema. Preserve them only as historical fields in migrated records; do not populate invented adaptive decisions for a fixed-set campaign.

### 17. Standard Workflow — Plan Once, Execute the Frozen Queue Once

```text
PHASE A: UPFRONT DESIGN (NO AKAIKKR EXECUTION)
A1. Read this entire specification and confirm the authorized campaign root/scope.
A2. Conduct and document the systematic web and local evidence review; record
    search strategy, source registry, research log, and evidence cutoff.
A3. Design all 300 material proposals and the fixed portfolio/comparison plan.
A4. Deduplicate and statically validate all identities, occupancies, structures,
    element constraints, initial models, hypotheses, and finite run policies.
A5. Save candidate_proposals.csv, candidate_proposals.md, campaign_plan.md,
    material folders and proposal_frozen.json files; verify full contents.
A6. Freeze the entire set and record hashes, order, timestamps, and gate report.
    Publish the locations of the complete proposal deliverables.

PHASE B: FIXED QUEUE EXECUTION (ONLY AFTER A6 PASSES)
B1. Read the complete specification before entering Phase B; verify set hashes,
    freeze gate, parser availability, and all 300 entries. No new selection step.
B2. Generate/validate the frozen inputs, individually or in one local preparation
    batch. Initialize the 300-row master and a resumable sequential queue driver.
B3. For the next unresolved frozen queue entry, execute valid go SCF first.
    If needed, perform at most five rational SCF retries in preserved attempts.
B4. Execute eligible dos/j/tc/cnd stages only with valid SCF dependencies.
    Follow magnetic branching; preserve stage-specific failures and skipped reasons.
B5. Parse with parse_akaikkr.R, validate geometry/units/provenance and apply only
    the predeclared bounded internal checks in this same material folder.
B6. Interpret against the frozen hypothesis and verified literature/frozen comparators.
    Record limitations, application assessment, and nonexecuting future-work ideas.
B7. Persist the material, result provenance, master row, log, and checkpoint.
    Advance the queue pointer to the next preselected entry and perform B3–B7.
    This is finite queue traversal, not a new-material design or feedback loop.
B8. After entry 300 is resolved, finalize pending cross-material comparisons,
    audit all records, rank eligible materials, write final_summary.txt, and stop.
```

No path from Phase B returns automatically to Phase A. No solver may start if fewer than 300 complete proposals were frozen. Frozen membership and order do not depend on successful results, Pareto discoveries, numerical failures, or periodic progress reports.

A local sequential batch script is allowed to implement B3–B7, but it must enforce the freeze gate, SCF/property dependencies, retry caps, per-material persistence, isolated paths, and resumption checks. Do not launch all property stages blindly or mark a material scientifically complete based solely on a process exit code.

### 18. Final Report (`final_summary.txt`) and Ranking

After all 300 frozen identities are resolved, audit `summary.csv`, complete or explicitly close unavailable planned comparisons, and write `final_summary.txt` in the campaign root. Include:

1. **Campaign design and compliance:** full-set proposal/freeze time, first solver start, manifest identity/hash, 300 distinct proposals, unchanged queue, declared web-research policy, review scope, and evidence cutoff. State what the recorded evidence can actually verify.
2. **Execution overview:** proposed/resolved/successful/failed/incomplete material counts, structural-family coverage, internal runs, solver invocations, retries, and explicit denominators. Separate SCF success from fully validated property availability.
3. **Scientific findings:** evidence-supported composition, structure, magnetism, DOS, exchange, and transport trends; hypothesis outcomes and unsuccessful tests.
4. **Recommended candidates:** profiles of the top 3–5 eligible materials if enough valid candidates exist; otherwise report fewer or none without fabricating successes.
5. **Prior-art comparisons:** verified online and local reference materials and values, comparability limits, search coverage, evidence cutoff, and bounded novelty status.
6. **Synthesis and device assessment:** specific component roles, bulk-screening evidence, phase/ordering uncertainty, uncalculated properties, and proposed experiments clearly separated from demonstrated feasibility.
7. **Traceability:** each recommendation's material ID, canonical folder, frozen rationale, source run/property provenance, hypothesis outcome, source IDs/URLs/DOIs, and uncertainty.
8. **Future work:** new compositions, extra calculations, and experiments recommended for a separately authorized campaign. Do not execute them or append them to the finished set.

Use transparent multi-objective reasoning or a declared scoring rule. Never treat missing data as zero, rank unconverged properties, infer thermodynamic stability from raw energies of different compositions, or equate mean-field/bulk proxies with device performance. Restrict comparisons to sufficiently compatible settings and uncertainties.

If the user stops early or the environment becomes unavailable, preserve the checkpoint and latest validated records. A partial report, if compatible with the stop instruction, must clearly distinguish planned, resolved, failed, and interrupted materials. Planned rows are not completed calculations. Do not imply that all 300 have been calculated or resolved.

### 19. Required Verification Checklist

- [ ] Was a systematic web and local evidence review completed and logged before the 300-candidate set was frozen, with real queries, inspected sources, access times, claim-level support, and limitations?
- [ ] Were all 300 complete material-specific proposals saved, deduplicated, validated, and frozen before any campaign AkaiKKR invocation, including benchmarks?
- [ ] Do the CSV, readable proposal document, individual frozen proposals, and manifest agree on identities and order?
- [ ] Are proposal/freeze/gate timestamps genuine and earlier than the first solver start?
- [ ] Did Phase B preserve the full set, hypotheses, initial models, and queue order without adaptive candidate selection or replacement of failures?
- [ ] Were verified web evidence, verified local evidence, and theoretical assumptions distinguished, with novelty claims bounded by the documented search scope and cutoff?
- [ ] Was the prescribed local binary used and were original templates preserved?
- [ ] Do realized geometry, site inventories, multiplicities, concentrations, and normalization match the intended models?
- [ ] Was converged valid SCF required before property stages, with finite retries and explicit restart provenance?
- [ ] Were the small-net-moment branch, local-moment compensation distinction, separate j/tc provenance, and total-DOS-at-EF requirements enforced?
- [ ] Were stage failures, missing spin channels, invalid values, and unavailable comparators recorded honestly rather than filled with zeros or stale output?
- [ ] Does each material key map to exactly one folder/master row, with internal runs and solver invocations counted separately?
- [ ] Were numerical settings, bounded validation triggers/caps, and all selected property source runs preserved?
- [ ] Were scientific analyses and application limitations retained in the master, with a content-preserving CSV round-trip?
- [ ] Were pending comparison partners finalized or explicitly marked unavailable without changing the candidates?
- [ ] Did all resolved failures retain their original proposal and honest failure analysis, without creating substitute materials?
- [ ] Were frozen hashes checked, execution checkpoints saved, and live jobs inspected before recovery to avoid duplicate launches?
- [ ] Does the final report describe evidence-supported rankings, research-coverage limitations, and actual completion counts?
- [ ] Did the campaign stop after the 300-entry queue and final audit, leaving future ideas unexecuted?

### 20. Persistent State, Recovery, and Termination

Maintain `campaign_state.csv`, an atomic `campaign_state.json`, and append-only `campaign_events.jsonl`. Required fields include `campaign_id`, `candidate_set_id`, `target_material_count=300`, `proposed_unique_material_count`, `resolved_unique_material_count`, `next_queue_position`, `current_material_id`, `current_run_id`, `phase`, `next_action`, `last_event_utc`, `solver_job_id`, `solver_workdir`, `last_validated_master`, `specification_revision_or_hash`, `last_spec_reload_utc`, `frozen_manifest_hash`, `internet_research_policy`, `internet_research_performed`, `research_mode`, and `user_stop_requested`.

Use phases `planning`, `freeze_validation`, `frozen_ready`, `input_preparation`, `scf`, `properties`, `validate`, `interpret`, `persist`, `waiting_solver`, `final_audit`, `complete`, `user_stopped`, `integrity_blocked`, or `runtime_unavailable`. A progress milestone is not completion. Timestamps must come from the system clock in UTC; retain original events and append any genuine clock-correction explanation.

Before launch, persist the exact input/output paths, stage, input/potential hashes, and dependencies. After launch, record the actual process/session/job ID. On completion, record the actual exit code and parser/validation result. Never infer scientific validity from process exit alone.

After material closure, atomically persist records, increment the resolved count once, and advance the saved pointer to the next unresolved entry in the frozen list. Do not invoke new candidate design, a new portfolio-wide search, or a per-material full-specification reload ritual. Targeted web research may update evidence and interpretation under Section 6.7, but it cannot change the frozen set or trigger unplanned calculations. Continue the authorized queue while runtime/tools permit, without asking for approval after every material or ten-material block.

Read the full specification at initialization, at the Phase A–B boundary, after context recovery, and whenever its hash changes. On recovery, verify the manifest and proposal hashes, load the checkpoint and current-material journal, inspect any live process and existing outputs, and resume the saved stage without duplicate launch or new candidate selection. A changed specification must be reconciled with the frozen campaign; never silently regenerate the list.

Use bounded real process waits/polls with periodic progress communication; a quiet solver is not automatically finished. Do not assume an unregistered background job will wake the conversation or claim indefinite autonomous execution. If continuation is genuinely unavailable, save the exact resumption action and report the actual incomplete state.

Terminal conditions are completed queue plus final audit/report, explicit user stop/cancellation, or an actual integrity/access/runtime blocker after bounded recovery. A single candidate failure or evidence gap is not a campaign terminal condition. Loss of web access after a successfully frozen Phase A is not by itself a calculation blocker; record its effect on later interpretation. Manifest corruption that prevents identifying the frozen work is an integrity blocker. Do not silently alter the target count, replace materials, start a second campaign, or claim completion to escape a blocker.

### 21. Mandatory Scientific Integrity Checks (Apply Before Ranking)

**Input and realized geometry.** Before execution, validate type/atom counts, nonnegative concentrations and per-site sum=1, composition including multiplicity, external fields, structural prototype and atomic-coordinate convention. In AkaiKKR `sc` means simple cubic; use a valid tetragonal/general lattice for an intended tetragonal structure. Merely adding c/a to `sc` does not establish a tetragonal calculation. Distinguish Cartesian positions in units of a from positions expressed using primitive basis suffixes a/b/c. After execution, use the realized `bravais`, primitive vectors, volume, positions and component table; compare them with the intended structure. Reject an ignored c/a or incompatible volume before any physical recommendation. An input echo is not the realized crystal. Do not call a geometry “corrected” without checking the new output.

**Real atoms and normalization.** Count real atoms as the sum over actual crystallographic sites and occupied non-vacancy component probabilities. Repeated reports of an empty sphere in go/dos/j/tc are not new vacancies. Preserve fractional real-atom counts for vacancy CPA. Missing inventory is NA/invalid, never 1. Store energies and moments per actual calculation cell and per real atom, with `M_atom=M_cell/N_real` and `E_atom=E_cell/N_real`. If formula-unit values are useful, add explicit separately named columns and a declared conversion factor. Never multiply `a_bohr`, overwrite raw energies or rename a primitive cell to create formula-unit normalization.

**SCF and stage completion.** A total-energy line alone does not establish convergence. Require complete termination, absence of fatal errors, and converged final SCF residual/explicit convergence evidence. Retain unconverged intermediate numbers only in diagnostics; never publish them as validated properties. A converged SCF does not establish that dos/j/tc/cnd succeeded. Inspect every stage for fatal errors and missing property tables. AkaiKKR fixed-potential postprocessing may print “no convergence” with maxitr=0/1, record=2nd and outtyp=quit; that is not a new converged SCF. It is usable only with an explicitly linked, compatible converged zero-field SCF and validated restart provenance. Preserve input/potential hashes and process exit codes in execution manifests. Do not infer dependencies from similarly named folders.

**Magnetic state and local moments.** Seed fields are diagnostics, not selected zero-field material properties. Release the field and converge the final state. Keep site/type × component × element identifiers, occupation and multiplicity for every local moment. Never key different Mn or Fe sites by element alone. Check the small-net-moment branch using correctly normalized real atoms. Default: below 0.05 muB/atom skip j/tc and record NA with a reason. Nonzero opposing local moments identify a potentially compensated state, not automatic nonmagnetism. An exception for a compensated state requires a frozen scientific justification, a documented order/exchange treatment, and an explicit parser override; label its transition scale as an assumed-order magnetic transition, not an experimentally established Curie temperature. SRA/nrl orbital zeros mean SOC was not calculated; do not promote them as a predicted zero orbital moment.

**Exchange and Tc.** Keep `Tc_j_K` (finite real-space range) and `Tc_tc_K` (tc mode) separately. The canonical `curie_temp_K` is the validated tc-mode value only. Missing/failed tc remains NA; do not silently substitute j. Record both settings and range sensitivity and compare the same method across materials. Do not choose whichever agrees with experiment. Read the entire exchange-pair table, identify the minimum positive distance and retain all inequivalent nearest pairs, site/component labels and multiplicities. Do not call the first printed pair J1. A single `J1_meV` is populated only when the nearest shell has a unique value; otherwise leave that scalar NA with `J1_status` explaining the multiple bonds. The printed distance is d/a; use the actual a to convert to bohr and angstrom.

**DOS and transport.** Interpolate total DOS at EF only inside the sampled energy interval. Never use integrated DOS, extrapolate from the nearest energy outside the interval or duplicate a missing magnetic spin channel. Check finite nonnegative conductivities, sigma_total=sigma_up+sigma_down within printed precision, positive resistivity and polarization in [-1,1]. Distinguish DOS polarization, Kubo conductivity polarization, PCAR, TMR and their sign/temperature/disorder conventions. Validate broadening/k-mesh sensitivity for claims affected by that uncertainty. Do not rank differences below uncertainty. A static cubic proxy versus an orthorhombic experiment can suggest a structural explanation, not establish causation without a controlled comparison.

**Identity and campaign scope.** Keys use normalized composition plus a documented canonical prototype. Exclude magnetic seeds, CPA occupancy percentages, numerical settings and formula multiples. At fixed composition and prototype, an order/occupancy change is an internal run. In particular, Co2CrAl L21 and its Co/Cr antisite CPA test belong to one material. Resolve structural aliases explicitly instead of appending a suffix to bypass duplicate checks. A genuine B2/A2 or other phase change may remain distinct. Observe the element constraints in Section 5; benchmark status does not waive the stated Pt/Pd/Ir upper bound. Use benchmarks to diagnose methods, within the frozen portfolio and multi-component-disorder objective. Record the information gain and an explicit budget/stopping condition for calibration sequences.

**Interpretation and evidence.** Recompute all acceptance predicates from the frozen criteria and validated fields. Missing values mean inconclusive, not pass, zero or fail-by-invention. Check a claim of Pareto dominance against every relevant objective and uncertainty. After a parser/geometry correction, revise affected comparisons, pass/fail labels, interpretations, and final rankings; retain an explicit correction history and keep the frozen queue unchanged. Keep the original hypothesis frozen. Record calculation-dependent interpretation in both metadata/summary and notes.txt. Use a proper CSV writer and strict read-back of column counts, values, units, non-ASCII text, URLs and quotes. Verify time ordering, status enums, source IDs, URLs/DOIs, and exact locators. Missing or inaccessible sources limit evidence status and claims. Web research is allowed, but fabricated completeness or source inspection is forbidden.

### 22. Parser v4 API, Provenance and Safe Migration

Use the supplied Base R parser v4.0 or later. Source it without running legacy finalize/normalize scripts. Those scripts may hard-code obsolete values, force status=converged, rescale cells or reinsert the audited errors.

```r
source("parse_akaikkr.R")
# Inspect just the new SCF before deciding whether to run properties.
go <- parse_akai_output("material_XXX/runs/run_YYY/output_go.out")
# Both tests matter: numerical convergence and scientific validity.
scf_eligible <- go$convergence_status == "converged" &&
                go$validation_status == "valid"
# For a fully executed run with separate files:
p <- parse_akai_run("material_XXX/runs/run_YYY")
row <- akai_result_to_df(p)
print(p$stage_status)
print(p$issues)
# Write to a NEW path during migration, retaining old records.
write_akai_result(p, "material_XXX/runs/run_YYY/result_v4.csv")
```

- `parse_akai_output(path, scf_file=NULL, compensated_exchange_justification=NULL)` accepts a single stage or a legacy concatenated output. It splits by solver mode, selects the last go and excludes earlier properties. A property-only file needs an explicit validated SCF dependency. The absence of that dependency produces unvalidated results, not implicit reuse of another file.
- `parse_akai_run(run_dir, scf_file="output_go.out", stage_files=..., compensated_exchange_justification=NULL)` assembles stage files explicitly. For an actual final `output_go_relax.out` or a parent-run dependency, pass that exact file. Do not guess that output_go.out is final. The default stage names are output_dos.out, output_j.out, output_tc.out and output_cnd.out. Missing stages stay missing. Do not use an old successful output left over from a retry: preserve attempts separately and select the current attempt's exact files.
- `akai_result_to_df(p)` and `parse_akai_to_df(path, ...)` retain the original core numerical column names but add parser-prefixed validation fields, Tc source/method fields, actual lattice information and J1/branch statuses. `element_spin_moments` now uses site/type:component:element keys. Full detail remains in `p$site_moments`, `p$exchange_pairs`, `p$nearest_exchange_pairs`, `p$stage_status`, `p$provenance`, `p$structure` and `p$diagnostics`. Diagnostics are not validated results.
- `status`/`convergence_status` describes the selected SCF. Also inspect `parser_validation_status`/`validation_status` and the per-stage status map. Geometry-invalid or seeded states cannot be selected for zero-field material recommendations even when SCF numerically converged. A failed j stage need not erase an independently valid tc or DOS stage.
- `write_akai_result(p, new_path)` writes a numerical CSV plus `_sites.csv`, `_exchange_pairs.csv`, `_nearest_pairs.csv`, `_stages.csv` and `_provenance.csv` sidecars. It refuses existing destinations by default and refuses writing summary.csv. Explicit overwrite is allowed only after preserving history and validating the replacement. Normalize all paths relative to the recorded run; retain exact source path/line, method, mesh, broadening, units and normalization.
- `canonical_material_key(composition, prototype)` normalizes formula multiples and common occupancy suffixes. It is a helper, not a crystallographic phase classifier. Register a genuine new prototype and its alias mapping explicitly. When rebuilding an inventory, compare against OTHER material IDs; reopening the same ID does not count as a collision or new material.
- `validate_material_record(metadata, p, runs=..., literature=..., existing_keys=..., prototype=...)` returns semantic issues, including status enums, chronology, shifted/missing source URLs, illegal heavy-element fractions and known identity collisions. Call it through the schema-compatible master-maintenance routine described in Section 16.5 before publishing each updated material result; retain its numerical/scientific checks without requiring fabricated legacy research decisions. It is not a complete replacement for the full Section 21 checklist, input concentration validation, restart hashes, all mandatory narratives or source-claim reading. Record web and local evidence honestly, using the explicit compatibility mapping in Section 16.5 if the bundled validator only accepts legacy research enums; fix malformed or inaccessible verified-source records by quarantining them and downgrading evidence status, then continue.
- `batch_parse_akai(..., files=c(...))` requires an explicit raw-output inventory and produces diagnostics only. It never recursively imports historical result.csv copies. It refuses summary.csv/result.csv as its destination; never count its rows as unique materials without an identity-aware join.

For legacy data, preserve originals and build a separate v4 numerical staging table. Never mix v3 and v4 numerical rows without an explicit per-row parser version and validation state. Revise summary_schema.md and the local master-maintenance routine to accept the added columns without colliding with metadata fields. Read each run inventory and exact property provenance; verify full CSV content after writing, not just row and column counts. Update interpretations and validation decisions only after comparing them to the corrected values. Geometry errors require new correctly modeled calculations; reparsing cannot repair the underlying Hamiltonian. Current-file editing does not itself authorize those recalculations or a bulk rewrite of historical results.

Regression acceptance before using a changed parser: repeated vacancy reports; fractional vacancy CPA; missing atom inventory; FePt/FeNi/CrO2 ignored c/a; final failed SCF after an earlier success; truncated output; fatal property error; fixed-potential maxitr=1 output linked to a converged SCF; opposite moments on same-element sites; separate j/tc values; nearest-shell selection and distance units; missing spin DOS; EF outside the mesh; scientific notation; identity duplicates; clock reversals; malformed citations; inaccessible sources; and missing evidence with an honest research record rather than an inappropriate campaign stop. Also check the 300-entry freeze gate, frozen-field equality, and web-enabled schema mapping in the campaign driver; these are not claimed to be built-in parser features.


Official method addresses to inspect and register during the web evidence review:
- AkaiKKR input and realized geometry: https://academeia.github.io/AkaiKKR_Documents/input_en
- AkaiKKR j/tc methods and distance units: https://academeia.github.io/AkaiKKR_Documents/jij

### 23. Adoption and Legacy Campaign Boundaries

This is a prospective web-enabled fixed-set protocol. Editing this file alone does not start or resume calculations, migrate data, or stop/alter an already running solver.

For a new authorized campaign, complete the web and local research, proposal, and freeze work of Phase A for all 300 materials before Phase B. Historical local calculations may inform Phase A when their provenance is inspected, but they must not be presented as new calculations performed after the freeze.

An already running adaptive campaign cannot retroactively satisfy the requirement that all 300 proposals existed before its first calculation. Preserve its original proposals, records, timestamps, material IDs, research history, and results. Do not backdate a manifest or research review, invent missing searches or design decisions, or claim sources were inspected when they were not.

If the user explicitly asks to adopt this protocol mid-campaign, preserve the active calculation's folder and resolve its actual state before any authorized transition. Record that the earlier work is legacy, define the revised scope explicitly, and freeze all remaining authorized candidates before further solver launches. Label this as a documented legacy continuation, not a fully compliant fresh 300-material campaign. Do not assume a new 300 calculations or replace the remaining count without user authorization.

Keep numerical/parser migration and material deduplication safeguards in Sections 15 and 22. Map older summary schemas explicitly; retain legacy adaptive fields as historical evidence only. New web-research proposal fields must reflect actual contemporaneous planning, with missing historical data labeled `legacy_not_recorded` rather than invented.

After adoption, online research is allowed under this specification, but adaptive candidate selection remains prohibited. Research found after freeze may update interpretation and uncertainty only; any change to candidate membership, identity, order, or frozen hypothesis requires a separately authorized and documented campaign revision.
