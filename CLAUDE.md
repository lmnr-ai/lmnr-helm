 # CLAUDE.md — lmnr-helm

Helm charts shipped to Laminar self-host customers. The chart in `charts/laminar/` is the user-facing artifact; `laminar.yaml` is the minimal-config example operators copy and edit.

## Layout

- `charts/laminar/values.yaml` — full default values, with inline comments serving as the user-facing reference.
- `charts/laminar/templates/` — one file per Kubernetes resource. Quickwit is split across five workloads (control-plane, indexer, janitor, metastore, searcher) that share a single ConfigMap (`quickwit-configmap.yaml`) and a single ServiceAccount.
- `examples/` — opinionated overlays operators apply on top of `laminar.yaml`. Each example is referenced from `examples/README.md`.
- `CONFIGURATION.md`, `QUICKSTART.md`, `NETWORKING.md`, `DEPENDENCIES.md` — long-form docs. CONFIGURATION.md is the authoritative reference; new chart features must be linked from its TOC.

## Verification before opening a PR

Render with both AWS and an alternate (GCS / non-AWS) values file and parse the output as YAML. Helm renders successfully even when the result is malformed:

```bash
# Dummy values for the required secrets (see below); rendering fails without them.
REQ=secrets.data.NEXTAUTH_SECRET=x,secrets.data.AEAD_SECRET_KEY=x,secrets.data.POSTGRES_PASSWORD=x,secrets.data.CLICKHOUSE_PASSWORD=x,secrets.data.CLICKHOUSE_RO_PASSWORD=x,secrets.data.RABBITMQ_DEFAULT_PASS=x,secrets.data.RABBITMQ_ERLANG_COOKIE=x,secrets.data.QUICKWIT_DATABASE_URL=x
helm lint charts/laminar -f laminar.yaml
helm template test charts/laminar -f laminar.yaml --set "$REQ" > /tmp/render.yaml
python3 -c "import yaml; list(yaml.safe_load_all(open('/tmp/render.yaml')))"
```

`helm lint` passes even with required secrets missing: lint mode only logs a template `fail` as INFO. Use `helm template` without `--set "$REQ"` to check the missing-secrets error itself.

A common failure mode: two `toYaml` blocks emitted back-to-back into a `env:` array merge their last and first entries onto a single line. Use `concat` in helpers that combine two lists, then a single `toYaml`.

## Quickwit gating

The whole Quickwit stack (workloads + `QUICKWIT_*_URL` env vars on the three app pods) is gated on the `lmnr.quickwit.enabled` helper, which returns true only when BOTH `quickwit.enabled: true` AND `quickwit.s3.defaultIndexRootUri` is non-empty. The bucket gate is the important one: Quickwit pins each index's storage URI in the metastore at index-creation time, so the frontend's first-boot `initializeQuickwitIndexes` against a placeholder bucket will permanently bake the wrong URI in — later overriding `defaultIndexRootUri` does not relocate existing indexes (LAM-1649). Default is empty string; operators MUST point it at their bucket to enable Quickwit. When adding a new resource that depends on Quickwit, gate it with `{{- if include "lmnr.quickwit.enabled" . }}`, not `{{- if .Values.quickwit.enabled }}` — the latter would let the resource render against a placeholder bucket.

## Derived secrets in secrets.yaml

`secrets.yaml` auto-generates a few values when the operator hasn't set them and they aren't sourced from an external store (AWS Secrets Manager / Vault). The guard pattern is always: `not (has <KEY> $externalKeys)` (AWS + Vault `secretKeys`) plus `not (get $data <KEY>)` for the target, then emit. `$data` is `secrets.data` after the required-secret resolution below, so derive from it, not from `.Values.secrets.data`. `DATABASE_URL`/`CLICKHOUSE_URL`/`RABBITMQ_URL` follow this; so does `SLACK_ENCRYPTION_KEY`, which defaults to `AEAD_SECRET_KEY` (instance uses one at-rest key, not two). When adding a derived secret, check the target key isn't already in `secrets.data` so an explicit operator value wins and isn't emitted twice into the same Secret `data:` map.

## Required secrets (no defaults)

Since 0.4.0, `values.yaml` ships no default passwords or keys. `secrets.yaml` resolves each required key into a `$data` map before the single `range` that emits it:

- **Which keys:** every key whose default was removed (`$noDefault`) keeps its stored value. Each is required only while its reader is enabled:
  - `AEAD_SECRET_KEY`: always.
  - `NEXTAUTH_SECRET`: `frontend.enabled`.
  - `CLICKHOUSE_RO_PASSWORD`: `appServer.enabled`.
  - `POSTGRES_PASSWORD`, `CLICKHOUSE_PASSWORD`, `RABBITMQ_DEFAULT_PASS`, `RABBITMQ_ERLANG_COOKIE`: when that bundled database is enabled.
  - `QUICKWIT_DATABASE_URL`: `lmnr.quickwit.enabled`.
