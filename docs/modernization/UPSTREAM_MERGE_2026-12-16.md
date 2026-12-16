# Upstream Merge 2026-12-16 — Hermes v1.0.4 pinned release intake

- Commissioned by the daily upstream-sync round (auto-go, Volmarr ruling 2026-11-24): pin v1.0.2 -> v1.0.4 (v1.0.3, released 2026-12-12, superseded by v1.0.4 before this round ran).
- v1.0.4 released 2026-12-14; delta at commission: 2168 commits HEAD..v1.0.4.
- Reviewed merge 38493c4512 on integration/upstream-2026-12-16; banked to main as a fast-forward of that merge.
- Conflicts (1), resolved preserving fork behavior:
  - uv.lock — took the upstream lock, then regenerated with `uv lock` (337 packages resolved; fork-local huginn v1.0.0 + muninn v1.0.0 added back, matching the prior intake pattern).
  - README.md was not touched by this merge; no fork/team content lost. The secrets doc auto-merged cleanly with the fork exact-value redactor content intact.
- Checks (campaign method, .venv Python + pytest, tests/plugins/test_volmarr_*.py + test_kista_*.py): merged tree 1353 passed / 2 failed / 1 skipped. The 2 failures (test_volmarr_persona_live_gate::test_gate_opt_in_profile_gets_kernel_on_both_channels, test_volmarr_voice_runner::test_real_loopback_runner_delivers_canonical_stdin_event_then_eof) are identical to the v1.0.2 intake merged-tree record and are standing baseline live-gate failures — zero regressions. Log: ~/hermes_contracts_2026-12-16.log on purplelongship.
- Native smoke: Hermes Agent v1.0.4+507.g38493c4 (2026.9.24), local 38493c45.
- Lock pin updated in docs/modernization/integration-lock.json (v1.0.4_commit 3158e0779a, v1.0.4_tag_object 1afa1d5329; v1.0.3_commit 0d1146454c also recorded).
