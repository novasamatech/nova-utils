# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Static JSON configuration (networks, assets, XCM routes, dApps, banners, icons) served over raw GitHub to Nova Wallet clients. Most changes are data edits, not code. The Python in `scripts/` and `tests/` exists to generate, validate and integration-test that data.

## Versioned config directories

`chains/` and `xcm/` keep one directory per config version (`chains/v2`…`chains/v23`, `xcm/v2`…`xcm/v9`). Older versions stay frozen for older client releases.

- Edit only the latest version: **`chains/v23/`** and **`xcm/v9/`**. Do not backport into older `vNN` directories.
  The one exception is a prod data fix that shipped clients still read (a dead chain, a wrong asset id or existential deposit): it goes into every version those clients read as well, as in #3976 which removed Turing and Calamari from `xcm/v6`…`v8`. New entries and new features are never backported.
- `chains/chains.json`, `chains/chains_dev.json` and `xcm/transfers*.json` at the top level are legacy leftovers (untouched since 2023) — do not edit them.
- The latest version is hardcoded in three places that must be updated when a new version directory is added: `scripts/utils/chain_model.py` (`latest_config_version()`, overridable via the `CHAINS_VERSION` env var), `scripts/xcm_transfers/config_setup.py` (`XCM_VERSION`, no env override) and the `XCM_PATH` default in `scripts/print_xcm_changes.py`. The docs in `CLAUDE.md` and `.claude/skills/*/SKILL.md` name the directories too.

## dev → prod flow

Configs come in dev/prod pairs: `chains_dev.json`/`chains.json`, `transfers_dev.json`/`transfers.json`, `dapps_dev.json`/`dapps.json`, `global/config_dev.json`/`global/config.json`, `chains/vNN/default_assets_dev.json`/`default_assets.json`.

`default_assets*.json` is the curated token list a fresh wallet starts with. Its order is the priority order clients display, so reordering it is a behavioural change, not cosmetics. `chains/apply_dev_to_prod.py` is hardcoded to `chains.json`/`chains_dev.json` and does **not** promote it — copy it across by hand. `pre-commit` checks every `(chainId, assetId)` against the sibling `chains.json` via `scripts/check_default_assets.py`, so a typo fails CI instead of silently shortening the list clients apply.

Changes land in the `*_dev.json` file first, in their own PR, and are promoted to prod separately. Do not edit both halves of a pair in one change unless explicitly asked.

Promotion tools:
- chains: `chains/apply_dev_to_prod.py` — opens `chains.json`/`chains_dev.json` by bare filename, so run it from inside the version directory.
- xcm: `make update-xcm-to-prod` — needs `DEV_XCM_JSON_PATH`, `XCM_JSON_PATH`, `DEV_CHAINS_JSON_PATH`; prompts y/n per change.

## Node URLs carry no provider keys

The repository is public, so a key written into a node URL is a leaked key. Use a keyless public node. The Dwellir key the apps own is written as the `{DWELLIR_API_KEY}` placeholder on an `https`/`wss` URL of `*.dwellir.com`; both apps substitute it at connection time. `{INFURA_API_KEY}` is legacy: the current apps do not substitute it, so do not add it. Any other placeholder leaves the node unusable, and a known one on another host would send the apps' key to that host.

`pre-commit` runs `scripts/check_node_url_keys.py` over `chains/**/*.json` (versions older than v23 are frozen and skipped; CI runs it too) and fails on anything in a node URL that looks like a credential (user info, host, path, query, fragment). It is a strict heuristic, not a proof:

- `scripts/known_keyed_node_urls.txt` lists, by hash, the keyed URLs that predate the check; they are printed as warnings. That file only shrinks — never add a line to make the check pass, and delete a line when its URL leaves the configs (a test enforces it).
- `scripts/node_url_false_positives.txt` lists, in full, harmless URLs the heuristic rejects by mistake. Adding a line there is a reviewed decision.

The tests of the check (`tests/checks`) run in `pre-commit` too; `make test-checks` runs them locally.

## Generated files — never edit by hand

- `chains/README.md` ← `make generate_network_list`
- `dapps/README.md` ← `make generate_dapp_list`
- `chains/types/*.json` ← `make generate_type_files`
- `tests/data/xcm_data.json` ← `make generate_test_file`
- `subnets` of `bittensor/v1/config.json` + `icons/bittensor/subnets/*.png` ← `make update-bittensor-subnets` (a daily workflow opens the PR with the run summary in its body; SVG logos need the system cairo library — `brew install cairo` locally). A logo is taken from the first source that works: `bittensor/v1/logo-overrides.json` (hand-picked `{"<netuid>": "https://..."}`, for subnets whose on-chain and CoinGecko logos are wrong or absent), the on-chain subnet identity `logo_url`, then the CoinGecko coin image (taken as is, so a renamed subnet shows its previous owner's logo until `logo-overrides.json` corrects it); a failing source keeps the previous logo rather than falling through to a lower one. A dark mark on a transparent background is lightened (hue kept) because the app draws logos on near-black. The generator keeps the other keys of `config.json` as they are: `swapFee`, the Nova fee on subnet swaps as a fraction (`0.003` = 0.3%), is edited by hand. Offline tests: `make test-bittensor`.

## Commands

Run `make init` once to create `.venv`, install dependencies via poetry and install the pre-commit hook. Requires Python 3.10 — poetry pins `>=3.10,<3.11`; the `PYTHON_VERSION := 3.11` line in the Makefile is stale and has no effect.

- `make check-chains-file` — validate chains JSON through pre-commit. This is the check to run after editing config.
- `make help` — list all targets.
- There is no `make test` or `make lint` target, despite the `.PHONY` line naming them. Python is linted by the flake8 pre-commit hook, configured in `.flake8` to report only real defects (`E7,E9,F`) — formatting is deliberately not enforced.

Python scripts must run from the repo root with `PYTHONPATH=.` (the Makefile targets already do): `scripts/utils/work_with_data.py` resolves config paths against the current working directory.

Several scripts do their work at module level rather than under `if __name__ == "__main__"` — importing `scripts/update_test_data.py` or `scripts/xcm_transfers/clean_up_legacy_directions.py` rewrites config files as a side effect. Never import a script to inspect it; read it instead. A few scripts also import their siblings as top-level modules (`from utils.work_with_data import ...`), so they only resolve when run as a script from their own directory, not as `scripts.<name>`.

## Tests

Integration tests connect to live RPC nodes, take a long time, and are CI's job — `.github/workflows/run_integration_tests.yaml` runs them on any `chains/**` change. Do not run `make test-all` locally; use `make check-chains-file` for local verification.

For a single suite, targets like `make test-nodes-availability` exist. `CHAINS_JSON_PATH` selects the config file under test (defaults to the latest version's `chains.json`).

## Repo etiquette

- PRs target `master`.
- Do not commit agent working notes — design specs, implementation plans and similar artifacts produced by skills (e.g. superpowers writes them to `docs/superpowers/`). Keep them local; `docs/superpowers/` is gitignored.
- Branch names use a type prefix: `fix/`, `feat/`, and similar.
- CI runs pre-commit on every PR and auto-commits its fixes onto your branch, so run pre-commit before pushing to avoid surprise commits.
