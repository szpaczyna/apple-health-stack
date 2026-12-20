Python ingester that loads an Apple Health export zip into PostgreSQL, with provisioned Grafana dashboards on top. Exports are personal health data.

## Repository layout

- `ingester/`: the Python package. Code is in `src/apple_health_ingester/`, the schema in `src/apple_health_ingester/sql/001_schema.sql`, tests in `tests/`. Also holds `Dockerfile`, `pyproject.toml`, `config.example.yaml`, and `.env.example`.
- `grafana/provisioning/`: datasource (`datasources/postgres.yaml`) and dashboards (`dashboards/health.yaml`, JSON files in `dashboards/health/`).
- `postgres/init-grafana-user.sh`: creates the read-only `grafana` role on the first start of an empty data volume.
- `docker-compose.yml` and `.env.example` at the root run the stack.
- `release-please-config.json`, `.release-please-manifest.json`, `CHANGELOG.md`: Release Please state.

## Commands to prefer

- Run these inside a virtualenv: `pip install -e ./ingester ruff`.
- `python -m unittest discover -s ingester/tests -v` runs the tests. The suite uses unittest, not pytest.
- `ruff check ingester` lints. The enabled rules are in `ingester/pyproject.toml`.
- `docker compose config -q` validates the compose file.
- Ask before `docker compose up -d` and before any run against a real export.

## CI and validation rules

- `.github/workflows/continuous-integration.yml` is the source of truth. It runs unit tests and ruff on `pull_request` and `workflow_call` only. It has no push or manual trigger, because `release.yml` calls it and a push trigger would run the tests twice.
- Do not change workflows unless the task is about CI.

## Release and commits

- `.github/workflows/release-please.yml` runs on push to `main` and calls `release.yml` when it creates a release. A hand-pushed `vX.Y.Z` tag also starts `release.yml`.
- `release.yml` validates the compose file and the tag, runs the CI workflow, then pushes the image to GHCR and Docker Hub with a provenance attestation.
- `feat:` raises the minor version and `fix:` the patch version. `chore:`, `ci:`, `docs:`, and `refactor:` appear in the changelog (see `release-please-config.json`).
- Renovate titles dependency updates `fix(deps): ...` and labels them `dependencies` and `patch`, so they release as patch versions. `renovate.json` has its own rules: grouped action PRs, grouped Python bumps, and custom managers for the Python version and ruff.
- Do not edit `CHANGELOG.md` or `.release-please-manifest.json` by hand.
- Ask before committing, and show the commit message first. Do not add AI attribution (for example `Co-Authored-By`) to commits, PRs, or messages.

## Python and schema rules

- Pin dependencies exactly (`==`) in `ingester/pyproject.toml`.
- The ingester has no migration mechanism. It runs `ingester/src/apple_health_ingester/sql/001_schema.sql` with `CREATE ... IF NOT EXISTS` on each run, so a changed table definition does not reach an existing database. Ask before changing the schema.
- Keep secondary indexes as `CREATE INDEX IF NOT EXISTS`: the ingester drops them before the bulk load and rebuilds them afterwards. An index that the load needs (for `ON CONFLICT`) must be `UNIQUE` or a primary key.
- `ingester/tests/test_schema.py` checks that the packaged schema defines `records`. Update it with the schema.

## Dashboard rules

- `ingester/tests/test_dashboards.py` scans the JSON in `grafana/provisioning/dashboards/health/`. Distance queries (`measurement = 'Distance`) must convert miles with `WHEN 'mi' THEN`. `summary.json` must not bucket days with `$__timeGroup(time, '1d')`. Use the session timezone instead.
- Grafana connects as the read-only `grafana` role. Do not grant it write access or point the datasource at another user.

## Secrets and health data

- Do not commit `export.zip`, an extracted `export/` directory, `ingester/config.yaml`, or real health rows. Tests use generated data (`ingester/tests/test_health_data_generator.py`).
- `.env` holds `POSTGRES_PASSWORD`, `GRAFANA_DB_PASSWORD`, and `GRAFANA_ADMIN_PASSWORD`. Read `.env.example` only.
- Do not paste real records, device names, or GPX routes into issues, PRs, tests, or comments.

## What to avoid

- Do not publish container ports beyond `127.0.0.1` in `docker-compose.yml`. The database holds health data.
