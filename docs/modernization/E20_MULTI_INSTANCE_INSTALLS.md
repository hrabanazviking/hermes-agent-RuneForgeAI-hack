# E.20 - Multi-instance installs (2026-11-29)

Volmarr's order (2026-11-29): his Hermes Agent hack must support more
than one installed copy per machine - each in its own install folder,
each with its own state - so a dedicated instance can be installed per
persona (first: Vedis Ljosvefja) without disturbing the default
install. This record is the convention and the two mods that carry it.

## The convention

- One instance = one HERMES_HOME root. The default install's root is
  `~/.hermes`; a named instance's root is the default folder name plus
  a suffix: `~/.hermes_<Name>` (first instance:
  `~/.hermes_Vedis_Ljosvefja`). The code checkout lives inside the
  root at `<root>/hermes-agent`, exactly as the default install lays
  it out; ALL of the instance's config, state, sessions, logs and
  caches stay inside its root.
- Launch an instance through its own launcher,
  `<root>/hermes-agent/.hermes/bin/hermes`, with `HERMES_HOME` set to
  its root - or publish a named command for it at install time (mod 2).
- Gateway ports are per-root config, never code: set
  `gateway.api_server.port` (and the webapp port) in the instance's
  own `config.yaml`, offset from the defaults 8642/9120. The Vedis
  instance uses 8643/9121.
- Inference endpoints and keys live ONLY in the instance's own
  config/env (Household Law 7: no addresses hardcoded in code).

## Mod 1 - the gateway rendezvous scopes to a non-native root

`gateway/status.py::_get_lock_dir()` historically returned ONE
per-OS-user rendezvous dir (`$XDG_STATE_HOME/hermes/gateway-locks`)
shared by every root of the user: two installs would fight over the
single host-gateway role. Now, when the process's hermes root
(`hermes_constants.get_default_hermes_root()`) is not the native
root, the rendezvous dir is `<root>/gateway-locks`. The
`HERMES_GATEWAY_LOCK_DIR` override still wins; profiles of one root
share that root's rendezvous; the native install's behavior is
byte-identical to before. Everything else already derived from
HERMES_HOME per process (state.db, sessions, PID/lock files, cron,
skills, caches). Covered by
`tests/gateway/test_host_rendezvous.py::test_non_native_root_scopes_lock_dir_under_the_root`
plus the pre-existing rendezvous battery.

## Mod 2 - the installer can publish a named command per instance

`scripts/install.sh --bin-name NAME` (or `HERMES_BIN_NAME=NAME`)
additionally publishes `~/.local/bin/NAME` execing that install's own
launcher. The plain `hermes` command still follows the newest
install (the installer's existing source-completion behavior); a
named command always runs its own install, so instances stay
individually launchable after later installs land. First use:
`--bin-name hermes-vedis`.

## What was already multi-instance by design (surveyed, unchanged)

- `HERMES_HOME` drives every state path (hermes_constants); the
  installer already accepts `--hermes-home`/`--dir` and the
  `HERMES_REPO_URL` override for forks.
- The install registry (`update.installs.<id>` in config.yaml, keyed
  by a hash of the canonical install path) already tracks many
  installs; `~/.hermes/installs/` on the survey machine held 16.
- The gateway's API/webapp ports were already per-root config.

## First instance - Vedis Ljosvefja (installed 2026-11-29)

- Root: `~/.hermes_Vedis_Ljosvefja`; checkout inside at
  `hermes-agent` @ dd54416572 (branch yrsa/vedis-hermes);
  bootstrap marker pinned to that commit.
- Installed with the stock installer, non-interactively:
  `HERMES_HOME=~/.hermes_Vedis_Ljosvefja HERMES_REPO_URL=<fork>
  bash scripts/install.sh --branch yrsa/vedis-hermes
  --bin-name hermes-vedis --non-interactive --skip-computer-use`.
  The setup and gateway-service stages were skipped by
  `--non-interactive`: NO systemd unit exists for this instance; it
  runs only as a plain process. The default install's `hermes`
  command was not repointed; hers is `hermes-vedis`.
- Personality: her full character scroll is the root's `SOUL.md`
  (68,125 bytes, sha256 0d663b905f50765761e9f7279319c04693531202208c050e8709104ea29e677a;
  the installer's default SOUL is preserved as `SOUL.default.bak`).
  `context_file_max_chars: 131072` is pinned in her config.yaml -
  the default cap (61,440) truncated her 67,460-char scroll.
- Inference (config/env only): model block provider `custom`,
  base_url = the house Gufo endpoint on purpleraider, model
  `gemma-4-26B-A4B-it-heretic.Q8_0`; `.env` carries OPENAI_BASE_URL,
  a placeholder key (the endpoint needs none), API_SERVER_PORT=8643;
  config.yaml platforms.api_server extra port 8643, webapp port 9121.
- Proof (real, 2026-11-29): two `hermes-vedis chat --oneshot`
  exchanges through Gufo, both answered in character (identity,
  light-web gift, and - after the context-cap fix - facts from the
  scroll's final sections: the Cabinet of Cruelty; eleven findings
  about Yrsa's House, nine mended, two defended). Her host gateway's
  rendezvous record landed in `<root>/gateway-locks/` (mod 1, live).
  Footprint: ~475 MB RSS across the instance's processes at proof
  time; 3.6 GB on disk; gateway stopped afterwards - the instance is
  installed, startable, and NOT running.
- Start: `HERMES_HOME=~/.hermes_Vedis_Ljosvefja hermes-vedis chat`
  (or `hermes-vedis gateway run` for her gateway on port 8643).
  Stop: exit the chat / SIGTERM the process; nothing revives it.
