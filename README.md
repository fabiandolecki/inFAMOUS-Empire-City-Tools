# inFAMOUS · Empire City Tools

Study cell placement, visibility and surface coverage for BCUS98119. Start with [ec_scene.py](tools/ec_scene.py) and the [map research log](https://github.com/fabiandolecki/inFAMOUS-Map-Progress).

## Scope

This snapshot preserves the original tools and tests layout. Shared Python imports are copied into tools. Some scripts depend on local project settings, staged files, Blender or capture data excluded from Git. Review paths before running scripts that write files.

## Primary tools

- [build_cell_signatures.py](tools/build_cell_signatures.py)
- [ec_bind_city.py](tools/ec_bind_city.py)
- [ec_blender.py](tools/ec_blender.py)
- [ec_bridges.py](tools/ec_bridges.py)
- [ec_capture.py](tools/ec_capture.py)
- [ec_catalog.py](tools/ec_catalog.py)
- [ec_catalog_proxy.py](tools/ec_catalog_proxy.py)
- [ec_check_unified.py](tools/ec_check_unified.py)
- [ec_connected.py](tools/ec_connected.py)
- [ec_connected_audit.py](tools/ec_connected_audit.py)
- [ec_core_draws.py](tools/ec_core_draws.py)
- [ec_core_graph.py](tools/ec_core_graph.py)
- [ec_coverage_audit.py](tools/ec_coverage_audit.py)
- [ec_cross.py](tools/ec_cross.py)
- [ec_cutout_retest.py](tools/ec_cutout_retest.py)
- [ec_deck_capture.py](tools/ec_deck_capture.py)
- [ec_extra_draws.py](tools/ec_extra_draws.py)
- [ec_gap_survey.py](tools/ec_gap_survey.py)
- [ec_gate.py](tools/ec_gate.py)
- [ec_gate_blend.py](tools/ec_gate_blend.py)
- [ec_gate_check.py](tools/ec_gate_check.py)
- [ec_gate_selection.py](tools/ec_gate_selection.py)
- [ec_graph_support.py](tools/ec_graph_support.py)
- [ec_gurney.py](tools/ec_gurney.py)
- [ec_landmarks.py](tools/ec_landmarks.py)
- [ec_link_support.py](tools/ec_link_support.py)
- [ec_linked.py](tools/ec_linked.py)
- [ec_material_capture.py](tools/ec_material_capture.py)
- [ec_material_imposters.py](tools/ec_material_imposters.py)
- [ec_materials.py](tools/ec_materials.py)
- [ec_probe_a32.py](tools/ec_probe_a32.py)
- [ec_remaining.py](tools/ec_remaining.py)
- [ec_residuals.py](tools/ec_residuals.py)
- [ec_review.py](tools/ec_review.py)
- [ec_review_class.py](tools/ec_review_class.py)
- [ec_runtime_audit.py](tools/ec_runtime_audit.py)
- [ec_runtime_blend.py](tools/ec_runtime_blend.py)
- [ec_runtime_check.py](tools/ec_runtime_check.py)
- [ec_scene.py](tools/ec_scene.py)
- [ec_secondary.py](tools/ec_secondary.py)
- [ec_selector_audit.py](tools/ec_selector_audit.py)
- [ec_shared.py](tools/ec_shared.py)
- [ec_sources.py](tools/ec_sources.py)
- [ec_station_blend.py](tools/ec_station_blend.py)
- [ec_station_support.py](tools/ec_station_support.py)
- [ec_stations.py](tools/ec_stations.py)
- [ec_surface_gaps.py](tools/ec_surface_gaps.py)
- [ec_texture_counts.py](tools/ec_texture_counts.py)
- [ec_two_residual.py](tools/ec_two_residual.py)
- [ec_two_stage.py](tools/ec_two_stage.py)
- [ec_unified.py](tools/ec_unified.py)
- [ec_validate.py](tools/ec_validate.py)
- [ec_verify_connected.py](tools/ec_verify_connected.py)
- [ec_visibility.py](tools/ec_visibility.py)
- [empire_reference_probe.py](tools/empire_reference_probe.py)

## Local setup

Open PowerShell in the repository root. Create a Python environment with `python -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Check the imports of the selected script for optional libraries. Blender scripts require Blender’s Python environment. Keep local inputs in the relative staging layout expected by each script. Generated reports, exports and game data stay outside Git.
