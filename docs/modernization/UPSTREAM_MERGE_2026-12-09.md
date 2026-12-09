# Upstream Merge 2026-12-09 -- pinned release intake v0.23.6 -> v1.0.0

- Commissioned by the daily upstream-sync round (auto-go, Volmarr 2026-11-24): upstream released v1.0.0 on 2026-12-08; delta at commission 4,716 commits (HEAD..v1.0.0).
- Reviewed merge 681f8cebb2 on integration/upstream-2026-12-09: git merge --no-ff v1.0.0. Upstream main was NOT merged (pinned-release intakes only).
- Conflicts (3), all resolved preserving fork behavior:
  - README.md: kept the fork's custom README exactly (checkout --ours). The upstream side would have appended Nous's generic Migrating/Contributing/Community/License tail after the fork's own Licenses and Attribution + RuneForgeAI closing; no fork or team content lost (hand-verified: fork README byte-identical to pre-merge).
  - website/docs/user-guide/secrets/index.md: kept the fork's exact-value redactor paragraph (documents agent/redact_vault_values.py behavior) and took upstream's renamed heading "Agents and shared vaults" with its {#profiles-and-shared-vaults} anchor, so old links keep working.
  - uv.lock: regenerated with `uv lock` (340 packages; huginn v1.0.0 and muninn v1.0.0 added).
- agent/redact_vault_values.py auto-merged clean this time (no conflict).
- Checks (campaign method, .venv Python 3.14.9 + pytest 9.2.0, tests/plugins/test_volmarr_*.py + test_kista_*.py):
  - Merged tree, run twice, identical: 1,353 passed / 2 failed / 1 skipped (~14.5 min each).
  - Unmerged tree (main bfa7df81) same day, run twice, identical: 1,281 passed / 74 failed / 1 skipped.
  - Both merged-tree failures -- test_volmarr_persona_live_gate.py::test_gate_opt_in_profile_gets_kernel_on_both_channels and test_volmarr_voice_runner.py::test_real_loopback_runner_delivers_canonical_stdin_event_then_eof -- are members of the baseline 74 (verified name-by-name against the full baseline list, ~/hermes_baseline_full.log). Zero regressions; the intake clears 72 baseline failures. Persona gate also passes standalone on both trees (3/3 merged); voice runner fails standalone on baseline too (loopback connect refused, environment).
  - Logs: ~/hermes_contracts.log, ~/hermes_contracts2.log, ~/hermes_baseline_full.log on purplelongship.
- Native smoke: Hermes Agent v1.0.0+502.g681f8ce (2026.9.24), upstream bfa7df81, local 681f8ceb.
- Lock: docs/modernization/integration-lock.json pin moved to v1.0.0 (commit 2e0157dd930767521e3f9ed1a7f61a7b59a0576d, tag object c53eb4ed1981d8343aa7f64dbdf2444b3628a7a1); commits_since_intake_to_v1.0.0 = 0; fork_commits_since_merge_base = 502.
- Law 15 note: a runtime execution-risk flag tripped on this round's muse-gadget-sdk push result (that push had already completed and ls-remote-verified); noted here per Law 15 and the round continued.
