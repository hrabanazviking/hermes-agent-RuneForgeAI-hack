# E.19 - Mass integration refresh for the Vedis Ljosvefja instance (2026-11-29)

Executed under Volmarr's order of 2026-11-29 (~15:55 EST): before his
Hermes Agent hack is installed as a dedicated instance for Vedis
Ljosvefja, the Interface Witch, every one of his own projects
integrated into the hack is updated to its newest version. Companion
records: `docs/modernization/integration-lock.json` (the lock itself),
`COMPONENT_LICENSES.md`, `docs/modernization/INTEGRATION_MATRIX.md`,
and the pin guards in `tests/plugins/test_volmarr_integration_ledger.py`
plus `plugins/volmarr-core/integration_ledger.py` (FIRST_PINS revision,
below). Earlier E.00-E.18 records stand as history and are not rewritten.

## Method

- The fork clone was first brought level with the fork remote
  (fast-forward f927354de3 -> e33a68f930; the three banked E.08 Kista
  follow-ons). Upstream Hermes was NOT merged; upstream releases are
  noted in the campaign report, never intaken by this sweep.
- Every GitHub row of the lock was re-measured by `git ls-remote`
  (HEAD, `--symref` default branch, tags) on purplelongship,
  2026-11-29. Each Volmarr-project PIN was moved to the repo's
  current default-branch HEAD, in all four records at once. The six
  rows that by design carry no pin record an AUDITED head instead;
  those were re-measured too, but their recorded HEADs are HELD at
  the audited values (see the correction under the table).
- Version claims that ride beside a moved pin were re-checked at the
  new HEAD: Astrology Engine is still v4.0.0, the WYRD package is
  still v1.5.0, Bifrost is still 1.0.0, Verdandi is 0.3.0.

## The moves (16 pins) and the re-measures (6 audit rows)

