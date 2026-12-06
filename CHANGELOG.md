# Changelog

All notable changes to this project will be documented in this file.

<!-- towncrier release notes start -->

## [1.1.0] - 2026-12-06

### Fixed

- Log only the query length in search_memory invocations, never the raw query text. (+search-query-length)
- Fixed search_memory dropping result lines by slicing the per-type limit to the total limit; all server lines are now returned. (+search-slice)
- Fix `get_user_graph` to honor `limit` by breaking pagination, closing the async client, and truncating buffered facts; fix `search_memory` crash when a fact has a null score by treating it as zero in ranking and sort. (+user-graph-limit)
### Changed

- Logged the winning claim's `job_id` on ingest `409` conflicts in `add_memory`, so operators can trace the duplicate-claim winner from tool logs. (+conflict-job-id-log)
- Harden the runtime image with an explicit `COPY` allowlist (`pyproject.toml`, `README.md`, `openzync_mcp/`) instead of `COPY . .`, so `.env` secrets, `.venv`, or `.git` can never bake into the image even if `.dockerignore` regresses (`.env` stays git-ignored and docker-ignored). Move the `--cov-fail-under=80` gate from `make test-coverage` into `pyproject.toml` pytest `addopts` so every `pytest` run — local and CI — enforces it. (+dockerfile-allowlist-coverage-gate)
- Add a real `GET /health` liveness route (Starlette `custom_route`, excluded from the MCP schema) and switch the Docker `HEALTHCHECK` from a TCP connect to that endpoint, so orchestrator probes verify the process serves HTTP instead of just an open port. (+health-route)
- Warned loudly on degraded ingest in `add_memory`: the tool now logs `mcp.tool.degraded` with the job id and reason and appends the degradation warning to the result message, instead of reporting success silently. (+ingest-degraded-warning)
- Returned an explicit partial-wipe message from `delete_memory` (with an `mcp.tool.partial_wipe` warning log, redacting the confirm value) when the S3 blob sweep partially failed, instead of reporting full success. (+partial-wipe-message)
- Consolidated per-tool log formatting into one shared helper; no behaviour change. (+tool-log-helper)
- Use the SDK's typed Pydantic models at the tool boundary: `add_memory` accepts `Message` objects (1–1000) and `add_fact` accepts `FactTriple` objects (1–500), replacing manual validation. `add_memory` now creates the session on demand (`create_session=True` by default; a 409 means it already exists) and states explicitly when it created one. (+typed-ingest-args)
## [1.0.0] - 2026-10-22

### Breaking Changes

- **BREAKING:** the `--api-key` command-line flag is removed — the key is read from `OPENZYN_API_KEY` only, because argv is world-readable in `ps` output and lands in shell history. The server now validates `OPENZYN_BASE_URL`/`--base-url` at startup: plain `http://` is rejected for non-loopback hosts (the API key is a bearer token on every request), and the optional `OPENZYN_MCP_ALLOWED_HOSTS` allowlist restricts the accepted hosts — listing a host also opts it into plain HTTP with a loud warning. (+base-url-validation)
- **BREAKING:** `update_project_member` now requires the `role` argument — it used to default to `"member"`, so a call that omitted it silently demoted a project owner to member and reported success. The tool now fails with a validation error instead. (+projects-role-required)
### Added

- Pass `idempotency_key` through on `add_memory` so retries and replayed tool calls dedupe server-side instead of creating duplicate memories. (+add-memory-idempotency-key)
### Fixed

- Point the facts pagination hint at the `cursor` parameter so page 2 resolves instead of returning a 422. (+facts-cursor-hint)
- Emit fact timestamps as RFC-3339 (`2026-02-01T00:00:00Z`) instead of Python's `str(datetime)` form (`2026-02-01 00:00:00+00:00`), so `get_fact_history` and `retract_fact` speak the same timestamp format as every other OpenZync surface. (+facts-iso-timestamps)
- Parse the base-URL host as an IP address when deciding whether plain `http://` is allowed, instead of matching the string prefix `127.`. A host such as `http://127.attacker.test` was previously accepted as "loopback", so the `OPENZYN_API_KEY` bearer token was sent to it in cleartext. `localhost`, the `127.0.0.0/8` range and `::1` are still accepted. (+loopback-host-validation)
### Changed

- Bound the entity edge fan-out with a 10-second timeout that raises loudly instead of waiting out the slowest source on every call. (+graph-fanout-timeout)
## [Unreleased]
