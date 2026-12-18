# Upstream Merge 2026-12-18 — Hermes v1.0.7 pinned release intake

- Commissioned by the daily upstream-sync round (auto-go, Volmarr ruling 2026-11-24): pin v1.0.6 -> v1.0.7.
- v1.0.7 released 2026-12-18 (tag tip 364f658202, 2026-12-18 00:08 -0500); delta at commission: 489 commits HEAD..v1.0.7.
- Reviewed merge 79973f0bc6 on integration/upstream-2026-12-18; banked to main as a fast-forward of that merge.
- Conflicts: NONE. The merge completed cleanly — no conflict resolutions were needed this intake.
  - README.md was not touched by this merge; no fork/team content lost.
  - uv.lock auto-merged cleanly (4 lines); no regeneration needed.
- Checks (campaign method, .venv Python + pytest, tests/plugins/test_volmarr_*.py + test_kista_*.py): merged tree 1351 passed / 4 failed / 1 skipped in 4094.86s. Two failures (test_volmarr_persona_live_gate::test_gate_opt_in_profile_gets_kernel_on_both_channels, test_volmarr_voice_runner::test_real_loopback_runner_delivers_canonical_stdin_event_then_eof) are identical to the v1.0.6 intake merged-tree record — standing baseline live-gate failures. Two further failures (test_volmarr_persona_runtime::test_no_config_compiles_to_none_and_packet_is_silent, test_volmarr_routines::test_frequent_run_pulses_and_counts_pending_goals) occurred only while three check suites ran concurrently at load average ~19; both pass standalone on the merged tree (2 passed in 7.86s) — load flakes, zero regressions vs baseline. Log: ~/hermes_contracts_2026-12-18.log on purplelongship.
- Lock pin updated in docs/modernization/integration-lock.json (v1.0.7_commit 364f658202, v1.0.7_tag_object af27ee1fbc; fork_commits_since_merge_base 1000).
