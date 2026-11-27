# E.08 follow-on — Kista pin move to v2.1.1 (2026-11-26)

Executed by Yrsa under Volmarr's 2026-11-26 law: "IP addresses should
never ever be hardcoded into code ever." Companion to
E08_KISTA_2_1_0_UPDATE.md; that record stands as history and is not
rewritten.

## The move

- Pin: `4ab6c04b88140bd435fa8bee64601ff34c66f387` (v2.1.0) →
  `02c59c8bcc472aa02038d3f8e62d9c72d966f20d` (v2.1.1), re-measured by
  `git ls-remote` against the Kista repo main (no tags).
- Records updated: `docs/modernization/integration-lock.json` (Kista entry:
  pinned, current_head, pin_source, verdict, verification method),
  `COMPONENT_LICENSES.md`, `docs/modernization/INTEGRATION_MATRIX.md` row 11,
  and the pin-guard assertion in
  `tests/plugins/test_volmarr_integration_ledger.py`.

## What changed upstream (the v2.1.1 fix)

- The Kista Desk intake endpoint shipped in v2.1.0 with the operating
  machine's tailnet bind address as a literal: the server's default bind,
  `deploy/kista-intake.socket`'s ListenStream, and a README line — placed
  there under the operator's earlier specific order for that endpoint.
- v2.1.1 scrubs it, per the new standing law. Addresses now live only in
  configuration: the server's `bind_address()` reads `KISTA_INTAKE_HOST` /
  `KISTA_INTAKE_PORT` at call time and defaults to loopback
  (127.0.0.1:18711); the socket unit ships as a template whose
  ListenStream the operator sets at install time on their own machine;
  the README documents the configuration instead of an address.
- Two tests added for the bind configuration (loopback fixtures only —
  no real address appears in the repo, tests included). A repo-wide grep
  at the target head finds no non-loopback address literal.
- The fork's surface is unchanged: the `kista-secret-source 0.2.0` plugin
  speaks the same read-only `kista get <service>` JSON protocol; no Kista
  source is copied into this repo. LICENSE MIT, untouched by the delta.

## Proofs

- Kista's own suite at the target head on Mimir: **169 passed**
  (the skills-path subprocess tests run against the synced skills copy of
  `credstore.py` at the same head).
- Live endpoint re-proof on Mimir at the new head: socket active,
  service inactive at idle (idle-exit re-proven), wrong token 401, right
  token 200 with a `kista get` round-trip, probe entry removed, journal
  carries no secret. The machine's bind is set as install-time
  configuration in the machine-local unit, as the new design intends.
- Fork proofs, run in the VM clone at the tree carrying these pin edits:
  `tests/plugins/test_kista_secret_source.py` and
  `tests/plugins/test_kista_canary_leaks.py` fully green.
  `tests/plugins/test_volmarr_integration_ledger.py`: 14 passed including
  the Kista pin-guard; 3 failures (`test_status_ok_against_this_tree`,
  `test_cli_engines_status_json`, `test_cli_engines_validate_and_usage`)
  reproduce identically in a control run at the pristine tree on the same
  host — the ledger's ravens check binds `~/ravens` literally while the
  tree lives at `~/workspace/ravens` — pre-existing, unrelated to Kista.
