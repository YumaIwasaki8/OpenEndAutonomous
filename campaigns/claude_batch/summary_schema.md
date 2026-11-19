# summary.csv schema (summary_schema_version = 4.1)

`summary.csv` has one row per frozen material_id (exactly 300 rows) and is maintained only by `tools/master.py`. A row has three column groups:

- the immutable proposal columns, copied from `candidate_proposals.csv` and checked for equality on every write;
- the mutable execution and analysis columns;
- parser numerical columns, prefixed `num_`.

## Identity and normalization

- `material_key` is the real-atom composition (vacancies excluded) normalized to fractions, sorted by element symbol, with 8 decimals, followed by `|` and the prototype. This matches `parse_akaikkr.R::canonical_material_key`.
- Prototype aliases: L21B→L21, DO3→D03, bcc→A2, fcc→A1.
- Prototypes used: L21, D03, XA (Hg2CuTi), Y (LiMgPdSn), C1B (MgAgAs, with empty 4d site), B2, L12, A2, A1.

## Proposal columns (frozen)

The proposal columns are the same as `candidate_proposals.csv`:

- identity: campaign_id, candidate_set_id, summary_schema_version, material_id, iteration_id, queue_position, material_key, candidate_dir;
- structure: formula, structure, site_occupancy (JSON), lattice_a_bohr, lattice_estimation_basis;
- design: candidate_role, comparison_group_id, selection_timestamp_utc, proposal_rationale, physical_hypothesis, target_properties, hypothesis_test_criteria, planned_comparator_ids, selection_evidence_summary, theoretical_assumptions;
- model: initial_magnetic_model, baseline_settings (JSON), planned_property_stages, internal_validation_policy, expected_benefit, main_risks, intended_application;
- research: internet_research_policy, internet_research_performed, research_mode, evidence_status, web_research_scope, local_evidence_scope, web_research_reviewed_at_utc, local_evidence_reviewed_at_utc, research_review_id, evidence_cutoff_utc, key_references, evidence_to_proposal, novelty_assessment, novelty_status, nearest_prior_art, research_limitations.

## Mutable columns and allowed states

| Column | Allowed states / content |
|---|---|
| execution_status | planned, running, resolved, interrupted |
| calculation_status | converged, not_converged, error, NA (before execution) |
| run_count, solver_invocation_count, retry_count | integers (retry_count 0–5 for the selected SCF) |
| selected_run_ids, property_status | `stage=run_id:status:reason` lists |
| validation_status | parser validation status plus campaign checks |
| scientific_limitations | free text |
| analysis_status | pending, complete, complete_with_limitations |
| comparison_status | pending_partner, complete, unavailable, not_applicable |
| hypothesis_outcome | supported, partially_supported, not_supported, inconclusive |
| result_analysis, cross_material_comparison, literature_comparison | free text |
| comparison_source_ids | source IDs |
| device_applications, application_rationale, device_requirements_missing, synthesis_feasibility, recommended_validation, future_work_recommendation | free text |
| application_confidence | supported_bulk_screen, hypothesis_only, not_assessed |
| updated_utc | ISO 8601 UTC timestamp |
| evidence_files | relative paths |

## Numerical columns (`num_` prefix)

These are taken from the selected run's R-parser row, using `akai_result_to_df()` column names:

- status, a_bohr, natm_cell, natm_real;
- total_energy_raw_Ry, total_energy_Ry_atom, total_energy_eV_atom, fermi_energy_Ry;
- total_moment_cell, total_moment_atom, element_spin_moments;
- Tc_j_K, Tc_tc_K, curie_temp_K (tc-mode only), J1_meV, J1_status, J1_dist_bohr;
- dos_up_ef, dos_down_ef, dos_total_ef (states/Ry/cell), P_DOS;
- conductivity_total, conductivity_up, conductivity_down (a.u.), P_sigma, resistivity_micro_ohm_cm;
- magnetic_branch, parser_validation_status, parser_issues, parser_stage_status.

## Conventions

- Energies and moments are per actual calculation cell and per real atom.
- Polarization is defined as (up − down)/(up + down), where majority (up) is the spin channel parallel to the net moment, as reported by AkaiKKR.
- Missing values are written as NA together with a reason; they are never written as 0.

## Legacy compatibility

Legacy parser validator fields are mapped as follows:

- literature_search_status: web_verified/local_verified/mixed_verified map to `qualified`; limited/theory_only map to `unverified`.

Legacy adaptive columns are not used.
