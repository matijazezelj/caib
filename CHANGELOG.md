# Changelog

Notable changes, newest first. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[semver](https://semver.org/spec/v2.0.0.html).

The reasoning behind a change lives in [DECISIONS.md](DECISIONS.md) — this file
is the index, not the record.

## [Unreleased]

- Images: TimescaleDB 2.32.2 (compose, backup, CI, tests, bench) and HA
  `timescaledb-ha:pg18.7-ts2.32.2`, Vector 0.63.0, Grafana 13.4.0 (#106),
  etcd 3.7.5 (#108), uv 0.13.15 in the Python images. One PR bumps every copy
  of each pin, replacing Dependabot's #101, #103 and #109, which each changed
  one copy and failed `check_image_pins.sh`. Existing volumes: `migrate`
  updates the extension to 2.32.2.
- Python: boto3, httpx 0.29.0, fastapi 0.166.0, uvicorn 0.56.0 (#110);
  `astral-sh/setup-uv` 10.4.2 in CI (#107).

## [0.2.1] - 2026-12-05

Patch pre-release: fixes and dependency updates, no new features and no
migrations. Upgrading from 0.2.0 is `git pull && make up`.

- `make demo` no longer lets `.env` override variables set in the shell, so
  `CAIB_PG_PORT=55432 make demo` reaches a stack started on that port.
- Dependabot cooldown: version updates wait until a release is 7 days old (14 for
  Python majors) on all four ecosystems. Security updates are unaffected.
- Dependency bumps: Grafana 13.3.2 (#92), uv 0.13.12 in the Python images (#96),
  cryptography 50.0.2 and uvicorn 0.54.0 (#97).
- Sigma converter: the generated rule now starts with the upstream rule's id,
  title, author, link (`--source-url`), licence and references, as the
  Detection Rule License 1.1 asks. Before, only the id was kept.
- `make restore-test` seeds demo data when the database is empty and fails on
  0 events. Before, a fresh volume passed by comparing 0 with 0.
- Test containers and the restore drill's scratch Postgres are removed with
  their anonymous volumes (`docker rm -f -v`); they used to pile up.
- Fixed the 0.1.0 entry: Dependabot watches four Dockerfile directories, not
  three.

## [0.2.0] - 2026-11-26

Second pre-release. It adds three SaaS modules, which brings CAIB to seven
sources. It tests HA failover under a hard kill and a network partition, and
makes the agent API usable from clients that only offer read-only tools (HIB).

**Verification status.** This is unchanged from 0.1.0 in kind: everything is
tested against fixtures, in CI and in the local release checks (`make demo` with
all seven modules, `make restore-test`, `make ha-failover-test`; the chaos
modes were run 4× each on fresh clusters). **No module has been verified
against a real account.** The three new modules are built from vendor
documentation, and their fixtures are SYNTHETIC.

### v0.2 P1: three new modules, HA chaos tests

- `github_audit` module: GitHub organization audit log poller (GitHub
  Enterprise Cloud), 5 rules + dead-man, dashboard, compose profile
  `github_audit`. Fixtures SYNTHETIC; live verification pending.
- `slack_audit` module: Slack Audit Logs API poller (Enterprise orgs) with
  expiring-cursor recovery, 6 rules + dead-man (admin role granted, Slack
  anomaly, auth settings changed, data export, app install/scope expansion,
  bulk file download), dashboard. Fixtures SYNTHETIC; live verification pending.
- `google_workspace` module: Admin SDK Reports API poller (login, admin, drive,
  token grants, saml), service-account JWT signed with `cryptography`, 6 rules
  + dead-man, dashboard, compose profile `google_workspace`. Fixtures
  SYNTHETIC; live verification pending.
- Sigma converter: field maps for `github_audit` and `google_workspace`
  (Workspace bridges `<app>.googleapis.com` to the Reports API application name).
- `make ha-chaos-test`: HA failover under a hard kill (SIGKILL; promotion bounded by
  the Patroni TTL) and a network partition of the leader. It checks no split brain via
  direct writes to the isolated node, HAProxy routing to the new leader only, and
  pg_rewind rejoin with the divergent writes discarded. Detection continuity is
  asserted in both; async-replication loss is measured and reported.
  `scripts/ha_failover_test.sh` takes a mode (`stop|kill|partition`);
  `make ha-failover-test` is unchanged.

### Agent layer: read-only tool annotations, HIB design

- All seven MCP tools are annotated `readOnlyHint` (plus non-destructive,
  idempotent, closed-world). HIB and other clients that only offer read-only
  tools dropped every CAIB tool before this.
- `docs/design/HIB_INTEGRATION.md`: design for investigations across CAIB and
  SIB driven by HIB (proposal, not built).

## [0.1.0] - 2026-11-26

First tagged release, published as a **pre-release**. It includes the whole
initial build, spec phases 0–8:
- four source modules: AWS CloudTrail, GCP Audit, Azure Activity and Cloudflare;
- the loader with dedup into a TimescaleDB hypertable;
- SQL detection rules with dead-man rules and a Sigma converter;
- Grafana dashboards;
- an HA overlay (Patroni + HAProxy);
- pgBackRest backups;
- a read-only agent API with an MCP server.

Those phases are not itemised; what follows is what changed after them, by
pull request.

**Verification status.** Everything below is tested against fixtures, in CI and
in the local release checks: `make demo`, `make restore-test`, and
`make ha-failover-test` including detection continuity. **No module has been
verified against a real cloud account yet.** The Vector-based modules (CloudTrail,
GCP) only got a working database endpoint in this release (see the image batch
below).

### Python dependency batch (November)

- One lock update replacing dependabot #42 #43 #70 #77 #78 #79 #80: psycopg
  3.3.9 (floor raised in core, pollers and agentapi), psycopg-pool 3.3.3,
  FastAPI 0.165.0, pytest 9.2.0, ruff 0.17.6, PyYAML 6.0.4, boto3 1.44.12, and
  the security updates PyJWT 2.15.1, urllib3 2.8.0, certifi 2026.11.20,
  opentelemetry-api 1.45.2.

### Image batch: TimescaleDB 2.32.1, Vector 0.62

- Images: `timescale/timescaledb` 2.32.1-pg18 (compose, backup, CI, tests, bench),
  HA `timescale/timescaledb-ha:pg18.7-ts2.32.1`, `timberio/vector` 0.62.0,
  `grafana/grafana` 13.3.1, `coreos/etcd` v3.7.4, `uv` 0.13.10 — one PR replacing
  dependabot #63 #66 #67 #68 #69. Existing volumes: `migrate` updates the
  extension; restart loader/detect afterwards (docs/DEPLOY.md §8).
- Fix: the Vector services now set `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION`;
  since Vector 0.57 their `${CAIB_PG_URL}` endpoint (and GCP/SQS settings) had
  been passed through as literal strings.

### HA failover: detection continuity

- `make ha-failover-test` now asserts detection keeps working across a
  failover: an alert before the kill, a new alert within 240s after
  promotion, exact alert event_count vs events (nothing lost or
  double-counted), one notification per alert, and loader/detect heartbeats
  advancing on the new primary. Measured: first post-failover alert ~130s
  after the primary stop.
- `ha_inserter.py`: event_time fixed per sequence number across retries, so
  a retried ambiguous commit can't become a duplicate event.
- A failed failover run restarts the stopped node on exit.

### Configurable retention

- Raw-event retention is configurable: `CAIB_EVENTS_RETENTION_DAYS` (e.g. 2555
  for 7 years, 0 = never drop) and `CAIB_CAGG_RETENTION_DAYS`, applied by
  `migrate` idempotently. Unset changes nothing, so the 90/400-day defaults and
  hand-tuned policies stay. Bad values fail migrate before anything changes.
  Disk sizing per retention period in docs/DEPLOY.md.
- Agent API: the event lookback ceiling now follows the configured raw-event
  retention (read live per request; none when retention is 0) instead of a fixed
  90 days, and is reported as `window.max_lookback_days`. MCP instructions and
  docs/AGENT_API.md updated.

### Public-release polish (#76)

- Rules: five Sigma IDs cited in rule comments matched nothing upstream. None of the
  rules was derived from Sigma; three now describe themselves, two name the related
  SigmaHQ rule (real ID, author, DRL 1.1) as related, not derived. Guidance updated.
- README: quickstart needs uv (`make up && make demo`); bench image 2.29.2 named;
  index size ~0.7 GB; ingest headroom marked extrapolated; aws_cloudtrail live
  verification pending.
- SECURITY.md: agentapi/, ha/, backup/ in scope; all published ports listed;
  unauthenticated Patroni REST, HAProxy stats and etcd in the HA overlay documented.
- GCP fixtures use `example-project` instead of `acme-prod`.
- CONTRIBUTING.md, PR and bug templates, CODEOWNERS; `license` in all pyprojects.
- CI: read-only token at workflow level; gitleaks history scan (digest-pinned image,
  reviewed false positives in .gitleaksignore).

### Public-release audit

- Audited the public repo (history, PR text, CI logs, docs, GitHub settings):
  no real secrets. GitHub secret scanning, push protection, Dependabot alerts,
  CodeQL and private vulnerability reporting enabled; business-context wording
  in the spec neutralised.

### Model-selection guidance

- `docs/AGENT_API.md`: which Claude model and effort to point at the agent
  layer, per job (unmeasured starting points).
- MCP: `get_alerts` / `top_actors` descriptions route to the follow-up tool;
  `list_rules` reports a missing rules directory legibly.
- `.claude/agents/`: `check-runner` (Haiku) and `module-reviewer` (Sonnet).

### TimescaleDB 2.30.0

- `timescale/timescaledb` 2.30.0-pg18 everywhere the single-node image is named
  (supersedes #17 and the backup-image part of #29).
- `migrate` now runs `ALTER EXTENSION timescaledb UPDATE` in a fresh session on
  every start. Before, an existing database stayed on its old extension version
  after an image bump. **Upgrading:** `make up`, then
  `docker compose restart loader detect` (and agent-api/pollers) — see
  `docs/DEPLOY.md` §8.

### Cleanup

- Removed dead code: `caib_core/db.py` (never imported since Phase 0), an
  unreachable "not implemented" branch in the `caib-core` CLI, an unused
  counter in `scripts/demo_seed.py`; committed `.DS_Store` files and `.gitkeep`
  placeholders in directories that have content.
- README: corrected stale facts (test count, entrypoints, what binds to
  loopback, which services read through HAProxy `:5001`, search latency,
  Slack not being a shipped module) and moved the dev/test note into
  Quickstart.

### Python 3.14

- All three images on `python:3.14-slim` (supersedes #31). `.python-version`
  pins dev and CI to 3.14 so the tests run on the interpreter the images ship;
  code stays compatible with 3.12.

### HA overlay

- `coreos/etcd` v3.7.1 (#9), `haproxy` 3.4-alpine (#8),
  `timescale/timescaledb-ha` pg18.6-ts2.30.0. `make ha-failover-test` passes on
  the upgraded cluster, before and after the extension update.
- Fixed: `make ha-up` over an existing cluster could fail in migrate with
  "read-only transaction" — HAProxy routed :5000 to replicas for ~9s after
  starting. Servers now start `init-state down`.

### Grafana 13.2.2

- `grafana/grafana` 13.2.2 (supersedes #10, #28). Verified on a running demo
  stack: provisioning, datasource and all four README dashboards render; the
  screenshots are re-rendered on 13.2.2.
- `compose.render.yml` passes a renderer token (`CAIB_RENDERER_TOKEN`), which
  Grafana 13 requires to render.

### Dependency batch (2026-09-16)

- Python: `mcp` 2.2.0, `psycopg`/`psycopg-binary` 3.3.5 (and the `>=3.3.5`
  floors), `ruff` 0.16.8, `boto3` 1.43.96. Supersedes #22, #23, #25.
- `ghcr.io/astral-sh/uv` 0.12.15 in all three Dockerfiles (#18–#20);
  `astral-sh/setup-uv` v10.1.0 in CI (#24).
- `timberio/vector` 0.58.0 in compose **and** in the Vector tests, which is what
  actually exercises it (#7).

### Dependency PR hygiene

- Test fixture pauses TimescaleDB policy jobs on each test database, removing
  intermittent `LockNotAvailable`/`DeadlockDetected` CI failures.
- `scripts/check_image_pins.sh` also checks image constants in `tests/` and
  `scripts/`, and requires the Vector pins to agree — a compose-only image bump
  can no longer pass CI while the tests run the old image.
- Dependabot groups Dockerfile base-image bumps across directories into one PR.

### Agent query layer: review fixes and MCP over HTTP

- MCP over Streamable HTTP at `/mcp` on the `agent-api` service, behind the
  same bearer token: an agent needs only the token, not the `caib_agent_ro`
  password. Stateless, JSON responses. stdio (`caib-agent-mcp`) is unchanged.
- New `CAIB_AGENT_ALLOWED_ORIGINS`: any request carrying an `Origin` header
  not listed there gets 403, on `/v1` and `/mcp` (DNS-rebinding guard).
- Fixed: `make up` failed for every `.env` created before the agent layer —
  compose required `CAIB_AGENT_API_TOKEN` with `:?`, which compose evaluates
  even when the `agent-api` profile is off. The service's own startup check
  still refuses an empty token.
- Fixed: the `agent-api` service could never authenticate on a compose stack —
  `migrate` was not given `CAIB_AGENT_RO_PASSWORD`, so `caib_agent_ro` was
  created without a password. Existing stacks: re-run `make migrate`.
- Fixed: `GET /v1/actors/{actor}` returned 404 for any actor containing `/`,
  i.e. every AWS IAM ARN.
- Fixed: `get_alerts` and `alert_summary` hid open and acked alerts whose
  rule last matched more than 7 days ago (and could not reach them at all past
  90 days), so "what is open?" could answer "nothing". Unresolved alerts now
  ignore the default window; an explicit `since` applies to every status and
  is no longer clamped for alerts.
- Fixed: `truncated` was true whenever a page was exactly full, even with no
  more rows. It now means more rows exist.

### Agent query layer

- New optional read-only query surface over the audit log, compose profile
  `agent-api`: an HTTP/JSON API (`caib-agent-api`) and an MCP stdio server
  (`caib-agent-mcp`), both over one shared query core (`caib_core.query`).
  Seven questions: `search_events`, `get_alerts`, `alert_summary`,
  `top_actors`, `actor_activity`, `module_health`, `list_rules`.
- New database role `caib_agent_ro` (migration 0008): `SELECT` on five named
  tables and nothing else — no `ingest.*`, no `detect.outbox` — plus
  `statement_timeout=15s` and `default_transaction_read_only=on`. It is a
  different, much narrower role than Grafana's `caib_ro`.
- Read-only v1: there is no endpoint or tool that acknowledges, closes or
  creates anything, and no write privilege behind them if there were.
- New workspace member `agentapi` and a third image, `caib-agent-api`, added
  to dependabot and the CI build job.
- Two new generated secrets in `.env`: `CAIB_AGENT_RO_PASSWORD` and
  `CAIB_AGENT_API_TOKEN`. The API refuses to start without the latter. An
  existing `.env` needs both added by hand — see `docs/AGENT_API.md`.

### Supply chain and CI

- Bumped `actions/checkout` to v7.0.1 and `astral-sh/setup-uv` to v10.0.1, off
  the deprecated Node 20 runtimes, and pinned both to full commit SHAs.
- Added `.github/dependabot.yml`: weekly `github-actions`, `docker` (the four
  Dockerfile directories), `docker-compose` (the six stack image pins) and `uv`
  (the workspace lock, minor and patch grouped).
- Added `scripts/check_image_pins.sh`, which inventories every image reference
  and fails on an untagged/`:latest` image or on the copies of the
  `timescale/timescaledb` pin disagreeing — neither is something dependabot
  catches.
- CI now has a `build` job: `docker build` for all four images (core, poller, agent-api, timescaledb-backup) (no push) and
  `docker compose config -q` for the base file and each overlay, with all
  profiles enabled. `test` now waits on `lint`.
- Both Python images build from `uv.lock` (`uv sync --frozen --no-dev
  --no-editable --package …`) instead of `pip install .`, so a container ships
  the dependencies the lockfile pins rather than whatever pip resolved that
  day. Both now run as `caib`, uid 10001.
- Added `SECURITY.md`.

### Reliability and ops (#4)

- `detect.outbox`, `detect.alerts` and `ingest.dead_letter` are swept on a
  retention schedule; nothing bounded them before.
- `CAIB_NOTIFY_FORMAT` is actually passed to the detect service in compose. It
  was documented but never wired.
- A bad `CAIB_NOTIFY_MIN_SEVERITY` is rejected at startup rather than at the
  first alert.
- A YAML error in a rule file no longer kills the detect process on SIGHUP.
- A permanently-flooding rule re-notifies the overflow meta-alert on an
  interval instead of once and never again.
- `notify.drain` POSTs the webhook outside the outbox transaction.

### Tests (#3)

- Coverage for the rule and envelope guardrails and for transport retry.

### Docs (#2, #1)

- README says how CAIB compares to the alternatives, and that HA is optional.
- `scripts/preflight.sh` says so when it cannot check for shipped passwords
  instead of passing silently.

[Unreleased]: https://github.com/matijazezelj/caib/commits/main
