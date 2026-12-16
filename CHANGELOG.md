# Changelog

One entry per build, under its revision: the build's UTC date, with `-2`, `-3`... when that day
already had one. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
What the panel tells people about each build, in each language, is in
[RELEASE_NOTES.md](RELEASE_NOTES.md).

## [20261216] — 2026-12-16

Odoo 16.0 to 20.0; Postgres and the status page keep their revision.

### Added
- `dooservice_connect` lets a person authorize the platform's AI to read and use Odoo as their
  own Odoo user, with that user's rights, at `/_dooservice/authorize`; the agent carries each
  operation, signed by the platform, to `/_dooservice/query`.

## [20261209-3] — 2026-12-09

Odoo 16.0 to 20.0, Postgres and the status page, built again.

### Security
- The console's opencode plugins carry cross-spawn 7.1.2: 7.1.0 left one of its advisories
  open.

## [20261209-2] — 2026-12-09

Odoo 16.0 to 20.0, Postgres and the status page, rebuilt on their current base images.

### Security
- The console's opencode plugins carry cross-spawn 7.1.0 instead of 7.0.6, for its advisories.
- Postgres starts from the current `postgres:16` and applies Debian's security updates when
  built (Kerberos, OpenSSL, glibc, zlib, zstd, apt).
- The status page starts from the current `python:3.13-alpine` (OpenSSL, BusyBox, SQLite).
- The console's opencode plugins carry toml 5.0.1 instead of 4.3.0, for its advisories
  (prototype pollution and denial of service when parsing TOML).

## [20261123] — 2026-11-23

Odoo 16.0 to 20.0; Postgres and the status page keep their revision.

### Security
- `dooservice_connect` refuses a link signed for another environment, once `odoo.conf` names its own (core 3.52.0).

## [20261113] — 2026-11-13

Odoo 16.0 to 20.0; Postgres and the status page keep their revision.

### Changed
- `odoo` entrypoint: a restart of the same container skips pip when no `requirements.txt` under `/mnt/addons` changed since all of them installed; the mark is in the container's layer (`/tmp`), so a new container installs everything.

## [20261109] — 2026-11-09

Odoo 20.0 only; the other versions keep their revision.

### Changed
- `odoo` 20.0 (and its console image): built on the official `odoo:20.0` of 3 November
  (`sha256:a97a7665e2b9…`), in place of the one pinned on 31 October.

## [20261101-2] — 2026-11-01

### Security
- `odoo` (and the console images built on it): every build runs `apt-get upgrade`; Odoo 16
  (Debian 11) reads the Debian security archive. Odoo 16 goes from 97 high or critical
  findings with a fix to none; Odoo 17 from 4.
- `rtlcss` pinned (`RTLCSS_VERSION`, tracked by Renovate) and reinstalled: postcss, nanoid
  and source-map-js past their advisories.
- `status`: the image carries no pip, and with it no msgpack, setuptools or urllib3.

### Changed
- CI: Trivy scans each pushed image by digest instead of its SBOM, which flagged packages
  Debian and Ubuntu had already patched and missed the system's own.

## [20261031-6] — 2026-10-31

### Changed
- `status`: its texts come from `status/locales` (dooservice/locales, `<code>/status.json`);
  the language comes from `Accept-Language` (q-values, base code, English otherwise), the
  page sets `<html lang>` and answers `Vary: Accept-Language`. The image carries only the
  six `status.json` files.

## [20261031-5] — 2026-10-31

