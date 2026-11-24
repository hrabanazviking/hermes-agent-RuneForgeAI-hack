# Upstream Merge 2026-11-24 — v0.23.4 Release Intake

Staged release intake on branch `integration/upstream-2026-11-24`, executed
2026-11-24 on purplelongship under Volmarr's standing ruling of the same
day (staged pinned-release intakes are auto-go PM work; the daily upstream
round flagged the v0.23.4 release). Pattern: W01 guarded intake
(UPSTREAM_SYNC.md + scripts/sync_upstream.py), pin-the-release per the
integration lock. This record is the W01.09-style intake record for the
v0.23.4 pin move; the banking closure is in CAMPAIGN_STATE_MODERNIZATION.md.

## Pin and provenance

- Personal base: `c10e10f3a03faae23dd41e6489b494d90be6ddf5` (origin/main at
  intake; the v0.23.3 banking closure head).
- Selected upstream: official release tag `v0.23.4` (tag object
  `3ac54e1012be1784e00a0f23bdfdce46b769675d`), peeled commit
  `8fc0374447313e276f6b9a2764bfc750190c966a` (2026-11-23).
- Merge-base is exactly `caafe5389ae585ef77387a962aee05b1bcf17029` (the
  v0.23.3 pin), so this intake is exactly the 1,143 upstream commits the
  fork lacked against the pin (11,062 commits past the 2026-11-09 intake
  point 0e28218d19; 13,576 past the v0.23.0 pin 2bd378ed1b).
- Reviewed merge commit: `7202da11db09397b64ca92a1d56cf463de42a1cf`,
  parents = personal base + pin. No follow-up fix commit was needed.
- Diff of the merge: 1,316 files changed (96,873 insertions, 6,703
  deletions; heaviest areas apps/desktop, tests/hermes_cli, tests/gateway).

## Procedure and one recorded deviation

- Followed UPSTREAM_SYNC.md and scripts/sync_upstream.py. As at W01 and
  the v0.23.3 intake, the script merges a branch ref; the peeled pin was
  placed at the remote-tracking ref `upstream/v0.23.4-pin` and the script
  was run in its supported `--no-fetch --branch v0.23.4-pin` mode.
  Clean-tree refusal, no-commit no-ff merge, README restoration and
  conflict reporting all ran as documented.
- README proof: sha256
  `336813d11bbe5aa2ff745b4a4bc3abcf2a283cd13971c0c11d061377129db7f3` before
  the merge, after the merge, and after the merge commit — byte-identical.
- Deviation, recorded honestly: the reviewed merge was committed before
  the gate suites ran, rather than left uncommitted through testing as in
  2026-11-21. The gates ran on the committed merge tree, whose git tree
  (`bf4e4e91e3baa79a6a82a957f1aeed805b12823e`) is byte-identical to both
  the staged merge the script produced and the pre-merge merge-tree
  simulation — the evidence is unaffected.

## Conflicts: none

Pre-merge watch (merge-tree simulation) and the guarded merge agreed:
ZERO conflicted files. The two v0.23.3 conflict files needed no work:
`agent/redact.py` and `agent/redact_vault_values.py` are untouched by
this delta, and `pm/environment.py` — updated upstream in this delta in
hunks that do not overlap the fork's — merged cleanly with the fork's
`_lock_command` release-age gate and upstream's `upgrade_packages` both
present in the merged file. No fork behaviour was lost; no file was taken
wholesale from either side beyond the clean merge itself.

## Intake adaptation: none needed

No upstream relocation broke a fork contract this round: the sessiondb
contract (`tests/plugins/test_volmarr_sessiondb.py`, re-pointed at
`persistence/sqlite/_schema_ddl.py` by the v0.23.3 intake fix) passes
inside the full contracts gate below.

## Verification — all via scripts/run_tests.sh on purplelongship

