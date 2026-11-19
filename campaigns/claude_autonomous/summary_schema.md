# summary.csv schema (summary_schema_version 3.1)

One row per canonical material (material_id / material_key). Built only by `tools/campaign.R master`
from `material_index.csv` -> `<material_dir>/metadata.csv` (narrative + identity) joined by `material_id`
with `<material_dir>/result.csv` (material-level numerical selection from the validated run).

## Identity / normalization
- `material_key` = `canonical_material_key(composition, prototype)` from parse_akaikkr.R v4.0: elements sorted
  alphabetically, fractions normalized per real atom to 8 decimals, prototype alias-resolved
  (L21b->L21, DO3->D03, BCC->A2, FCC->A1, ...). CPA occupancy, magnetic seeds and numerical settings are not
  part of the key; same key => internal run in the existing folder.
- `iteration_id` = material-level; internal runs never increment it.

## Numerical columns (from parser v4.0 `akai_result_to_df`, units)
- total_energy_raw_Ry (Ry/cell), total_energy_Ry_atom, total_energy_eV_atom (per REAL atom; vacancies excluded)
- fermi_energy_Ry / _eV; total_moment_cell (muB/cell), total_moment_atom (muB/real atom)
- element_spin_moments: `type:c<component>:Element=value` (muB per atom of that component)
- dos_up_ef, dos_down_ef, dos_total_ef (states/Ry/cell, total DOS interpolated at E_F); P_DOS=(up-down)/(up+down)
  NOTE sign: AkaiKKR spin labelling is used as printed; P_DOS<0 means minority-dominated DOS at E_F.
- conductivity_total/up/down (a.u., Kubo-Greenwood CPA with vertex corrections as implemented), P_sigma, resistivity_micro_ohm_cm
- Tc_tc_K (tc mode, canonical curie_temp_K), Tc_j_K (j-mode estimate, kept separate), J1_meV only if unique nearest shell
- parser_scf_status (renamed from parser `status`), parser_validation_status, parser_stage_status, magnetic_branch
- run_count, selected_run_ids, solver_invocations (material-level)
- Collisions between result.csv and metadata.csv names are resolved by prefixing the result column with `parser_`.

## Narrative / decision columns
All Section 16.2-16.4 fields; plus `spec_reload_utc`, `specification_hash`, `record_validation_issues`.
`property_status` = parser stage map (stage=status:reason) + optional agent note after ` | `.
