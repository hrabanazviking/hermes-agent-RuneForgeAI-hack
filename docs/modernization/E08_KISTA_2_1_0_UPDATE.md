# E.08 follow-on — Kista pin move to v2.1.0 (2026-11-26)

Executed on Mimir by Yrsa under Volmarr's 2026-11-26 order (Kista 2.1.0
multi-agent campaign). Companion to E08_KISTA_UPDATE.md; that record stands
as history and is not rewritten.

## The move

- Pin: `41a6d65863af9ec5d41ca148828a0b6863605b86` (v2.0.0) →
  `4ab6c04b88140bd435fa8bee64601ff34c66f387` (v2.1.0), re-measured by
  `git ls-remote` against the Kista repo main (no tags).
- Records updated: `docs/modernization/integration-lock.json` (Kista entry:
  pinned, current_head, pin_source, verdict, verification method/notes),
  `COMPONENT_LICENSES.md`, `docs/modernization/INTEGRATION_MATRIX.md` row 11,
  and the pin-guard assertion in
  `tests/plugins/test_volmarr_integration_ledger.py`.

## What changed upstream (delta is NOT docs-only this time)

- Per-agent vaults: global `--agent NAME` / `KISTA_AGENT`, vault dir
  `~/.kista/<name>`; `KISTA_DIR` still wins. `kista agent init/list`.
- Secure-by-default permissions: newly created vault dir 0700;
  `vault_meta.json` written 0600.
- Agent intake road: `store_intake()` + `kista intake` (one JSON object on
  stdin) + `add --password-stdin`; secrets never touch argv, temp files,
  or the confirmation output.
- Kista Desk endpoint: `scripts/kista_intake_server.py` (stdlib HTTP,
  bearer-token file, body cap, content-type check) packaged as a systemd
  socket-activated pair under `deploy/`; idle = nothing running.
- The fork's surface is unchanged: the `kista-secret-source 0.2.0` plugin
  speaks the same read-only `kista get <service>` JSON protocol; no Kista
  source is copied into this repo. LICENSE MIT, untouched by the delta.

## Proofs

- Kista's own suite at the target head on Mimir: **167 passed**
  (the skills-path subprocess tests run against the synced skills copy of
  `credstore.py` at the same head).
- Fork proofs, run on Mimir at the staged tree carrying these same pin
  edits: `tests/plugins/test_kista_secret_source.py` and
  `tests/plugins/test_kista_canary_leaks.py` fully green.
  `tests/plugins/test_volmarr_integration_ledger.py`: 14 passed including
  the Kista pin-guard; 3 failures (`test_status_ok_against_this_tree`,
  `test_cli_engines_status_json`, `test_cli_engines_validate_and_usage`)
  reproduce identically at the pristine tree on that host and are caused
  solely by the local `~/ravens` tree HEAD differing from the recorded
  ravens tree pin — pre-existing, unrelated to Kista.
- The pin edits were transplanted onto this tree (f927354, the v0.23.4
  intake head) after the Mimir staging clone proved unable to push to
  this repo (403) and far behind; the lock was re-validated after the
  transplant.