- Baseline first, per the W01 method: the 3 known-failure files run on
  the untouched personal base give 4 passed / 7 failed, the 7 names
  byte-identical to the banked live-transport set (5x
  test_volmarr_core_plugin.py, 1x test_volmarr_verdandi_stimuli.py, 1x
  test_volmarr_voice_runner.py) — log ~/hermes-v0234-baseline3.log.
- Full fork contracts (tests/plugins/test_volmarr_*.py +
  test_kista_*.py) on the merged tree: **152 files = 1,348 passed / 7
  failed / 1 skipped, zero errors** — exactly the v0.23.3 intake counts;
  the sorted FAILED-name set is md5-identical to the pre-intake baseline
  set (d72793cd714b602fc08b336d95d7c42f). Zero regressions (log
  ~/hermes-v0234-contracts.log).
- Targeted pm suite (tests/pm; the delta touches pm/environment.py):
  merged tree 159 files = 995 passed / 32 failed / 168 errors / 83
  skipped; pure pin control 158 files = 986 / 32 / 168 / 83. FAILED and
  ERROR name sets identical between the two trees (200 names each). Root
  cause on both: the worker-contract fixture asserts a real `uv` plus
  network/TLS lifecycle tests — host-environmental, present in upstream's
  own tree, not intake regressions. The merged tree's +1 file / +9 passed
  is the fork's extra pm test file (logs ~/hermes-v0234-pm.log,
  ~/hermes-v0234-pm-control.log).
- Targeted agent suite (tests/agent; the delta touches 16 files there):
  **1,253 files = 14,739 passed / 0 failed / 1 error / 72 skipped**. The
  one error is tests/agent/test_vault_key_storage.py (`No module named
  'keyring'`), reproduced identically on the pure pin tree —
  environmental, as at v0.23.3. Three files hit the runner's 300 s
  per-file timeout under load (host load average 16-21 during the run):
  on re-run, test_compression_rotation_state.py (40 passed) and
  test_run_agent.py pass (retry batch 317 passed / 0 failed);
  test_shell_hooks_tree_kill.py timed out identically on the pure pin
  control with the same 4-of-6 test progress — host-environmental on
  both trees (logs ~/hermes-v0234-agent.log,
  ~/hermes-v0234-agent-retry3.log, ~/hermes-v0234-agent-control2.log).
- Native smoke: CLI entry runs on the merged tree — `Hermes Agent
  v0.23.4+486.g7202da1 (2026.9.24) · upstream c10e10f3 · local 7202da11
  (+1144 carried commits)`, clean exit; plugin discovery in a disposable
  HERMES_HOME lists all 9 fork plugins as bundled at their frozen
  versions (volmarr-core 0.26.0, volmarr-voice 1.0.0, volmarr-astrology
  0.8.0, volmarr-rpg 0.8.0, volmarr-seidr 0.4.0, volmarr-tarot 0.3.0,
  volmarr-hamr 0.4.0, volmarr-smidja 0.1.0, kista-secret-source 0.2.0) —
  logs ~/hermes-v0234-smoke.log, ~/hermes-v0234-plugins.log.

## Pin move

integration-lock.json `upstream` section: v0.23.4 commit + tag object
recorded, merge_base / last_intake advanced to caafe5389a (this intake's
merge-base, the v0.23.3 pin), intake_banked updated. The
ADAPTER_COMPATIBILITY_MATRIX.md table is a W02 verification snapshot
(2026-11-07) and is left as the historical record it is; the lock is the
carrying document, as its own header states.

## Not in this intake / deferred honestly

- The full upstream test suite was not run (selected suites per the W01
  gate were). Suites outside the touched areas were not re-baselined.
- `hermes pm lock` regeneration was not attempted; the merged uv.lock is
  upstream's as merged, and the gate env staged hash-verified from it.
- Live cross-surface wiring checks (gateway/session owner, Verdandi live
  transport) remain the standing live-transport baseline: no live
  Verdandi service runs on this laptop, unchanged by this intake.