### Changed
- `operator`: [dooservice/locales](https://github.com/dooservice/locales) is a submodule at
  `operator/locales`, copied to `/opt/dooservice/locales`. The console reads
  `<code>/console.json` and the languages' names from `languages.json`; its TOML files and
  `LANGUAGE_NAMES` are gone. CI's unit tests check out submodules.

## [20261031-4] — 2026-10-31

### Changed
- `operator`: the console's texts (welcome, splash) moved from `constants.py` to one
  catalog file per language, `dooservice_console/locales/<code>.toml`, with English for any
  text a language lacks; a test keeps every locale on the English keys and placeholders.
- `operator`: `AGENTS.md` and the console skill say what is in English (code, comments,
  commits, a pull request's title) and what is in the person's language (replies, a pull
  request's description, under `$DOOSERVICE_PULL_TEMPLATE`, which agent 1.129.0 sets).

## [20261031-3] — 2026-10-31

### Removed
- `status`: the Peru support line; support@dooservice.sh is the only contact.

## [20261031-2] — 2026-10-31

### Changed
- `operator`: the console's Python is two packages, `dooservice_console` and
  `dooservice_mcp`; the AI settings are a base per tool plus overlays, merged at build time,
  with a test that keeps the production rules.
- `operator`: `dooservice publish` requires `--title` and `--body`/`--body-file`, takes
  `--draft` and sends the session's `dooservice test` runs; the console skill documents
  submodule pull requests and updates within a session.
- `odoo`: a `requirements.txt` pip cannot install is logged as an `ERROR`; Odoo still starts.
- Base images pinned by digest; Actions pinned by commit; SBOM, provenance and attestations
  on every image, a Trivy report in code scanning, and a git tag per revision.
- CI on every pull request and push (hadolint, shellcheck, ruff, actionlint, tests);
  Renovate, Makefile, CODEOWNERS, `.editorconfig`; README, CONTRIBUTING and the pull
  request template rewritten in English.

### Removed
- `/mnt/extra-addons`, a duplicated `odoo db` patch, and stale `.gitignore` entries.

## [20261031] — 2026-10-31

### Security
- `operator`: on production, Claude Code no longer runs `head`, `grep`, `tail` or `wc`
  without asking, and any command naming `/run/dooservice` or `write-credentials` is
  denied; opencode asks for every command outside a short list and cannot read or search
  that directory.

### Changed
- Every image is built with `docker-bake.hcl`; nothing is pushed unless asked.
- The console is built on the Odoo image of the same build, not on the moving version tag.
- The revision is checked against every image a build pushes, and builds never overlap.
- OCI labels on every image: source, commit, version and license.

### Removed
- `dooservice-postgres` 17 and 18: the platform runs 16 only.
- The four `build.sh` scripts, `addons.py` and `odoo/addons.toml` (now in `docker-bake.hcl`).

## [20261030-3] — 2026-10-30

### Changed
- `operator`: skills from odoo-skills 2.0.0 (layered information, descriptions with exact
  values).

## [20261030-2] — 2026-10-30

### Changed
- `operator`: skills from odoo-skills 1.1.1 (descriptions with the names of each version).

## [20261030] — 2026-10-30

### Changed
- `operator`: skills from odoo-skills 1.1.0 (70 recipes, complete development guides per
  version, no localizations).

## [20261020-2] — 2026-10-20

### Changed
- `operator`: skills from odoo-skills 1.0.0. `odoo-functional` moves to `odoo/common` and
  is installed with the code skills; there is no `functional` group any more.
- `dooservice-console` lives in this image (`rootfs/opt/dooservice/ai/skills/dooservice/`),
  up to date with production and with the `odoo_*` and `module_*` tools.
- `AGENTS.md` leaves the tools, the commands and the code loop to `dooservice-console`.

## [20261018] — 2026-10-18

### Added
- `dooservice-status`: the `failing` case («This Odoo ran into a problem»). It is shown
  when the proxy sends it a production 500 (`/_dooservice/status/500`) and the card says
  the environment is running; if a deployment or a restore is under way, the card wins. It
  answers 503 with `Retry-After`, so the page reloads itself.

## [20261017] — 2026-10-17

- Internal changes.

## [20261016-2] — 2026-10-16

- Internal changes.

## [20261016] — 2026-10-16

### Fixed
- `dooservice-status`: light theme only.

## [20261015-8] — 2026-10-15

- Internal changes.

## [20261015-7] — 2026-10-15

### Changed
- `addons.py`, `odoo/addons.toml`, `ADDONS_COMMIT`, the `sh.dooservice.addons-commit` label
  and the download into `/tmp/dooservice-addons`.

## [20261015-6] — 2026-10-15

### Changed
- `odoo/Dockerfile` downloads from `dooservice/odoo-addons`.

## [20261015-5] — 2026-10-15

### Changed
- `dooservice_connect` 1.0.1 on all five versions: a session of `base.user_admin`, and the
  email of whoever signs in only in the log.
- `dooservice-status` is tagged `latest` and its revision is the date alone.
- Build artifacts on Node 24 (`upload-artifact@v7`, `download-artifact@v8`).

## [20261015-4] — 2026-10-15

### Added
- `ghcr.io/dooservice/dooservice-status:latest` (revision `20261015-4`): one small
  container per server that reads the cards the agent writes (`/status/<host>.json`, read
  only) and serves the page, in English, with no credentials and no database.

## [20261015-3] — 2026-10-15

### Added
- `dooservice_connect` in `/opt/dooservice/addons`: a
  server-wide module loaded from `odoo.conf` and never installed, so a database taken
  elsewhere keeps nothing of it.

## [20261015-2] — 2026-10-15

### Changed
- No regular expressions in the images: the console's start screen reads terminal
  sequences with `TerminalText` (which now also skips DCS, SOS, PM and APC), and the
  `dump_db` patch for Odoo 16–18 replaces exact text and stops the build if it does not
  find the block, instead of leaving the image unpatched.

## [20261015] — 2026-10-15

### Added
- Operator: `ODOO_IMAGE` as a build argument, to build it on another Odoo image (by
  default the registry's).

### Changed
- `dooservice_ai.py` no longer uses regex: terminal escape sequences are read byte by byte
  in `dooservice_terminal.py` (`TerminalText`), and the language and split URLs are
  separated with `split`. `ANSI_ESCAPE`, `OSC_SEQUENCE` and `OSC_LINK` are gone.

## [20261014] — 2026-10-14

### Changed
- Operator: the list of MCP tools moves to `mcp/catalog.py`.
- The operator's constants live together: `lib/dooservice_constants.py` and
  `mcp/constants.py`. `AGENTS.md` states that a module never defines `x_` fields.

## [20261013] — 2026-10-13

### Changed
- `dooservice_production.py`: on production, `psql` and `odoo-bin` write with
  `write-credentials` as soon as the session's backup is ready; the AI also writes with
  `odoo-bin` (its Odoo shell and its MCP tools), and its `psql` stays read only on
  production and on development.
- `settings-production.json` and `opencode-production.json`: on production Claude Code and
  opencode ask before `dooservice shell`, `odoo-bin`, `python3`, `odoo_write` and
  `odoo_settings`; the module tools are not there. No rtk hook on production, so nothing
  approves a command on its own.
- `AGENTS.md`: new «On production» section.

### Removed
- `dooservice record`, and the sending of every terminal command (`PROMPT_COMMAND`) and of
  every MCP tool call: the platform no longer keeps what is run.

## [20261012-2] — 2026-10-12

### Added
- `dooservice_production.py`: on production, `psql`, `odoo-bin` and the MCP tools read
  with the session's read-only user and write with `write-credentials` only while they are
  valid; the AI's `psql` and `dooservice shell`, never. `dooservice install`, `update`,
  `test` and `publish` refuse, and `restart` needs changes allowed.
- Every terminal command (`PROMPT_COMMAND`) and every MCP tool call is sent to the
  platform with `dooservice record`.
- `AGENTS.md`: «On production» section; the AI launcher opens on production too.

## [20261012] — 2026-10-12

### Changed
- One AI session (`Workspace` in `dooservice_ai.py`): one set of instructions in
  `AGENTS.md`; with no repository, `settings-no-repository.json` and
  `opencode-no-repository.json` with file editing turned off.
- `psql` read only in every AI session (`DOOSERVICE_AI_SESSION`); `odoo-bin` refuses
  `--addons-path` only when there is no repository.
- The `odoo-reference` skill (generated from each version's code) and recipes in
  `odoo-functional/recipes`.

### Added
- The `dooservice` MCP server (`/opt/dooservice/mcp`), registered in Claude Code and
  opencode: `odoo_read`, `odoo_write`, `odoo_settings`, `module_install`, `module_update`,
  `odoo_logs`, `odoo_find`. Wide, access, accounting or user changes need
  `confirmed=true`; on production only with changes allowed and without modules.

## [20261010] — 2026-10-10

### Changed
- The console's `prepare-commit-msg` hook (`/opt/dooservice/git-hooks`, through
  `core.hooksPath` in `/etc/gitconfig`): adds `Co-authored-by: Dooservice
  <noreply@dooservice.sh>` to the commits of an AI session, once, and then runs the
  repository's own hook if it has one. Commits made by hand in the terminal do not get it.
- Claude Code no longer adds its own attribution (`attribution.commit` and
  `attribution.pr` empty): the hook adds the co-author and `dooservice publish` signs the
  pull request.
- `dooservice-console` skill: rules and template for pull requests.

## [20261009-3] — 2026-10-09

### Changed
- The skills are the `dooservice/odoo-skills` submodule.

## [20261009-2] — 2026-10-09

## [20261009] — 2026-10-09

### Changed
- A build gives the same revision to all its images, like Odoo's official ones.
