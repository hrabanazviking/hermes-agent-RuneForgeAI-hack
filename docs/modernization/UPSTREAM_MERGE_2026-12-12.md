# Upstream Merge 2026-12-12 — Hermes v1.0.2 pinned release intake

- Commissioned by the daily upstream-sync round (auto-go, Volmarr ruling 2026-11-24): pin v1.0.0 -> v1.0.2.
- v1.0.2 released 2026-12-10; delta at commission: 1602 commits HEAD..v1.0.2.
- Reviewed merge 0762254870 on integration/upstream-2026-12-12; banked to main as f728df1320.
- Conflicts (3), resolved preserving fork behavior:
  - README.md — kept the fork's custom README exactly (ours). Hand-verified: no fork/team content lost.
  - apps/docs/content/en/user-guide/secrets/index.md — kept the fork's exact-value redactor paragraph under upstream's renamed 'Agents and shared vaults' heading with its {#profiles-and-shared-vaults} anchor.
  - uv.lock — regenerated with `uv lock` (335 packages resolved).
- Checks (campaign method, .venv Python 3.14.9 + pytest 9.2.0, tests/plugins/test_volmarr_*.py + test_kista_*.py): merged tree 1353 passed / 2 failed / 1 skipped. The 2 failures (test_volmarr_persona_live_gate::test_gate_opt_in_profile_gets_kernel_on_both_channels, test_volmarr_voice_runner::test_real_loopback_runner_delivers_canonical_stdin_event_then_eof) are identical to the v1.0.0 intake merged-tree record and are standing baseline live-gate failures — zero regressions. Log: ~/hermes_contracts_2026-12-12.log on purplelongship.
- Native smoke: Hermes Agent v1.0.2+505.gf728df1 (2026.9.24), local f728df13.
- Lock pin updated in docs/modernization/integration-lock.json (v1.0.2_commit 750c82d8c6, v1.0.2_tag_object 1b2bfa83bc).
