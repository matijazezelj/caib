# caib — Cloud Audit In a Box

A self-hostable cloud/SaaS audit-log SIEM on boring infrastructure:
**Vector + PostgreSQL/TimescaleDB + Grafana**, packaged with Docker Compose.
Each log source is a module that ships everything end-to-end: collector config,
field mapping, a provisioned dashboard, seed detection rules, a dead-man
rule, and test fixtures. The database schema and migrations are shared core.

Full design: [`caib-build-spec.md`](caib-build-spec.md). Deviations and
empirical findings: [`DECISIONS.md`](DECISIONS.md).

## Quickstart (dev)

Requires Docker with the Compose plugin and [`uv`](https://docs.astral.sh/uv/)
(`make demo` runs a Python seed script through it).

```sh
make up        # generates .env with random passwords on first run, builds, starts
make demo      # needs the stack from `make up`; seeds 30 days of fixture data + fires sample detections — no cloud creds
# Grafana: http://127.0.0.1:3000 (admin / CAIB_GRAFANA_ADMIN_PASSWORD, printed
# by the first `make up` and stored in .env)
make logs      # follow everything
make down      # stop
```

For development:

```sh
make test      # ruff + pytest (pytest starts a throwaway timescaledb container)
```

Postgres, Grafana and the optional agent API bind to `127.0.0.1`
(`CAIB_BIND_ADDR`). Putting this on a
real host — reverse proxy, TLS, what to monitor — is
[docs/DEPLOY.md](docs/DEPLOY.md).

`make up && make demo` gets a cold clone to populated dashboards (Overview, per-module,
Alerts) and real firing alerts in under two minutes.

## What it looks like

Everything below is `make demo` output — synthetic fixture data, zero cloud
credentials, zero clicks.

**Overview** — cross-module event rates, failure rates, open alerts, ingest
health, and the raw event stream:

![CAIB Overview dashboard](docs/img/overview.png)

**Alerts** — the detection engine's output, filterable by status/severity;
recurrences fold into one row with an event count:

![CAIB Alerts dashboard](docs/img/alerts.png)

**Per-module dashboards** (one per source; aws_cloudtrail shown) — module
event rates, top actors/actions, failures, module-specific panels, raw stream:

![CAIB aws_cloudtrail module dashboard](docs/img/module-aws-cloudtrail.png)

**Search** — the "find `foo-prod` in everything" workflow: substring match
over every event's curated fields (actor, action, target, src_ip, attrs),
trgm-indexed on the hot window:

![CAIB Search dashboard](docs/img/search.png)

Screenshots regenerate via the optional renderer overlay — see
[`compose.render.yml`](compose.render.yml).

## Stack

| Component | Image | Notes |
|---|---|---|
| Database | `timescale/timescaledb:2.32.1-pg18` | TSL build required (Apache-only build lacks compression/retention/caggs) |
| Collector | `timberio/vector:0.62.0-debian` | push sources (S3/SQS, Pub/Sub) |
| Dashboards | `grafana/grafana:13.3.2` | fully provisioned, read-only DB role |
| Core services | `caib-core` (built here) | `migrate` / `loader` / `detect` / `retention` / `healthcheck` entrypoints |
| Pollers | `caib-poller` (built here) | one image, `CAIB_MODULE` selects the module |
| Agent query layer | `caib-agent-api` (built here) | optional; read-only HTTP/JSON + MCP, profile `agent-api` |

## Agent query layer (optional)

A read-only query surface for LLM agents — an HTTP/JSON API and an MCP server
(Streamable HTTP at `/mcp` on the same service, or stdio) over one shared query
core.

```sh
docker compose --profile agent-api up -d
curl -sH "Authorization: Bearer $CAIB_AGENT_API_TOKEN" \
  'http://127.0.0.1:8088/v1/alerts/summary' | jq
```

Seven questions: `search_events`, `get_alerts`, `alert_summary`, `top_actors`,
`actor_activity`, `module_health`, `list_rules`. It connects as `caib_agent_ro`,
a role with `SELECT` on five tables and no write privilege at all — so it cannot
see the raw `ingest.*` payloads, and there is no way to acknowledge or close an
alert through it. Loopback-bound, bearer token required, and it refuses to start
without one.

Point an MCP client at the running service with just the token:

```sh
claude mcp add --transport http caib http://127.0.0.1:8088/mcp \
  --header "Authorization: Bearer $CAIB_AGENT_API_TOKEN"
```

Full reference, the grant rationale and the stdio setup:
**[docs/AGENT_API.md](docs/AGENT_API.md)**.

## How this compares

CAIB is deliberately narrow: **cloud and SaaS audit logs**, on infrastructure you
already run, with no per-GB bill. That scope is the whole design, and it is the
reason to pick it — or to pick something else.

| | CAIB | Security data lake (e.g. [Matano](https://github.com/matanolabs/matano)) | Commercial SIEM (e.g. Panther, Splunk, Sentinel) |
|---|---|---|---|
| Runs on | any Docker host — laptop, VPS, on-prem | an AWS account (deploys into it, serverless) | vendor cloud |
| Storage | one PostgreSQL + TimescaleDB | Iceberg on S3, queried via Athena/Trino/Snowflake | vendor-managed |
| Scale | single node — ~1.3B events/day of ingest headroom, extrapolated from the bench, 90-day hot window | petabyte | petabyte |
| Cost model | your hardware | object storage + per-query scan | per-GB/TB ingested |
| Substring search | trgm-indexed, ~0.14 s over 30 days | per-query lake scan | vendor-indexed |
| Sources | 4 shipped, cloud/SaaS audit only | 50+, all security telemetry | many, all security telemetry |
| Operational surface | one compose file, one database | a serverless AWS stack | SaaS |

**Use a security lake or a commercial SIEM instead when** you need petabyte
scale, sources beyond cloud/SaaS audit logs (EDR, VPC flow, endpoint), query
from multiple engines over an open table format, or a vendor to call at 3am.
Those are real requirements and CAIB does not meet them.

**Use CAIB when** the audit logs *are* the point — who changed what in AWS, GCP,
Azure, Cloudflare (Slack and others via the module recipes) — and you want them in a database you already know how
to operate, back up and query, with analyst search that answers in
well under a second and a bill that does not scale with ingest.

The volume argument is the load-bearing one. Cloud and SaaS *audit* logs are
orders of magnitude smaller than host or network telemetry: a workload that fits
comfortably in one Postgres does not need a lake, and paying a lake's
operational and query cost to hold it is a bad trade. The numbers behind that
claim are in [Measured performance](#measured-performance-make-bench); the
ceiling it implies is in [Retention defaults](#retention-defaults).

## Modules

Enable a module by starting compose with its profile, e.g.
`docker compose --profile cloudflare_audit up -d`.

| Module | Type | Status |
|---|---|---|
| `aws_cloudtrail` | push (S3 → SQS → Vector) | ready: ingest + 7 rules + dashboard; live S3/SQS verification pending |
| `gcp_audit` | push (Pub/Sub → Vector) | ready: ingest + 5 rules + dashboard; live Pub/Sub verification pending |
| `azure_activity` | poller (ARM REST) | ready: ingest + 5 rules + dashboard; live verification pending |
| `cloudflare_audit` | poller | ready: ingest + 5 rules + dashboard; live API verification pending a token |
| `github_audit` | poller (GitHub Enterprise Cloud org audit log) | ingest + 6 rules + dashboard; fixtures SYNTHETIC, live verification pending |
| `slack_audit` | poller (Enterprise orgs) | built: ingest + 7 rules + dashboard; **SYNTHETIC** fixtures, live verification pending |
| `google_workspace` | poller (Admin SDK Reports API) | SYNTHETIC: ingest + 6 rules + dashboard built from docs; live verification pending |
| `zoom` | poller | recipe in [docs/NEW_MODULE_HOWTO.md](docs/NEW_MODULE_HOWTO.md) |
| `knowbe4` | poller | recipe in [docs/NEW_MODULE_HOWTO.md](docs/NEW_MODULE_HOWTO.md) |

Adding a source? Read [docs/NEW_MODULE_HOWTO.md](docs/NEW_MODULE_HOWTO.md).
Converting public Sigma cloud rules: `uv run python -m caib_core.sigma
--module aws_cloudtrail rule.yml` (existence shape; see the module for limits).
Slack notifications: point `CAIB_NOTIFY_WEBHOOK_URL` at an incoming webhook —
Block Kit formatting is automatic for `hooks.slack.com` URLs.
Backups: [docs/BACKUPS.md](docs/BACKUPS.md). Deploying on a real host:
[docs/DEPLOY.md](docs/DEPLOY.md).

## High availability

Optional, and not needed to run CAIB. Single-node is the default and the
supported path for most deployments; this overlay exists for production
environments that need the primary to survive losing a node. Skip it unless
that is a requirement you actually have.

```sh
make ha-up             # Patroni x3 + etcd + HAProxy (lab, single host)
make ha-failover-test  # graceful stop of the primary under write load; asserts zero loss
make ha-chaos-test     # hard kill, then network partition of the primary
make ha-down
```

The HA overlay (`compose.ha.yml`) runs three `timescale/timescaledb-ha` nodes
(TSL TimescaleDB + Patroni) with etcd as DCS and HAProxy in front: writers use
`:5000` (primary only), Grafana and the agent API use `:5001` (replicas *and*
primary, so reads survive replica loss). Timescale's compression/retention/cagg jobs
follow the primary automatically — they're catalog state, not node state.

**What the failover tests prove.** All three modes run `scripts/ha_failover_test.sh
<mode>` against a healthy cluster: 20 synthetic writes/s plus a detection probe
through HAProxy, a fault on the leader, then a new leader, writes resuming through
`:5000`, HAProxy routing only to the new leader, Grafana answering, the Timescale jobs
on the new primary, and the old node back as a streaming replica on the new timeline.
Detection continuity is checked the same way in every mode: an alert before the fault,
a new alert for events landed after it, each alert's `event_count` exactly equal to
its events in `caib.events`, and one `new` outbox row per alert.

| Mode | Fault | What it adds | Measured |
|---|---|---|---|
| `stop` | `docker stop` (Patroni releases the leader key) | zero committed-write loss asserted | promotion 1.4–1.7s, writes resume 9.5–14.5s |
| `kill` | `docker kill` (SIGKILL; key must expire) | promotion inside `[ttl − loop_wait − 1, ttl + loop_wait + retry_timeout]` = [19s, 50s], computed from the live Patroni config; faster means the key was released, so not a hard failure | promotion 25.5–26.6s, writes resume 29.8–31.7s; rejoin by `pg_rewind` in 4s |
| `partition` | `docker network disconnect` (leader alive, cut off from etcd, HAProxy and replicas) | the isolated leader's last accepted write (real INSERTs over its local socket, proven to work before the fault) is earlier than the new leader taking the key; the rows it accepted while isolated are on no node after it rejoins | isolated leader refuses writes from 10.4–12.1s, new leader at 22.0–23.6s, writes resume 27.7–29.5s; rejoin by `pg_rewind` in 4–5s |

Measured on an arm64 laptop: four `kill` and four `partition` runs, run back to back
on four fresh clusters (`make ha-chaos-test`), and three `stop` runs. Earlier runs
on reused clusters while the test was being built gave hard-failure promotion
22.5–28.4s and an isolated-leader write window of up to 16.8s; quote those as the
outer range. The bounds follow from Patroni's loop: a cut-off leader demotes when its
next key refresh fails after `retry_timeout`, which takes up to `loop_wait +
retry_timeout` (20s). The first alert for events landed after the failover came 62–120s
after they landed in every mode: the 60s safety lag plus wherever the rule's 60s
interval happened to fall. It is not a property of the failure mode. Detect crashes on
the broken connection, and compose restarts it until a primary answers: once or twice
per `stop`, and 7–8 times per hard failure.

Replication is **asynchronous** (no `synchronous_mode` in `ha/patroni.yml`). A hard
kill or partition can therefore lose commits the replicas had not received. `kill` and
`partition` measure that loss instead of asserting zero. Every run lost 0
acknowledged writes at 20 writes/s, which shows the lag was small, not that loss
cannot happen. The partition runs also show the real exposure. The cut-off leader
accepted writes for 10–17s (18–30 probe writes) until Patroni demoted it, and
`pg_rewind` then discarded them. Here no application could reach it, because every
client goes through HAProxy. A client that can still reach an isolated leader
directly would get those writes acknowledged and then lose them. Patroni's
`synchronous_mode: true` only promotes a replica that holds every acknowledged
commit. It falls back to async when no synchronous replica is up, unless
`synchronous_mode_strict` is set, which blocks writes instead. Neither is tested here.

Negative controls showed the new checks can fail. `HA_KILL_SIGNAL=TERM` (a graceful
stop disguised as a kill) fails the lower bound. `patronictl pause` plus a manual
failover (the isolated leader never demotes) fails with `SPLIT BRAIN`. A partition run
interrupted 5s after the fault restored the node from its EXIT trap and reported the
cluster healthy.

**Promoting the lab overlay to real hosts:**

- Run **3 etcd nodes** (the overlay runs 1 — fine for a lab, a single point of
  failure anywhere real). Point `ha/patroni.yml`'s `etcd3.host` at the cluster.
- One database node per host; replace the compose DNS names in
  `PATRONI_*_CONNECT_ADDRESS` and `ha/haproxy.cfg` with real host addresses
  (and drop the `resolvers docker` section — it exists for container DNS).
- Run HAProxy on 2+ hosts with a VIP (keepalived) or use client-side
  multi-host connection strings.
- Give each node local NVMe for `PGDATA`; set `shared_buffers` etc. for the
  hardware (the overlay ships Postgres defaults).
- Add backups before you need them: see [docs/BACKUPS.md](docs/BACKUPS.md).
- The app → HAProxy → Postgres hop now crosses a network: set
  `CAIB_PG_SSLMODE=verify-full` with server certs and narrow `ha/patroni.yml`'s
  `pg_hba` from `0.0.0.0/0`. See [docs/DEPLOY.md](docs/DEPLOY.md).

## Measured performance (`make bench`)

Not asserted — measured. `make bench` replays 1M representative events
(CloudTrail/GCP/Slack-shaped, spread over 30 days) through the real
landing → loader path on a throwaway TimescaleDB and commits the results to
[`bench/results/`](bench/results/). From the committed run on a laptop
(`0.1.0-2026-08-24`), taken on `timescale/timescaledb:2.29.2-pg18` (the image
recorded in the results JSON; newer pins have not been re-benched):

| Measurement | Result |
|---|---|
| Raw vendor JSON | 1.03 GB (1M events) |
| Loader throughput (landing → events, dedup + search_text) | **14,700 events/s** |
| Hot size (heap + indexes, rowstore) | 2.0 GB — 0.47 GB of that is the trgm search index |
| After columnar compression | **0.22 GB** — 9.3x vs the full hot footprint, ~6x pure data compression (heap 1.28 GB → 0.22 GB); the difference is the ~0.7 GB of b-tree/GIN indexes (0.47 GB trgm + 0.24 GB others), which don't exist on compressed chunks |
| Dedup re-insert against **compressed** chunks | 19,300 events/s, zero new rows |
| `module+time` filter (3d) hot → compressed | 5 ms → 2 ms |
| `search_text ILIKE` over 30 days | 0.14 s hot (trgm) / 0.21 s compressed scan |

The analyst-search index is the biggest measured tradeoff: before migration
0005 the loader did 31,200 events/s into a 1.52 GB hot tier (that run is in
the git history of the results file). The GIN/trgm index costs roughly half
the ingest throughput and ~0.5 GB of hot storage, and buys sub-second
substring search — the right trade for a SIEM, and now a measured one. For
perspective, 14,700 events/s extrapolates to ~1.3 **billion** events/day of
ingest headroom (from one ~68 s drain, not a sustained 24 h run); cloud/SaaS audit volumes top out orders of magnitude below that.

Numbers are from a single run on a shared laptop — expect ±20–30% run-to-run
variance. Each number's source query is recorded under `provenance` in the
results JSON. Re-run it yourself: `make bench` (takes ~3 minutes, needs
Docker).

## Release confidence checklist

```sh
make test               # ~200 tests: compressed-chunk dedup, detect crash-safety, real Vector runs
make bench              # measured ingest/compression/query numbers -> bench/results/
make ha-failover-test   # graceful primary stop under write load; asserts zero loss
make ha-chaos-test      # hard kill + network partition; bounds, split brain, rejoin
make restore-test       # backup -> scratch restore -> license/marker/count assertions
```

## Retention defaults

Events: compressed after 7 days, dropped after 90 days. Continuous aggregates
are kept 400 days (cheap). For audit evidence that has to outlive that, set
`CAIB_EVENTS_RETENTION_DAYS` (e.g. `2555` for 7 years, `0` to never drop) and
optionally `CAIB_CAGG_RETENTION_DAYS` in `.env`; `migrate` applies them on
every `make up`. Unset leaves the database as it is. Validation rules and disk
sizing per retention period are in [docs/DEPLOY.md](docs/DEPLOY.md#6-retention).
Do not edit migrations.

`caib.events` is the only hypertable, so the Timescale policies stop there.
The three plain tables that would otherwise grow forever are swept hourly by
the detect loop (or on demand with `caib-core retention --once`), with these
knobs in `.env` — `0` on any of them means keep forever:

| Variable | Default | What it deletes |
| --- | --- | --- |
| `CAIB_RETENTION_OUTBOX_DAYS` | 30 | `detect.outbox` rows already delivered |
| `CAIB_RETENTION_ALERTS_CLOSED_DAYS` | 90 | `detect.alerts` rows with `status = 'closed'`, by `last_seen`. Open and acked alerts are never deleted |
| `CAIB_RETENTION_DEAD_LETTER_DAYS` | 30 | `ingest.dead_letter` rows, by `received_at` |

## Releases

The latest tag is
[v0.2.1](https://github.com/matijazezelj/caib/releases/tag/v0.2.1), a
**pre-release** like v0.1.0 and v0.2.0 before it. Everything is tested against fixtures
and in CI, but no module has met a real cloud or SaaS account yet. See
[CHANGELOG.md](CHANGELOG.md) for what is in it, and report vulnerabilities per
[SECURITY.md](SECURITY.md).

Tags are signed with the maintainer's SSH key, the ed25519 key listed at
<https://github.com/matijazezelj.keys>
(`SHA256:6vsxJrClnEuPXkDxygc3TckxekEGb3eoCE2+KAQF/Oo`). To verify one:

```sh
curl -s https://github.com/matijazezelj.keys | sed 's/^/matijazezelj /' > /tmp/caib_signers
git -c gpg.ssh.allowedSignersFile=/tmp/caib_signers tag -v v0.2.1
```

It should report a good signature from the fingerprint above.

To cut the next one:

```sh
# 1. move the Unreleased section of CHANGELOG.md under a `## [x.y.z] - <date>`
#    heading and open a fresh empty Unreleased above it
# 2. green CI on main, plus the release confidence checklist above
git -c gpg.format=ssh -c user.signingkey="$HOME/.ssh/id_ed25519.pub" \
  tag -s vX.Y.Z -m "caib X.Y.Z"
git push origin vX.Y.Z
```

An unsigned tag on a security tool is not worth much, so don't push one.

## Licensing

CAIB is licensed under [Apache-2.0](LICENSE).

TimescaleDB Community Edition (a dependency) ships under the TSL: free to
self-host and run in production; the restriction is reselling it as a managed
database service. CAIB deployments are self-hosted, which is squarely
permitted. CI asserts the running build is the TSL one.
