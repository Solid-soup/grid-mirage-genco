# Repository agent guidance

Follow SS-MDREC-001 in Solid-soup/layer-energy-platform (proposed PR #1678) and local governance. Resolve current HEAD, open PRs and exact-head CI before changes.

## Scientific and engineering rules
Follow TECHNICAL_REPORT.md and existing src/ and results/ workflows. Preserve Mirror, Butterfly, Physics Lens and hybrid Newton–Raphson checks as distinct experiments. Use official held-out splits and GraphKit pipeline; record checkpoint/data hashes, precision, seeds, scenario counts and solver tolerances. Preserve independent AC reference in src/acgrid.py and measurement floor. Inspect run_all_checkpoints.sh before execution; avoid unnecessary downloads and verify licenses. Do not generalize eight checkpoint results to all grid models or claim new inference without running it.

## Execution and handoff
Inspect existing source, manifests and CI; recover historical work before rebuilding. Reproduce failures, fix root causes, add relevant regression tests, commit scoped changes and prefer existing PRs. Verify exact-head CI and independent review before integration. No secrets, destructive operations or unauthorized publication. Record actual tests, SHA, PR, evidence, blockers and next executable action. Continue independent approved work if blocked.
