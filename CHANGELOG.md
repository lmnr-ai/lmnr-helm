# Changelog

This changelog lists **breaking changes only** — chart versions that require
operator action beyond a routine `helm upgrade`, or that drop compatibility with
older image tags. Non-breaking changes (new options, fixes, defaults) are not
recorded here; see the git history for the full picture.

## 0.4.0

**Secrets no longer have defaults.** `NEXTAUTH_SECRET`, `AEAD_SECRET_KEY`,
`POSTGRES_PASSWORD`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_RO_PASSWORD`,
`RABBITMQ_DEFAULT_PASS`, `RABBITMQ_ERLANG_COOKIE`, and `QUICKWIT_DATABASE_URL`
(with Quickwit enabled) must be set in `secrets.data` or sourced from AWS
Secrets Manager / Vault. A new install fails with `missing required secrets: ...`
until they are. See [Required Secrets](CONFIGURATION.md#required-secrets).

Existing installs:

- `helm upgrade` and Terraform's `helm_release` need no change. A required key
  you haven't set keeps the value already in the release's
  `laminar-app-secrets` Secret, so the databases and encrypted data keep
  working.
- Argo CD, `helm template`, `helm upgrade --dry-run=client` and Terraform Helm
  provider 3.x with `experiments = { manifest = true }` can't read the cluster
  and fail with that error. Set the keys explicitly, to the values the
  install already uses, never new ones. [Upgrades and GitOps](CONFIGURATION.md#upgrades-and-gitops)
  shows how to read them.
- `SHARED_SECRET_TOKEN` is removed from the defaults; nothing read it.
- ClickHouse restarts once during the upgrade: its pod gains an init script that
  creates a dedicated read-only user on a fresh volume. It never runs on an
  existing volume, so existing installs keep `CLICKHOUSE_RO_USER: "default"`.
  `laminar.yaml` now sets `CLICKHOUSE_RO_USER: "ch_ro_user"` for new installs. See
  [Read-only ClickHouse user](CONFIGURATION.md#read-only-clickhouse-user) to
  move an existing install to it.

If your install was created before 0.4.0 and never set these secrets, it still
runs on the defaults earlier versions shipped.
[Installs created before 0.4.0](CONFIGURATION.md#installs-created-before-040)
describes how to replace them.

## 0.2.0

**Requires app-server image `0.1.628` or newer (or `latest`).**

The standalone query-engine workload has been removed. Its functionality is now
built directly into the app-server image as of tag `0.1.628`. Chart `0.2.0`
no longer deploys the query-engine pod and assumes the app-server provides it.

Action required:

- Ensure `images.appServer.tag` is `0.1.628` or newer, or `latest`. The chart
  hard-fails at render time (`helm install`/`upgrade`/`template`) if it detects
  a pinned semver tag older than `0.1.628`. Non-semver tags (`latest`, branch
  names, digests) are not checked — pinning those is your responsibility.
- No data migration is needed; the query-engine was stateless.
