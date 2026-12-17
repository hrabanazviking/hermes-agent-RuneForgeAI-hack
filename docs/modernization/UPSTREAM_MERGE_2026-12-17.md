# Upstream Merge 2026-12-17 — Hermes v1.0.6 pinned release intake

- Commissioned by the daily upstream-sync round (auto-go, Volmarr ruling 2026-11-24): pin v1.0.4 -> v1.0.6 (v1.0.5, released 2026-12-16, superseded by v1.0.6 the same day before this round ran).
- v1.0.6 released 2026-12-16; delta at commission: 1776 commits HEAD..v1.0.6.
- Reviewed merge 22f108a416 on integration/upstream-2026-12-17; banked to main as a fast-forward of that merge.
- Conflicts: NONE. The merge completed cleanly — no conflict resolutions were needed this intake.
  - README.md was not touched by this merge; no fork/team content lost.
  - uv.lock auto-merged cleanly; no regeneration needed (contrast the v1.0.4 intake).
- Checks (campaign method, .venv Python + pytest, tests/plugins/test_volmarr_*.py + test_kista_*.py): merged tree 1353 passed / 2 failed / 1 skipped in 1059.82s. The 2 failures (test_volmarr_persona_live_gate::test_gate_opt_in_profile_gets_kernel_on_both_channels, test_volmarr_voice_runner::test_real_loopback_runner_delivers_canonical_stdin_event_then_eof) are identical to the v1.0.4 intake merged-tree record and are standing baseline live-gate failures — zero regressions. Log: ~/hermes_contracts_2026-12-17.log on purplelongship.
- Lock pin updated in docs/modernization/integration-lock.json (v1.0.6_commit bfc3c81caa, v1.0.6_tag_object adeacc77fa; v1.0.5_commit e84079c395 also recorded; fork_commits_since_merge_base 509).
