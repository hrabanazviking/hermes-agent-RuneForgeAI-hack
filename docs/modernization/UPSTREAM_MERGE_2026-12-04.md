# Hermes pinned-release intake — v0.23.6 (2026-12-04)

Daily upstream-sync round (auto-go per Volmarr's 2026-11-24 ruling). Pin v0.23.5 → v0.23.6 (released 2026-12-01, tag object da946250c0b2, commit a6d60eda2aa6; delta at commission: 2,545 commits HEAD..tag).

- Integration branch: integration/upstream-2026-12-04; merge commit 5c4a13e6ce; adaptation fix b4268ceec9.
- Conflicts (3): agent/redact_vault_values.py — fork profile-scoped registry (_vault_scope(scope)) preserved, upstream vault_values(scope) helper adopted in scope-aware form, vault_scope() kept as no-scope alias; pm/environment.py — upstream _is_transport_failure + _use_selective_uv_cache_seed kept, fork classify_uv_failure(..., local_packages=...) signature preserved via _classify_uv_failure_impl split; uv.lock — regenerated with uv lock.
- Adaptation: upstream moved tools.transcription_tools / tools.transcription_command / tools.transcription_common / tools.voice_mode / tools.tts_command_provider into the speech.* layout; plugins/volmarr-voice/tools.py imports transplanted (speech.transcription.transcriber / .command / .settings, speech.voice.mode, speech.command_provider) and tests/plugins/test_volmarr_voice.py's own old-spelling import updated. Fork behavior unchanged.
- Checks: full fork contracts (tests/plugins/test_volmarr_*.py + test_kista_*.py, .venv Python 3.14.9 + pytest 9.2.0) on the merged tree: 1,281 passed / 74 failed / 1 skipped. Same battery on the unmerged tree the same day in the same env: 1,281 passed / 74 failed / 1 skipped — FAILED-name sets byte-identical, zero regressions. (The 74 are this env's standing baseline; the 7-failure figure in earlier intake records was measured under the intake campaign's own method.) Logs: ~/hermes-v0236-contracts-final.log, ~/hermes-baseline-1204.log.
- Native smoke: Hermes Agent v0.23.6+500.gb4268ce (2026.9.24).
- Lock pin updated in docs/modernization/integration-lock.json (upstream section).