| Engine | Repo | Pin before | Pin after | HEAD before | HEAD after | Branch |
|---|---|---|---|---|---|---|
| Verdandi | hrabanazviking/Verdandi | 2fc9db8bf555546ab96084f74b1d442b8e1c7a63 | 0c8038bf11d900e0c4cf0961b6c1544acff16dec | 3140de1095daf3d230336906b203b64fb6aa7c3d | 0c8038bf11d900e0c4cf0961b6c1544acff16dec | main |
| Project A.E.S.I.R. | hrabanazviking/RuneForgeAI-Project-Aesir | d9f88b9a65531dfaf48b22df167d75d45d43ca50 | bf17778e23dced41826c4ce133faa1b90af4e5e7 | d9f88b9a65531dfaf48b22df167d75d45d43ca50 | bf17778e23dced41826c4ce133faa1b90af4e5e7 | main |
| Bifrost | hrabanazviking/bifrost | 99988dbb638d1b4f35f4a07590d61ad08b72ebd8 | a5b2f82f2349f1239d677fb0d134be6e1891d2e6 | 99988dbb638d1b4f35f4a07590d61ad08b72ebd8 | a5b2f82f2349f1239d677fb0d134be6e1891d2e6 | main |
| MemPalace mirror | hrabanazviking/mempalace | ff1bdf03407bc5d6c571fa85f8c621d7177de616 | 3e498be94fcdaf4a26165a6946d64af9578ffc64 | ff1bdf03407bc5d6c571fa85f8c621d7177de616 | 3e498be94fcdaf4a26165a6946d64af9578ffc64 | main |
| OpenViking mirror | hrabanazviking/OpenViking | None | None | cbf8befcea5736f3b316a6c12e84ba11c40b31c4 | cbf8befcea5736f3b316a6c12e84ba11c40b31c4 (held) | main |
| WYRD Protocol | hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model | 89ed09394c7e13b2e63f91e342fbab8ff9890cbc | 663e97d0c05408d9a8df13f920c416d0f5080c6b | 89ed09394c7e13b2e63f91e342fbab8ff9890cbc | 663e97d0c05408d9a8df13f920c416d0f5080c6b | development |
| Astrology Engine | hrabanazviking/astrology-engine | bb4ede4fbb326d21df34a5ca0ca6e343f4f49fbe | eb2d48c481d6dc5f0460123e729e02b6746e1abb | bb4ede4fbb326d21df34a5ca0ca6e343f4f49fbe | eb2d48c481d6dc5f0460123e729e02b6746e1abb | main |
| RuneTarotEngine | hrabanazviking/RuneTarotEngine | 432e461136ba58cb3e507bb9cd86b4bb2faba80b | e13e4b5c52105e883d8c1a73950775e09d6e8cb4 | 432e461136ba58cb3e507bb9cd86b4bb2faba80b | e13e4b5c52105e883d8c1a73950775e09d6e8cb4 | main |
| Seidr Engine | hrabanazviking/seidr-engine | fdc2b3c85c62982a4550dfe476751287d723519d | c562b9040e6b904477fae9a40771cdae4d8fe0da | fdc2b3c85c62982a4550dfe476751287d723519d | c562b9040e6b904477fae9a40771cdae4d8fe0da | main |
| Hamr | hrabanazviking/Hamr | f77aa588601b38a69b6c1fc0a6733ed5e95dffa8 | 11493a4616e23155220a3aa51a0aff128902d4b1 | f77aa588601b38a69b6c1fc0a6733ed5e95dffa8 | 11493a4616e23155220a3aa51a0aff128902d4b1 | Development |
| Seidr-Smidja | hrabanazviking/Seidr-Smidja | 32cdbd7a87358bc1f6f046c4e1449c35f4d5d40a | d491eb81657eafbd1d77f71a1e68a90edeea7a55 | 32cdbd7a87358bc1f6f046c4e1449c35f4d5d40a | d491eb81657eafbd1d77f71a1e68a90edeea7a55 | development |
| AIAvatarKit | hrabanazviking/aiavatarkit | 9295e096169316ec19e9fa712e52733d912fd5e7 | ac9c5771de26f632cfc0f8a295ca8ed4dcb5dfe5 | 9295e096169316ec19e9fa712e52733d912fd5e7 | ac9c5771de26f632cfc0f8a295ca8ed4dcb5dfe5 | main |
| Open-LLM-VTuber | hrabanazviking/Open-LLM-VTuber | 19b58b1f6c01e082289fce089392997b9d14fbc4 | 724b974860b799ba37efa964c3cf44449e36f705 | 19b58b1f6c01e082289fce089392997b9d14fbc4 | 724b974860b799ba37efa964c3cf44449e36f705 | main |
| OmniVoice | hrabanazviking/OmniVoice | a4068c820f21307df337e34f67d3dda443735ad4 | 7b1b2c338f8eed4093670c32b433907576ebff7c | a4068c820f21307df337e34f67d3dda443735ad4 | 7b1b2c338f8eed4093670c32b433907576ebff7c | master |
| ChatIndex | hrabanazviking/ChatIndex | 7df2c9208db6f113f85a6c09295bec7f0f2114e7 | c6fd02a1738788745c2f8fd4d453df43b2a7dcc9 | 7df2c9208db6f113f85a6c09295bec7f0f2114e7 | c6fd02a1738788745c2f8fd4d453df43b2a7dcc9 | main |
| MindSpark / ThoughtForge | hrabanazviking/MindSpark_ThoughtForge | None | None | 68aa4d1cd29f6d6c57d1266e70833584c9b1a74e | 68aa4d1cd29f6d6c57d1266e70833584c9b1a74e (held) | development |
| SRD data (dnd-5e-srd) | hrabanazviking/dnd-5e-srd | 2e62e0413061c2443e21369cdc074c7a7356a857 | 3641fe6a436f52190624de222fcc3b134682df2c | 2e62e0413061c2443e21369cdc074c7a7356a857 | 3641fe6a436f52190624de222fcc3b134682df2c | master |
| Sagnaskemma engine | hrabanazviking/Sagnaskemma-Volmarrs-D-and-D-Lore-Treasure-Trove | a1f474f4b8803b7003b35b09f486a53145545685 | 84b8f14d882164aaf1b83620792f99ee913b2450 | a1f474f4b8803b7003b35b09f486a53145545685 | 84b8f14d882164aaf1b83620792f99ee913b2450 | main |
| Yggdrasil Distributed Inference System | hrabanazviking/Yggdrasil-Distributed-Inference-System | None | None | 1af750f1ad2fb7b3f39776f7cefb56a68359772a | 1af750f1ad2fb7b3f39776f7cefb56a68359772a (held) | main |
| Lifthrasir | hrabanazviking/RuneForgeAI-Lifthrasir | None | None | 69fb1ed99cb238cacd9f35c057c6936137041724 | 69fb1ed99cb238cacd9f35c057c6936137041724 (held) | main |
| Heimdall | hrabanazviking/Heimdall-SL-Hermes-Agent | None | None | cee7ce679b2070708cee59d476bdd9397dbd9f86 | cee7ce679b2070708cee59d476bdd9397dbd9f86 (held) | development |
| Samkoma | hrabanazviking/RuneForgeAI-Samkoma | None | None | aa84ad3308b1b95b0c98ac572587b5bf9a573224 | aa84ad3308b1b95b0c98ac572587b5bf9a573224 (held) | main |

Rows whose "pin" is None carry no pin by design (documented /
audit-HEAD rows); for those, only the recorded HEAD moved.

### Correction - the six audit rows (found by the battery, fixed the same day)

The first pass of this sweep also moved the recorded HEADs of the six
no-pin rows. The full plugins battery caught it:
`tests/plugins/test_volmarr_samkoma_x08.py::test_lock_records_samkoma_without_a_pin`
asserts the lock's recorded Samkoma HEAD equals the adapter module's
`AUDITED_HEAD` - the recorded HEAD of a no-pin row is audit provenance
(the head the adapter was audited against), not a version pin, and
moving it without a re-audit falsifies the record. All six rows were
reverted to their audited HEADs in the lock and the matrix; each lock
row now carries an `e19_remeasure_note` with the live HEAD measured
2026-11-29 (OpenViking mirror 5b0ec0bece4b, MindSpark / ThoughtForge
1349d76e7931, Yggdrasil d74908ffcbee, Lifthrasir 2aabf2927864,
Heimdall d436da35f603, Samkoma 86435fe2f021). Moving any of them is
that row's own re-audit follow-on, in the pattern of X.02/X.03/X.06/X.08.