- **Resolution order:** `secrets.data`, else the release's existing Secret (`lookup`), else collected and reported in one `fail`.
- **Skipped:** keys listed in AWS/Vault `secretKeys`.

The `lookup` fallback is what lets pre-0.4.0 installs that relied on the old shared defaults upgrade with an identical Secret, which was verified on kind across plain, `--reuse-values` and `--reset-then-reuse-values` upgrades.

Never replace it with generated values (`randAlphaNum`, generate-then-`lookup`). `lookup` is empty under `helm template`, Argo CD and client-side dry runs, so a generated value would change on every sync and lock the app out of its databases and encrypted data. Failing there is the intended behavior.

Never compose one secret from another, including `CLICKHOUSE_RO_PASSWORD` from `CLICKHOUSE_PASSWORD` or `QUICKWIT_DATABASE_URL` from the Postgres credentials. Each stays a separately set value, and only the pre-existing derivations (`DATABASE_URL`, `RABBITMQ_URL`, `SLACK_ENCRYPTION_KEY`) remain.

## Read-only ClickHouse user

`CLICKHOUSE_RO_USER` runs user-written SQL (SQL editor, `/v1/sql`).

- **Who creates it.** The app deliberately does not create it (lmnr-private `docs/internal/sql-query-engine.md`: "provisioned out of band"). On every boot the frontend only grants and revokes its privileges: `SELECT`/`dictGet` on `default.*`, no external table functions, no `pg.*`. That works because the chart sets `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1`.
  - For self-hosters the chart is the provisioner. `clickhouse-initdb-configmap.yaml` is mounted at `/docker-entrypoint-initdb.d`, and the image runs it only on an empty data volume.
  - It runs `CREATE USER IF NOT EXISTS` with the password passed as a query parameter (`{pw:String}`, so no escaping), and always exits 0, since a non-zero exit stops ClickHouse from starting.
  - It checks `system.users` first and leaves an existing user untouched. `IF NOT EXISTS` is not enough on its own: for a user defined in a `users.d` file it still errors (`ACCESS_STORAGE_READONLY`), and it needs `CREATE USER` privilege even when the user exists. Tested on 25.10 against an existing user, blocked creation, and both together.
- **Defaults.** `laminar.yaml` sets `ch_ro_user` for new installs, while the chart default stays `default`, the main user.
  - Don't flip the chart default. Under Argo CD, where `lookup` is empty, existing installs would silently switch to a user their existing volume never created, and SQL would fail to log in.
  - With `default`, `CLICKHOUSE_RO_PASSWORD` must equal `CLICKHOUSE_PASSWORD`. `app-server` turns the read-only client off entirely when the password is unset.
- Never `ALTER` the user's password from the chart. Rotation is manual (documented), matching how the app treats the externally managed Postgres `clickhouse_ro` role.

`RABBITMQ_ERLANG_COOKIE` is live: `rabbitmq:latest` (4.x) honors the env var, and the headless service exposes 4369/25672.

Deliberate product decision: nothing warns operators who still run on the old defaults (no NOTES.txt notice, no app-side check). It is documented only, under "Installs created before 0.4.0" in CONFIGURATION.md.

## Slack integration (self-hosters)

