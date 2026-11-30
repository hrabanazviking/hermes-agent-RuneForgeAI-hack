# Upstream merge 2026-11-30 — Hermes pinned release intake v0.23.5

Daily upstream sync round (2026-11-30), pinned-release intake per campaign law: upstream main is never chased; the release tag is merged.

- Pin move: v0.23.4 (8fc0374447313e276f6b9a2764bfc750190c966a) → v0.23.5 (a428f5344f777ccafe389c79d5b09384abef1437, tag object bdd68e2233fe0c62552221558be6aab7b72f1e71), released 2026-11-27.
- Delta: 1,277 commits (git rev-list --count 8fc03744..v0.23.5; also HEAD..v0.23.5 from pre-intake main 01b0410da8).
- Merge: git merge --no-ff v0.23.5 on integration/upstream-2026-11-30 → merge commit 67dd189d3d. CLEAN merge, zero conflicts; no fork behaviour lost; README.md untouched by the merge.
- Intake adaptation: none needed.

## Verification — scripts/run_tests.sh on purplelongship

- Full fork contracts (tests/plugins/test_volmarr_*.py + test_kista_*.py) on the merged tree: 152 files = 1,348 passed / 7 failed / 1 skipped — exactly the v0.23.4 intake counts. The sorted FAILED-name set is md5-identical to the pre-intake baseline (d72793cd714b602fc08b336d95d7c42f): 5x test_volmarr_core_plugin.py, 1x test_volmarr_verdandi_stimuli.py, 1x test_volmarr_voice_runner.py — the known live-transport set (no live Verðandi service on purplelongship). Zero regressions. Log ~/hermes-v0235-contracts.log.
- Native smoke: ./hermes --version → Hermes Agent v0.23.5+496.g67dd189 (2026.9.24), clean exit. Log ~/hermes-v0235-smoke.log.

## Pin move

integration-lock.json upstream section: v0.23.5 commit + tag object recorded, merge_base / last_intake advanced to 8fc0374447 (the v0.23.4 pin, this intake's merge-base), intake_banked updated.