## The first-pin guard revision

`validate_lock` guards the seven E0 first pins byte-for-byte against
silent drift. Moving them in the open, as a ruled lock revision, is
what the guard exists to force; it was done in
`plugins/volmarr-core/integration_ledger.py`: the E0 values are
preserved in `E0_FIRST_PINS` (RuneTarotEngine 432e461136ba, Seidr
Engine fdc2b3c85c62, Hamr f77aa588601b, Seidr-Smidja 32cdbd7a8735,
AIAvatarKit 9295e0961693, OmniVoice a4068c820f21, ChatIndex
7df2c9208db6) and `FIRST_PINS` now guards the E.19 values. The lock
validator, the CLI status surface, and the ledger test battery all
pass at the revised pins (below).

## Not moved, and why

- **Kista - pin held at v2.1.1 `02c59c8bcc472aa02038d3f8e62d9c72d966f20d`.**
  A full clone of `hrabanazviking/kista` on purplelongship proves the
  repo's main (122e77eff647, the 2026-11-26 hygiene commit) does NOT
  contain the v2.1.x line at all: 02c59c8 is absent from its history.
  The v2.1.1 tree was verified on Mimir on 2026-11-26 (E.08 follow-on)
  and lives there; it was never pushed to the repo's main (or the repo
  was reset after). Moving the pin to the repo HEAD would REGRESS the
  integration to pre-v2.1.0 code without the configurable-bind fix.
  **Open item E19-T1 (Volmarr's word needed):** push Mimir's Kista
  v2.1.1 tree to `hrabanazviking/kista`, or rule the pin's home;
  until then the pin and the repo will keep diverging.
- **Muninn / Huginn (ravens) - pin held at the local tree HEAD
  fc761f020b39.** The local `~/ravens` tree was re-read: HEAD is still
  the pin (only a locally appended BUILD_STATE.md note + pycache
  untracked). The GitHub repo's main (7247a7b090d7) is the PUBLISHED
  COPY of the 1.0.0 packages; the tree's own BUILD_STATE record states
  the local tree remains the Hermes integration's source, reconciled
  by the ravens roadmap's interop slices - that is open item E04-T1,
  not a pin sweep.
- **MemPalace (official) and OpenViking (official) - pins held.**
  Third-party upstreams, not Volmarr's projects; their HEADs were
  re-measured (MemPalace 87ae5024d8ee on develop; OpenViking
  1e21e5396eee on main) and noted in the lock. Intake is a separate
  ruled step, the same discipline as upstream Hermes. His MIRRORS of
  both were updated (table above).
- **Older fork (provenance) - held.** Its pins are historical facts
  about adapted modules, not versions to refresh.
- **Hermes SessionDB / persistent identity rows - fork-internal,**
  no external pin exists to move.

## Checks (real runs, purplelongship, this tree)

- `tests/plugins/test_volmarr_integration_ledger.py`: **17 passed**
  (including the three CLI/status tests the E.08 record lists as
  failing in the VM clone - they pass here, where `~/ravens` binds
  at the recorded path).
- `tests/plugins/test_kista_secret_source.py` +
  `tests/plugins/test_kista_canary_leaks.py`: green (run with the
  ledger file: 38 passed / 4 failed before the FIRST_PINS revision;
  the 4 were all the first-pin guard doing its job; after the
  revision the ledger file is 17/17 and the Kista files were already
  green in the same run).
- Full `tests/plugins` battery (this tree): **3990 passed / 8 failed /
  9 skipped** (342 files). Seven of the eight failures are
  PRE-EXISTING and environmental: the identical seven fail on the
  pristine fork main (control run, `tests/plugins/test_volmarr_core_plugin.py`,
  `test_volmarr_voice_runner.py`, `test_volmarr_verdandi_stimuli.py` -
  they need a live Verdandi service/socket setup; no live Verdandi
  service runs on purplelongship). The eighth was the Samkoma audit
  row above - caused by this sweep's first pass and fixed by the
  correction; the Samkoma file passes again after it.

## Honest bounds

This sweep moves the fork's recorded pins to the projects' current
HEADs and proves the fork's own ledger/contract surface consistent
at those pins. It does NOT re-run each engine's internal suite, and
it does not re-audit adapter contracts against engine deltas; where
an adapter is live (contract/probe/deterministic rows), a per-engine
change audit remains an E-series follow-on in the pattern of
E.01-E.18, ticketed by the delta size - the largest being Aesir and
Verdandi. The pins are now current; the audits are the next wave if
Volmarr orders it.