Self-hosters use the brokered OAuth flow via `secrets.data`: `SLACK_BROKER_URL` (= `https://laminar.sh`, Laminar Cloud's origin) + `LMNR_LICENSE_KEY`. This uses Laminar Cloud's official Slack app, so self-hosters don't recreate the Slack app or set `SLACK_CLIENT_ID`/`SECRET`/`SIGNING_SECRET`/`REDIRECT_URL` (those were removed from the chart — bring-your-own is no longer supported). `LMNR_LICENSE_KEY` is the general enterprise license key (a signed `lmnr_lic_...` key, verified offline by the images and by the broker). Documented under "Enterprise License" in CONFIGURATION.md.

## Enterprise license and telemetry

The `-ee` images run EE features (Signals, clusters, alerts, Laminar Agent) for a 30-day trial, then need `LMNR_LICENSE_KEY`. The key can also be saved in the app (Settings -> License), and the env value wins. It goes through `secrets.data` like any secret, so empty values are skipped by `secrets.yaml` (an empty env var would otherwise be read as an invalid key). The images are ELv2 (https://laminar.sh/policies/ee-license), and there is deliberately no `acceptLicense` value. The usage heartbeat opt-out (`LAMINAR_TELEMETRY_DISABLED`, frontend only) deliberately has NO typed value in `values.yaml`, so it isn't advertised as a toggle; CONFIGURATION.md documents it via `frontend.extraEnv`.

## Shared wording with the main docs and the lmnr README (LAM-2712)

Enterprise security reviewers read the main docs, the lmnr README and this repo side by side, so these topics use the SAME sentences in all three (copy them, don't paraphrase): the "Images and licensing" / "Enterprise License" paragraphs (`-ee` images, ELv2, the enterprise feature list including the Laminar Agent (chat with trace, CLI, MCP tools), the 30-day trial that starts on install OR upgrade), the short usage-heartbeat paragraph, and the sign-in provider sentence (Microsoft is written "Microsoft (Entra ID)"; Okta, Keycloak and SCIM are self-hosted only; no SAML). The canonical copies live in the docs repo: `self-hosting/overview.mdx#licensing-and-images` and `self-hosting/configuration.mdx`. Edit all three sources together.

- The full heartbeat contents, and every other outbound connection, live ONLY in the docs page `self-hosting/outbound-connections` (laminar.sh/docs/self-hosting/outbound-connections). Link to it rather than copying the list here; keep it in sync with lmnr's privacy notice.
- The Okta SCIM guide (provisioning settings, `laminar:<env>:<workspace>:<role>` group naming, role mapping) lives in the docs page `self-hosting/okta-scim`; CONFIGURATION.md keeps only the `AUTH_OKTA_SCIM_TOKEN` value and a link.
- License keys are verified offline; "Keys are verified offline, so no connection to Laminar is needed for the license check" in CONFIGURATION.md is correct. The docs' outbound page deliberately doesn't list a license check.
- The Laminar Agent in Slack doesn't work on a brokered self-hosted instance (Slack delivers the official app's events to Laminar Cloud, and the instance has no `SLACK_SIGNING_SECRET`), so the shared licensing paragraph lists the agent's CLI and MCP surfaces only.
- Keep review notes (open questions, disagreements between policy and code) out of this public repo's PR descriptions and CLAUDE.md; they go in the Linear issue.
- Air-gapped installs: the only allowed wording is "Air-gapped deployments supported on request." Don't document a procedure.

## Object storage (Quickwit + ClickHouse)

The chart configures both Quickwit and ClickHouse on GCS through GCS's S3 interoperability layer using HMAC keys, so the auth model is identical across the two services. Configuration is parallel but not identical:

- **ClickHouse** has no native GCS backend, so HMAC-via-S3 is the only option. Typed `clickhouse.s3.accessKeyId` / `accessKeyIdFrom` rendered into `storage_config.xml`. The `useEnvironmentCredentials: true` path does not work on GKE because the GKE metadata server returns OAuth2 tokens, which GCS's S3 API does not accept.
- **Quickwit 0.8.2 *does* have a native GCS backend** (the `quickwit/quickwit:v0.8.2` image is built with `release-feature-set`, which enables `quickwit-storage/gcs`), and the v0.8 binary's reqsign-based credential loader will pick up GKE Workload Identity tokens out of the box. We deliberately don't expose that path in the chart today — keeping Quickwit on the same HMAC-via-S3-API model as ClickHouse means operators configure one set of credentials, not two. If a customer asks for the native `gs://` + Workload Identity path, see git log around LAM-1618 for the implementation that was reverted; bringing it back is mechanical.
- **Quickwit auth shape**: no typed credential fields; HMAC keys come in as `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` env vars via `quickwit.extraEnv` (chart-wide) or `quickwit.<component>.extraEnv` (per-pod). The configmap exposes `s3.flavor` and `s3.endpoint` for non-AWS stores; when either is left empty the chart auto-fills based on `global.cloudProvider` (`gcp` → `flavor: "gcs"` + `endpoint: "https://storage.googleapis.com"`; `aws` → emits nothing, AWS SDK defaults apply). Explicit values always win, so MinIO/R2/etc. still work.

When adding new Quickwit storage knobs, render them into `quickwit-configmap.yaml` only. The configmap is mounted at `/quickwit/node.yaml` via `subPath`, which the kubelet does not live-update; every Quickwit workload template carries `checksum/config` in its pod annotations so a `helm upgrade` that edits the configmap forces a rolling restart.

## Frontend base path (sub-path serving)

`frontend.subPath.enabled` lets self-hosters serve Laminar under the fixed `/lmnr` sub-path of an existing domain (e.g. `app.company.com/lmnr`) instead of a dedicated hostname (LAM-1749, for OpenHands' bundled deployment). The prefix is **baked into the frontend image at build time** (Next.js `basePath` inlines it into the standalone bundle's asset URLs — it can't be flipped purely at runtime), so the chart ships a separate `frontend-ee-basepath` image built with `/lmnr`. The bool drives BOTH the image selection (`lmnr.frontend.imageName` helper forces `frontend-ee-basepath` when enabled, overriding `images.frontend.name`) AND the ingress path (`lmnr.frontend.subPath` helper returns `/lmnr`), so they can't disagree — this replaced the earlier free-form `frontend.basePath` string, which let operators point the ingress at a prefix the image wasn't built with. The prefix is intentionally NOT configurable: `/lmnr` is the only published image build. `frontend.ingress.path` defaults to the helper's `/lmnr` (or `/` when disabled); override only when the upstream proxy rewrites the prefix. Operators must also set `nextPublicUrl` to include the prefix. Default is `subPath.enabled: false` (root-served, regular `frontend-ee` image, byte-identical to before). The OSS `frontend-ee-basepath` image target is built in `lmnr-private` CI, not here.

## Per-component knobs

For services with multiple workloads (Quickwit, ClickHouse), expose `extraEnv` both at the parent level and at each component. The parent-level value covers the common case (cloud-wide credentials); the per-component value is for overrides like indexer-only tuning. Use `concat` in the helper so duplicates fall through Kubernetes' "later wins" semantics on the env array.

## Postgres schema

`global.postgresSchema` (default `"public"`) is dispatched as `POSTGRES_SCHEMA` into all three app pods (app-server, app-server-consumer, frontend) so they share one `search_path` — it MUST be a single global, never per-pod, since the services would silently diverge otherwise. `POSTGRES_CREATE_SCHEMA` (`frontend.env.postgresCreateSchema`) is frontend-only because only the frontend runs migrations / `CREATE SCHEMA` on boot. A `public` value (any case) is the default schema: never created, migrations stay in the standard `drizzle` tracker. Documented under "Postgres Schema" in CONFIGURATION.md.

## Frontend graceful shutdown

`frontend.preStopSleepSeconds` (default 20) renders a `preStop` `sleep` on the frontend container and `frontend.terminationGracePeriodSeconds` (default 60) sets the pod's grace period (LAM-2327). Next.js closes its listener immediately on SIGTERM, while ALB/NEG target deregistration lags by seconds, so without the sleep every rollout 502s. The grace period includes the sleep, so the template `fail`s at render time unless `terminationGracePeriodSeconds > preStopSleepSeconds`. `sleep` comes from the Alpine base of both `frontend-ee` and `frontend-ee-basepath`; if the image base ever changes to distroless, switch to the native `preStop.sleep` action.

## RabbitMQ Streams

`rabbitmq.streams` (default off) moves span ingest + Quickwit indexing from quorum queues to super streams. Every `RABBITMQ_STREAM_*` env var comes from ONE helper, `lmnr.rabbitmq.streams.env`, rendered into both app-server and app-server-consumer (consumer adds reader tuning): the app requires producer and consumer to agree on topology and on whether a stream has a reader, because an unread stream is silently deleted by retention. Never set a stream var on only one deployment. `RABBITMQ_STREAM_SPANS_INDEXER_ENABLED` is rendered as `indexerEnabled` AND `lmnr.quickwit.enabled`: the app-server gates the indexer reader on `QUICKWIT_ENABLED` (default true, which the chart never sets), not on the Quickwit URLs, so with Quickwit off the consumer would otherwise read an indexer stream no pod declares, failing and reconnecting every second. Partitions/retention/replication are creation-only on the broker, so changing them after first enable is a no-op (partitions must never change at all). Two values are derived when left empty: `maxLengthBytes` = half of `rabbitmq.persistence.size` split over 2 streams × partitions (validated against `size − diskFreeLimit` when explicit), and `reader.channelMaxBytes` = consumer `limits.memory / 32` clamped to [16Mi, 128Mi]. `reader.clientChannelCapacity` must always be rendered: the forked stream client defaults to 10000 records per buffer and OOMs the consumer. Its default is coupled to `partitions`: a single default consumer owns every partition, so the worst case is `2 × (partitions + 1) × clientChannelCapacity` records (each a whole export batch). `partitions: 32` (Laminar Cloud's value, set high because it can never grow) pairs with `clientChannelCapacity: 8` (~530 records); change one default, re-check the other. `stream.advertised_host` is appended per pod by the RabbitMQ init container (`$(hostname).<headless>.<ns>.svc`); the default advertised host is the short pod name, which app pods can't resolve. Do not "fix" this by changing `RABBITMQ_NODENAME`: the node name keys the mnesia data dir, so changing it orphans existing queue data. Disabled renders must stay byte-identical to a chart without the feature. `lmnr.bytes` parses quantities; YAML numbers arrive as float64, so it must not `toString` them.
