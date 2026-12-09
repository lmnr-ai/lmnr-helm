# Configuration Reference

This guide covers advanced configuration options for the Laminar Helm chart.

> **Note on Namespaces:** All examples in this guide assume the default namespace. If using a custom namespace, add `--namespace <your-namespace>` to `helm` commands and `-n <your-namespace>` to `kubectl` commands.

## Table of Contents

- [Cloud Provider](#cloud-provider)
- [Container Images](#container-images)
- [Secrets Management](#secrets-management)
- [Required Secrets](#required-secrets)
- [Postgres Schema](#postgres-schema)
- [SQL Access to Postgres Entities](#sql-access-to-postgres-entities)
- [Frontend URL (NEXT_PUBLIC_URL)](#frontend-url-next_public_url)
- [MCP OAuth sign-in (MCP_RESOURCE_URL)](#mcp-oauth-sign-in-mcp_resource_url)
- [Extra Environment Variables](#extra-environment-variables)
- [Extra Volumes and Volume Mounts](#extra-volumes-and-volume-mounts)
- [OAuth setup](#oauth-setup)
- [Enterprise License](#enterprise-license)
- [Slack Integration](#slack-integration)
- [Usage Telemetry](#usage-telemetry)
- [LLM Provider](#llm-provider)
- [Ingress and DNS](#ingress-and-dns)
- [Storage Configuration](#storage-configuration)
- [ClickHouse S3 Storage](#clickhouse-s3-storage)
- [Quickwit Storage Backend](#quickwit-storage-backend)
- [PII Redaction](#pii-redaction)
- [Node Placement](#node-placement)
- [Resource Limits](#resource-limits)
- [Frontend Graceful Shutdown](#frontend-graceful-shutdown)
- [Upgrading the Chart](#upgrading-the-chart)

## Cloud Provider

This chart supports multiple cloud providers. This setting determines the default Ingress class, storage provisioners, and platform-specific annotations.

Set the provider in your `laminar.yaml`:

```yaml
global:
  # Supported values: "aws" (default), "gcp"
  cloudProvider: "gcp"
```

### Supported Providers

- **AWS**: Uses AWS Load Balancer Controller (`alb` Ingress class) and EBS CSI Driver.
- **GCP**: Uses GCE Ingress (`gce` Ingress class) and GCE Persistent Disk CSI Driver.

## Container Images

The two Laminar images — frontend and app-server (used by both `app-server` and `app-server-consumer`) — are pulled from `ghcr.io/lmnr-ai`:

```yaml
# values.yaml (defaults)
images:
  repository: "ghcr.io/lmnr-ai"
  pullPolicy: Always
  frontend:
    name: "frontend-ee"
    tag: "latest"
  appServer:
    name: "app-server-ee"
    tag: "latest"
```

`ghcr.io/lmnr-ai/*-ee` images are public — `helm install` pulls them on its own and most users never need to think about this section.

### Pinning a specific tag

`tag: "latest"` is convenient but means a `kubectl rollout restart` will pick up whatever was pushed most recently. For production, pin a specific version in your `laminar.yaml`:

```yaml
images:
  frontend:
    tag: "0.1.628"
  appServer:
    tag: "0.1.628"
```

Available tags are listed under the [Packages tab on GitHub](https://github.com/orgs/lmnr-ai/packages). The frontend and app server are released together — keep their tags in sync.

Chart `0.2.0+` requires an app-server tag of `0.1.628` or newer (the query-engine was folded into the app-server image). The chart hard-fails at render time if you pin an older semver tag. See [CHANGELOG.md](CHANGELOG.md).

When pinning to a tag that does not change content, you can also drop `pullPolicy: Always` to avoid an extra registry round-trip on every pod start:

```yaml
images:
  pullPolicy: IfNotPresent
```

### Pulling images manually

If your nodes have no outbound internet access, or you want to mirror images into your own registry, pull them ahead of time:

```bash
docker pull ghcr.io/lmnr-ai/frontend-ee:latest
docker pull ghcr.io/lmnr-ai/app-server-ee:latest
```

Replace `latest` with the tag you intend to deploy. To use a private mirror, retag and push each image, then point the chart at it:

```bash
# Example: mirror to your own registry
docker tag ghcr.io/lmnr-ai/frontend-ee:0.1.546 my-registry.example.com/laminar/frontend-ee:0.1.628
docker push my-registry.example.com/laminar/frontend-ee:0.1.628
# Repeat for app-server-ee
```

```yaml
# laminar.yaml
images:
  repository: "my-registry.example.com/laminar"
  pullPolicy: IfNotPresent
  frontend:
    tag: "0.1.546"
  appServer:
    tag: "0.1.628"
```

If the mirror requires authentication, the pods need an `imagePullSecrets` entry on the ServiceAccount they run as. The chart does not template this today — create a `docker-registry` secret and patch the default ServiceAccount manually:

```bash
kubectl create secret docker-registry my-registry-creds \
  --docker-server=my-registry.example.com \
  --docker-username=<user> \
  --docker-password=<pass>

kubectl patch serviceaccount default \
  -p '{"imagePullSecrets":[{"name":"my-registry-creds"}]}'
```

## Secrets Management

The chart supports three secret backends:

1. **Kubernetes Secrets** (default) - Secrets in values file
2. **AWS Secrets Manager** - For EKS with IRSA
3. **HashiCorp Vault** - For on-premises or multi-cloud

### Kubernetes Secrets (Default)

All secrets are provided in `secrets.data` in your `laminar.yaml` file:

```yaml
secrets:
  enabled: true
  data:
    # ...the required secrets, see Required Secrets below
    AWS_ACCESS_KEY_ID: "your-aws-access-key-id"
    AWS_SECRET_ACCESS_KEY: "your-secret-access-key"
    AWS_REGION: "us-east-1"
    # ... other secrets

global:
  nextPublicUrl: "https://localhost:3000"

frontend:
  env:
    nextauthUrl: "https://localhost:3000"
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

After updating secrets, restart dependent deployments

```bash
kubectl rollout restart deployment laminar-frontend
```

### AWS Secrets Manager

Fetch secrets from AWS Secrets Manager using the Secrets Store CSI Driver.

**Prerequisites:**

1. Install Secrets Store CSI Driver:

   ```bash
    helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
    helm upgrade --install -n kube-system --set syncSecret.enabled=true --set enableSecretRotation=true csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver
    # it is important to include syncSecret.enabled=true so that csi-secrets-store will be able to get secrets from aws secret manager
    # enableSecretRotation=true will make sure that new secrets will be pull from AWS secret manager if updated
    helm repo add aws-secrets-manager https://aws.github.io/secrets-store-csi-driver-provider-aws
    helm install -n kube-system secrets-provider-aws aws-secrets-manager/secrets-store-csi-driver-provider-aws
   ```

2. Create policy to read secrets. Name it LaminarSecretsPolicy:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "secretsmanager:GetSecretValue",
            "Resource": "*" # to read all secrets
        }
    ]
}
```

2. Install AWS provider:

   ```bash
   kubectl apply -f https://raw.githubusercontent.com/aws/secrets-store-csi-driver-provider-aws/main/deployment/aws-provider-installer.yaml
   ```

3. Create IRSA:

   ```bash
   eksctl create iamserviceaccount \
     --name lmnr-secrets-sa \
     --namespace default \
     --cluster your-cluster-name \
     --attach-policy-arn arn:aws:iam::ACCOUNT:policy/LaminarSecretsPolicy \
     --approve
   ```

4. Create AWS secret (JSON format):
   ```bash
   aws secretsmanager create-secret \
     --name production/lmnr-secrets \
     --secret-string '{"NEXTAUTH_SECRET":"value","POSTGRES_PASSWORD":"value"}' \
     --region us-east-1
   ```

**Configuration in `laminar.yaml`:**

```yaml
secrets:
  awsSecretsManager:
    enabled: true
    region: "us-east-1"
    serviceAccount:
      create: false # Using eksctl-created SA
      name: "lmnr-secrets-sa"
    clusterName: "production" # Secret name: production/lmnr-secrets
    secretKeys:
      - NEXTAUTH_SECRET
      - POSTGRES_PASSWORD
      - AUTH_GITHUB_ID
      - AUTH_GITHUB_SECRET

  # Placeholders for AWS-managed secrets
  data:
    NEXTAUTH_SECRET: ""
    POSTGRES_PASSWORD: ""
    AUTH_GITHUB_ID: ""
    AUTH_GITHUB_SECRET: ""
    # Non-sensitive configs (actual values)
    AWS_REGION: "us-east-1"
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

### HashiCorp Vault

**Prerequisites:**

1. Install Secrets Store CSI Driver (same as AWS)
2. Configure Vault Kubernetes auth:
   ```bash
   vault auth enable kubernetes
   vault write auth/kubernetes/role/lmnr-app \
     bound_service_account_names=lmnr-vault-sa \
     bound_service_account_namespaces=default \
     policies=lmnr-app-policy \
     ttl=24h
   ```

**Configuration in `laminar.yaml`:**

```yaml
secrets:
  vault:
    enabled: true
    address: "http://vault:8200"
    authPath: "auth/kubernetes"
    role: "lmnr-app"
    serviceAccount:
      create: true
      name: "lmnr-vault-sa"
    kvVersion: "v2"
    secretPath: "secret/data/lmnr"
    secretKeys:
      - NEXTAUTH_SECRET
      - POSTGRES_PASSWORD
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

### Mixed Sources

You can use multiple backends in your `laminar.yaml`:

```yaml
secrets:
  # Auth tokens from AWS
  awsSecretsManager:
    enabled: true
    secretKeys: [AUTH_GITHUB_ID, AUTH_GITHUB_SECRET]

  # Database passwords from Vault
  vault:
    enabled: true
    secretKeys: [POSTGRES_PASSWORD, CLICKHOUSE_PASSWORD]

  # Other configs from K8s
  data:
    AWS_REGION: "us-east-1"
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

## Required Secrets

The chart ships no default passwords or keys. Set these in `secrets.data`, or source them from AWS Secrets Manager / Vault via `secretKeys`, or the install stops with `missing required secrets: ...`:

| Key | Required when | Used for |
|-----|---------------|----------|
| `NEXTAUTH_SECRET` | `frontend.enabled` (default) | Signs sign-in sessions and workspace invitation links |
| `AEAD_SECRET_KEY` | Always | Encrypts stored credentials: LLM provider keys, a license key saved in Settings, Slack tokens. Must be 64 hex characters |
| `POSTGRES_PASSWORD` | `postgres.enabled` (default) | Bundled Postgres |
| `CLICKHOUSE_PASSWORD` | `clickhouse.enabled` (default) | Bundled ClickHouse |
| `CLICKHOUSE_RO_PASSWORD` | `appServer.enabled` (default) | The [read-only ClickHouse user](#read-only-clickhouse-user) that runs user-written SQL |
| `RABBITMQ_DEFAULT_PASS` | `rabbitmq.enabled` (default) | Bundled RabbitMQ |
| `RABBITMQ_ERLANG_COOKIE` | `rabbitmq.enabled` (default) | RabbitMQ node and CLI authentication |
| `QUICKWIT_DATABASE_URL` | Quickwit enabled | Quickwit's metastore in Postgres: `postgres://<POSTGRES_USER>:<POSTGRES_PASSWORD>@laminar-postgres-service:5432/postgres` |

Generate the passwords and keys, and paste the output under `secrets.data`:

```bash
for k in NEXTAUTH_SECRET AEAD_SECRET_KEY POSTGRES_PASSWORD CLICKHOUSE_PASSWORD CLICKHOUSE_RO_PASSWORD RABBITMQ_DEFAULT_PASS RABBITMQ_ERLANG_COOKIE; do
  echo "    $k: \"$(openssl rand -hex 32)\""
done
```

This gives `CLICKHOUSE_RO_PASSWORD` its own value, which is right with `CLICKHOUSE_RO_USER: "ch_ro_user"` as in `laminar.yaml`. If you keep the chart's default `CLICKHOUSE_RO_USER: "default"` instead, set it to the same value as `CLICKHOUSE_PASSWORD`; see [Read-only ClickHouse user](#read-only-clickhouse-user).

Keep these values somewhere durable. Postgres and RabbitMQ keep the password they first started with, and data encrypted with `AEAD_SECRET_KEY` can only be read with that key, so treat them as permanent once the install runs.

The chart still builds `DATABASE_URL`, `RABBITMQ_URL` and `SLACK_ENCRYPTION_KEY` for you, as before.

### Read-only ClickHouse user

The SQL editor and the SQL API run the SQL your users write as `CLICKHOUSE_RO_USER`, not as the main `CLICKHOUSE_USER`. With a dedicated user, the frontend restricts it on every boot: `SELECT` on the `default` database only, no table functions that reach outside ClickHouse (`s3`, `url`, `postgresql`, …), and no access to the `pg` database that mirrors Postgres.

- **New installs from `laminar.yaml`** use `CLICKHOUSE_RO_USER: "ch_ro_user"` with its own `CLICKHOUSE_RO_PASSWORD`. The bundled ClickHouse creates the user on its first start, from an init script the chart mounts. The script runs only on an empty data volume, and never stops ClickHouse from starting:
  - If the user already exists (created earlier, or defined in a `users.d` config file), it is left exactly as it is. Its password must match `CLICKHOUSE_RO_PASSWORD`.
  - If your policies block creating users, the script logs the error and ClickHouse starts normally. Create the user yourself, or set `CLICKHOUSE_RO_USER` to a user that already exists.
  - With an external ClickHouse (`clickhouse.enabled: false`), the chart never creates or changes users.
- **The chart default, `CLICKHOUSE_RO_USER: "default"`**, is the main ClickHouse user. It's what installs created before 0.4.0 use, and upgrades keep it. User-written SQL then runs with the main user's privileges, checked only by the app's query validator, and `CLICKHOUSE_RO_PASSWORD` must equal `CLICKHOUSE_PASSWORD`.

To switch an existing install to a dedicated user, create it, then point the chart at it. Generate the new password with `openssl rand -hex 32`:

```bash
kubectl exec laminar-clickhouse-0 -- sh -c 'clickhouse-client --password "$CLICKHOUSE_PASSWORD" \
  --param_pw="<new password>" \
  -q "CREATE USER IF NOT EXISTS ch_ro_user IDENTIFIED WITH sha256_password BY {pw:String}"'
```

Set `CLICKHOUSE_RO_USER: "ch_ro_user"` and `CLICKHOUSE_RO_PASSWORD: "<new password>"`, upgrade, then restart the frontend first, so it grants the user its privileges, and the app server after it:

```bash
kubectl rollout restart deployment laminar-frontend && kubectl rollout status deployment laminar-frontend
kubectl rollout restart deployment laminar-app-server laminar-app-server-consumer
```

ClickHouse never changes an existing user's password from the chart. To change `ch_ro_user`'s password later, run the same command with `ALTER USER ch_ro_user IDENTIFIED WITH sha256_password BY {pw:String}`, set the new value, upgrade, and restart the app server.

### Upgrades and GitOps

On `helm upgrade`, a required key you haven't set keeps the value already in the release's `laminar-app-secrets` Secret, so existing installs upgrade without changes. A value you set always wins.

Terraform's `helm_release` (Helm provider 2.x and 3.x) upgrades with cluster access, so it needs no change either.

Tools that render the chart without reading the cluster can't see that Secret, and fail with the error above:

- Argo CD.
- `helm template`.
- `helm upgrade --dry-run=client` (`--dry-run=server` works).
- Terraform Helm provider 3.x with `experiments = { manifest = true }`, whose plan renders offline.

For those, set the keys explicitly, **to the values the install already uses, never new ones**. Read them with:

```bash
kubectl get secret laminar-app-secrets -o json | jq '.data
  | with_entries(select(.key | IN("NEXTAUTH_SECRET", "AEAD_SECRET_KEY", "POSTGRES_PASSWORD",
      "CLICKHOUSE_PASSWORD", "CLICKHOUSE_RO_USER", "CLICKHOUSE_RO_PASSWORD", "RABBITMQ_DEFAULT_PASS",
      "RABBITMQ_ERLANG_COOKIE", "QUICKWIT_DATABASE_URL")))
  | map_values(@base64d)'
```

The same applies when reinstalling after `helm uninstall` with the volumes kept: the Secret is gone, but the databases still expect their original passwords.

### Installs created before 0.4.0

Chart versions before 0.4.0 shipped default values for these secrets that were the same for every install. If yours never overrode them, it still runs on them: upgrading keeps them, so nothing breaks, but we recommend replacing them.

Pods read secrets only when they start, and changing the Secret doesn't restart them, so each step below ends with the restarts it needs. Replace one secret at a time. The commands use the default user names (`lmnr`, `admin`); adjust them if you changed `POSTGRES_USER` or `RABBITMQ_DEFAULT_USER`.

- **`POSTGRES_PASSWORD`**: change it in Postgres first, then set the new value (and the password inside `QUICKWIT_DATABASE_URL`, if you use Quickwit), upgrade, and restart the app and Quickwit. `DATABASE_URL` follows automatically:

  ```bash
  kubectl exec laminar-postgres-0 -- psql -U lmnr -d lmnr -c "ALTER USER lmnr PASSWORD '<new>'"
  helm upgrade laminar ./charts/laminar -f laminar.yaml
  kubectl rollout restart deployment laminar-frontend laminar-app-server laminar-app-server-consumer
  # If Quickwit is enabled:
  kubectl rollout restart deployment laminar-quickwit-metastore laminar-quickwit-control-plane laminar-quickwit-janitor
  kubectl rollout restart statefulset laminar-quickwit-indexer laminar-quickwit-searcher
  ```

- **`RABBITMQ_DEFAULT_PASS`**: the same order, since RabbitMQ stores its users on its volume:

  ```bash
  kubectl exec laminar-rabbitmq-0 -- rabbitmqctl change_password admin '<new>'
  helm upgrade laminar ./charts/laminar -f laminar.yaml
  kubectl rollout restart deployment laminar-app-server laminar-app-server-consumer laminar-frontend
  ```

- **`CLICKHOUSE_PASSWORD`**: ClickHouse reads it from the environment on every start, so set the new value, upgrade, and restart ClickHouse and the app. While `CLICKHOUSE_RO_USER` is the same user, set `CLICKHOUSE_RO_PASSWORD` to the new value too.

  ```bash
  helm upgrade laminar ./charts/laminar -f laminar.yaml
  kubectl rollout restart statefulset laminar-clickhouse
  kubectl rollout restart deployment laminar-frontend laminar-app-server laminar-app-server-consumer
  ```

- **`RABBITMQ_ERLANG_COOKIE`**: set the new value, upgrade, and run `kubectl rollout restart statefulset laminar-rabbitmq`.

- **`NEXTAUTH_SECRET`**: set the new value, upgrade, and run `kubectl rollout restart deployment laminar-frontend`. Everyone is signed out, the CLI included, and pending invitation links stop working. Better Auth encrypts its JWT signing keys with this secret, so once the rollout finishes, delete them; new ones are created on first use:

  ```bash
  kubectl exec laminar-postgres-0 -- psql -U lmnr -d lmnr -c "DELETE FROM jwks"
  ```

  With a non-default [Postgres schema](#postgres-schema), use `<schema>.jwks`.

- **`AEAD_SECRET_KEY`**: changing it makes everything encrypted with it unreadable. Saved LLM provider keys, a license key saved in Settings, and Slack connections (`SLACK_ENCRYPTION_KEY` defaults to this key) have to be entered again.

These installs also run user-written SQL as the main ClickHouse user. [Read-only ClickHouse user](#read-only-clickhouse-user) shows how to move it to a dedicated one.

## Postgres Schema

By default Laminar puts all of its tables in the `public` schema. If you need Laminar to share a Postgres database with another service, point it at a dedicated schema with `global.postgresSchema`:

```yaml
global:
  postgresSchema: "laminar"
```

This single value is dispatched to all three application pods (`app-server`, `app-server-consumer`, and `frontend`) as the `POSTGRES_SCHEMA` env var, so every pod resolves the same `search_path`. All three services must agree on the schema — set it only via `global.postgresSchema`, never per-pod.

On first boot the frontend runs `CREATE SCHEMA IF NOT EXISTS` for a non-`public` schema and tracks its migrations inside it. If the schema is pre-provisioned or the DB role lacks `CREATE` privileges, disable that step:

```yaml
frontend:
  env:
    postgresCreateSchema: "false"
```

Notes:

- A `public` value (any case) is treated as the default schema: it is never created and migrations stay in the standard `drizzle` tracker schema, so existing deployments are untouched.
- `postgresCreateSchema` only has an effect for a non-`public` schema.
- Changing the schema of an already-populated database does not move existing tables; set it before the first deploy.

## SQL Access to Postgres Entities

Some data that SQL queries and custom dashboards read lives in Postgres, not ClickHouse: evaluation, dataset and signal names, `evaluation_datapoints.group_id`, and dashboards. ClickHouse reads it live from Postgres through a dedicated read-only role. Without that role, those queries fail with:

```
pg entities are not available on this deployment: ClickHouse cannot read them from Postgres.
```

To enable it, set credentials for the role:

```yaml
secrets:
  data:
    CLICKHOUSE_POSTGRES_USER: "clickhouse_ro"
    CLICKHOUSE_POSTGRES_PASSWORD: "<strong password>"   # e.g. openssl rand -hex 24
```

On boot, the frontend creates the role, grants it `SELECT` on only the columns it needs, and points ClickHouse at it. The host defaults to the bundled Postgres (`laminar-postgres-service`). With an external Postgres, set it to the host the **ClickHouse pod** reaches it at:

```yaml
frontend:
  env:
    clickhousePostgresHost: "mydb.abc123.us-east-1.rds.amazonaws.com"
    clickhousePostgresPort: "5432"
```

The database and schema default to the ones the app already uses (`DATABASE_URL` and `global.postgresSchema`).

Notes:

- Use a dedicated role. The frontend refuses `POSTGRES_USER` (the app's own role) or any superuser / `CREATEROLE` / `BYPASSRLS` role, logs a warning, and leaves the feature off.
- The app's Postgres role needs `CREATEROLE` to create the role. If it doesn't have it (common on managed Postgres with a restricted app user), have a DBA pre-create it with `CREATE ROLE clickhouse_ro LOGIN PASSWORD '...'`; the frontend then grants the permissions on boot.
- ClickHouse must be able to reach Postgres over the network (security groups, NetworkPolicies).
- The role gets a `statement_timeout` of 15s and a connection limit of 10, so user SQL cannot overload the primary.
- Changing a value in `secrets.data` does not restart pods on its own. After `helm upgrade`, run `kubectl rollout restart deployment/laminar-frontend`. When it worked, the frontend logs show `✓ ClickHouse Postgres read-only role granted`.
- With AWS Secrets Manager or Vault, store the two keys there and list them in `secretKeys` instead.

## Frontend URL (NEXT_PUBLIC_URL)

`global.nextPublicUrl` sets the public URL of your Laminar frontend. It is dispatched to all three application pods (`app-server`, `app-server-consumer`, and `frontend`) as `NEXT_PUBLIC_URL`:

- **Frontend** — used by Next.js for constructing absolute URLs.
- **App Server / App Server Consumer** — used when crafting frontend URLs in alert and signal notifications, and for authenticating `lmnr-cli` requests.

```yaml
global:
  nextPublicUrl: "https://app.yourdomain.com"
```

All three pods must agree on this value — set it only via `global.nextPublicUrl`. If you need to override it for one pod in an unusual setup, use the per-pod override (e.g. `frontend.env.nextPublicUrl`, `appServer.env.nextPublicUrl`), but this is rarely needed.

> When serving under a sub-path, the URL must include the prefix: `"https://app.yourdomain.com/lmnr"`. See [Serving under a sub-path](#serving-under-a-sub-path-reverse-proxy).

## MCP OAuth sign-in (MCP_RESOURCE_URL)

Laminar's MCP server lives on the app-server at `/v1/mcp`. By default MCP clients connect with a project API key. Set `global.mcpResourceUrl` to also let users **sign in with OAuth** from clients such as Claude Code or Cursor, with no API key to copy:

```yaml
global:
  mcpResourceUrl: "https://api.yourdomain.com/v1/mcp"
```

- It is dispatched as `MCP_RESOURCE_URL` to the `app-server` and the `frontend`. The frontend issues access tokens for this URL, and the app-server only accepts tokens issued for it, so both must get the same value. Set it only here.
- Use the exact public URL users add to their MCP client: the app-server's ingress host plus `/v1/mcp`, with no trailing slash.
- The app-server's nginx forwards `/.well-known/oauth-protected-resource` and `/.well-known/oauth-protected-resource/v1/mcp`, the discovery document MCP clients fetch to find the sign-in page. Your own proxies in front of the app-server must forward it too.
- Leave it empty to keep MCP on project API keys only. The OAuth discovery routes then return 404.

## Extra Environment Variables

The `extraEnv` field lets you inject additional environment variables into any of the main deployments (`frontend`, `appServer`, `appServerConsumer`). It accepts a list of standard [Kubernetes env var definitions](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.28/#envvar-v1-core), supporting:

- **Plain values** via `value:`
- **Kubernetes Secret references** via `valueFrom.secretKeyRef`
- **ConfigMap references** via `valueFrom.configMapKeyRef`
- **Pod field references** via `valueFrom.fieldRef`

This is especially useful when you manage secrets externally (e.g., via sealed-secrets, external-secrets-operator, or a Keycloak operator) and need to reference pre-existing Kubernetes Secrets.

`extraEnv` entries take precedence over values injected by `envFrom` (i.e., over `secrets.data`), so they can be used to selectively override individual keys without changing the chart's secrets configuration.

### Example: Reference an existing Kubernetes Secret

```yaml
frontend:
  extraEnv:
    - name: AUTH_KEYCLOAK_ID
      valueFrom:
        secretKeyRef:
          name: keycloak-realm
          key: client-id
    - name: AUTH_KEYCLOAK_SECRET
      valueFrom:
        secretKeyRef:
          name: keycloak-realm
          key: client-secret
    - name: AUTH_KEYCLOAK_ISSUER
      value: "https://keycloak.example.com/realms/my-realm"
```

### Example: Add custom env vars to the app server

```yaml
appServer:
  extraEnv:
    - name: MY_CUSTOM_VAR
      value: "some-value"
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: my-db-credentials
          key: password
```

See also: [`examples/secrets/extra-env.yaml`](./examples/secrets/extra-env.yaml)

## Extra Volumes and Volume Mounts

The `extraVolumes` and `extraVolumeMounts` fields let you attach additional volumes to a workload's pod and mount them into its main container. They mirror [`extraEnv`](#extra-environment-variables) and are available on `frontend`, `appServer`, `appServerConsumer`, and `piiRedactor`.

- `extraVolumes` accepts a list of standard [Kubernetes volume definitions](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.28/#volume-v1-core) and is added to the pod's `volumes`.
- `extraVolumeMounts` accepts a list of standard [Kubernetes volumeMount definitions](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.28/#volumemount-v1-core) and is added to the main container's `volumeMounts`.

Both lists are **appended** to the volumes and mounts the chart already manages (e.g. the `app-server` nginx config) - they never replace chart-managed entries.

A common use is mounting a ConfigMap or Secret, such as a private CA bundle the workload's TLS stack should trust, and pointing the relevant runtime at the mounted path via `extraEnv`:

```yaml
frontend:
  extraVolumes:
    - name: ca-bundle
      configMap:
        name: my-ca-bundle
  extraVolumeMounts:
    - name: ca-bundle
      mountPath: /etc/ssl/custom
      readOnly: true
  extraEnv:
    # The frontend runs on Node.js, which reads NODE_EXTRA_CA_CERTS.
    - name: NODE_EXTRA_CA_CERTS
      value: /etc/ssl/custom/ca-bundle.crt
```

## OAuth setup

Laminar supports OAuth authentication with GitHub, Google, Azure AD, Okta and Keycloak, plus Okta SCIM provisioning for group-managed workspaces. Configure by adding provider credentials to your `laminar.yaml`.

### GitHub OAuth

Create an OAuth App at https://github.com/settings/developers with callback URL: `https://app.yourdomain.com/api/auth/callback/github`

Copy the **Client ID** and **Client Secret** to your `laminar.yaml`:

```yaml
secrets:
  data:
    AUTH_GITHUB_ID: "your-github-client-id"
    AUTH_GITHUB_SECRET: "your-github-client-secret"
```

### Google OAuth

Create an OAuth Client at https://console.cloud.google.com/apis/credentials with redirect URI: `https://app.yourdomain.com/api/auth/callback/google`

Copy the **Client ID** and **Client Secret** to your `laminar.yaml`:

```yaml
secrets:
  data:
    AUTH_GOOGLE_ID: "your-google-client-id"
    AUTH_GOOGLE_SECRET: "your-google-client-secret"
```

### Azure AD OAuth

Create an App Registration at https://portal.azure.com with redirect URI: `https://app.yourdomain.com/api/auth/callback/azure-ad`

Copy the **Application (client) ID**, **Client Secret**, and **Directory (tenant) ID** to your `laminar.yaml`:

```yaml
secrets:
  data:
    AUTH_AZURE_AD_CLIENT_ID: "your-azure-client-id"
    AUTH_AZURE_AD_CLIENT_SECRET: "your-azure-client-secret"
    AUTH_AZURE_AD_TENANT_ID: "your-azure-tenant-id"
```

### Okta OIDC Auth

In the Okta Admin Console, create an app integration (**OIDC - OpenID Connect**, **Web Application**) with:

- **Sign-in redirect URI**: `https://app.yourdomain.com/api/auth/callback/okta` (include the sub-path if you [serve Laminar under one](#serving-under-a-sub-path-reverse-proxy))
- **Grant type**: Authorization Code

Copy the **Client ID**, **Client Secret** and the **issuer** to your `laminar.yaml`. The issuer is your Okta org URL (`https://your-org.okta.com`) or a custom authorization server (`https://your-org.okta.com/oauth2/default`). Use the full `https://` URL.

```yaml
secrets:
  data:
    AUTH_OKTA_CLIENT_ID: "your-okta-client-id"
    AUTH_OKTA_CLIENT_SECRET: "your-okta-client-secret"
    AUTH_OKTA_ISSUER: "https://your-org.okta.com/oauth2/default"
```

Without SCIM (below), any user Okta authenticates can sign in. An existing Laminar user with the same email is linked to their Okta login. New users go through the normal onboarding and are added to workspaces by invitation.

### Okta SCIM provisioning (group-managed workspaces)

With SCIM, Okta controls who can sign in and which workspaces they belong to. Setting `AUTH_OKTA_SCIM_TOKEN` turns it on for the whole deployment:

- Only users that Okta has provisioned through SCIM, and that are still active, can sign in with Okta. Unassigning or deactivating a user in Okta removes their workspace memberships and sessions.
- Okta groups decide workspace membership and role (see the naming below). A workspace that a group names but that doesn't exist yet is created with a `default` project when its first member is provisioned.
- Membership is read-only in Laminar: invitations, role changes, removing members, ownership transfer, and creating, renaming or deleting workspaces are disabled. Groups never grant `owner`, so SCIM-managed workspaces have no owner.
- A signed-in user whose groups grant no workspace sees a "no workspace access" page instead of onboarding.

SCIM is configured on top of the OIDC setup above and needs a frontend image that includes Okta SCIM support ([lmnr-ai/lmnr#2656](https://github.com/lmnr-ai/lmnr/pull/2656)).

**1. Generate a bearer token** and add it to `laminar.yaml`. Okta sends it on every SCIM request; it must not contain whitespace.

```bash
openssl rand -hex 32
```

```yaml
secrets:
  data:
    AUTH_OKTA_SCIM_TOKEN: "your-generated-token"
```

**2. Add SCIM provisioning in Okta.** Either enable SCIM on your OIDC app integration, or add a separate app from the Okta catalog (e.g. **SCIM 2.0 Test App (OAuth Bearer Token)**) next to the OIDC app. Under **Provisioning → Integration**:

| Setting | Value |
| --- | --- |
| SCIM connector base URL | `https://app.yourdomain.com/api/auth/scim/v2` (include the sub-path, if any) |
| Unique identifier field for users | `userName` |
| Supported provisioning actions | Push New Users, Push Profile Updates, Push Groups |
| Authentication mode | HTTP Header (Bearer), with the token from step 1 |

The SCIM base URL must be reachable from Okta over HTTPS. Keep the default `externalId` mapping (the Okta user ID). Laminar uses it to match SCIM users to their OIDC sign-ins.

Then, under **Provisioning → To App**, enable **Create Users**, **Update User Attributes** and **Deactivate Users**.

**3. Name your groups** with this pattern:

```
laminar:<env>:<workspace_name>:<role>
```

- `<env>` is any non-empty label for the deployment, e.g. `prod` or `staging`. Laminar does not check it, so push only this deployment's groups (e.g. a Push Groups rule matching `laminar:prod:`), otherwise staging groups would grant access to production.
- `<workspace_name>` is matched case-insensitively against workspace names. It must not contain `:`.
- `<role>` is `member` or `admin`. If a user is in several groups for the same workspace, the highest role wins.
- Groups that don't match the pattern, including `:owner` groups, are ignored.

Example: `laminar:prod:acme:admin` makes members admins of the `acme` workspace.

**4. Assign, then push.** In the SCIM app, assign the users or groups under **Assignments** first so Okta creates the users in Laminar, then push the `laminar:*` groups under **Push Groups**. Okta rejects a pushed group whose members it hasn't provisioned yet ("One or more Group members are invalid").

Users who are not assigned to the SCIM app get "Your Okta account doesn't have access to Laminar" on sign-in.

> **Note:** Renaming a workspace in Okta is not supported: a group with a new name creates a new workspace on the next push. Workspaces created by SCIM are not deleted when their groups are removed.

### Keycloak OIDC Auth

Get your Keycloak **ID** and **Secret** as well as **issuer** (including realm). In `laminar.yaml`

**Option 1: Inline values**

```yaml
secrets:
  data:
    AUTH_KEYCLOAK_ID: "your-keycloak-id"
    AUTH_KEYCLOAK_SECRET: "your-keycloak-secret"
    AUTH_KEYCLOAK_ISSUER: "https://your-keycloak-domain.com/realms/My_Realm"
```

**Option 2: Reference a pre-existing Kubernetes Secret**

If your Keycloak credentials are already stored in a Kubernetes Secret (e.g., created by the Keycloak operator, sealed-secrets, or external-secrets-operator), use `extraEnv` with `secretKeyRef`:

```yaml
frontend:
  extraEnv:
    - name: AUTH_KEYCLOAK_ID
      valueFrom:
        secretKeyRef:
          name: keycloak-realm
          key: client-id
    - name: AUTH_KEYCLOAK_SECRET
      valueFrom:
        secretKeyRef:
          name: keycloak-realm
          key: client-secret
    - name: AUTH_KEYCLOAK_ISSUER
      value: "https://your-keycloak-domain.com/realms/My_Realm"
```

These `extraEnv` entries override any matching keys from `secrets.data`. See [Extra Environment Variables](#extra-environment-variables) for details.

See also: [`examples/secrets/extra-env.yaml`](./examples/secrets/extra-env.yaml)

### Complete Example

Configure one or more OAuth providers in your `laminar.yaml`:

```yaml
secrets:
  enabled: true
  data:
    # ...the required secrets, see Required Secrets
    AWS_ACCESS_KEY_ID: "your-aws-access-key"
    AWS_SECRET_ACCESS_KEY: "your-aws-secret-key"
    AWS_REGION: "us-east-1"

    # OAuth Providers (optional, configure as needed)
    AUTH_GITHUB_ID: "your-github-client-id"
    AUTH_GITHUB_SECRET: "your-github-client-secret"
    AUTH_GOOGLE_ID: "your-google-client-id"
    AUTH_GOOGLE_SECRET: "your-google-client-secret"
    AUTH_AZURE_AD_CLIENT_ID: "your-azure-client-id"
    AUTH_AZURE_AD_CLIENT_SECRET: "your-azure-client-secret"
    AUTH_AZURE_AD_TENANT_ID: "your-azure-tenant-id"
    AUTH_OKTA_CLIENT_ID: "your-okta-client-id"
    AUTH_OKTA_CLIENT_SECRET: "your-okta-client-secret"
    AUTH_OKTA_ISSUER: "https://your-okta-domain.com/oauth2/default"
    # AUTH_OKTA_SCIM_TOKEN: "your-scim-token" # optional, see Okta SCIM provisioning
    AUTH_KEYCLOAK_ID: "your-keycloak-id"
    AUTH_KEYCLOAK_SECRET: "your-keycloak-secret"
    AUTH_KEYCLOAK_ISSUER: "https://your-keycloak-domain.com/realms/My_Realm"

global:
  nextPublicUrl: "https://app.yourdomain.com"

frontend:
  env:
    nextauthUrl: "https://app.yourdomain.com"
```

Install or upgrade:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

**Note:** Ensure callback/redirect URLs match your `nextauthUrl` exactly. Omit provider credentials to disable that provider

## Enterprise License

The chart deploys Laminar's Enterprise Edition images, licensed under the
[Laminar Enterprise License (Elastic License 2.0)](https://laminar.sh/policies/ee-license).
Enterprise features (Signals, signal event clusters, alerts, and Laminar Agent)
run for a **30-day trial**, counted from the first time
the frontend runs its database migrations on an install that has this release
(an upgrade starts the trial too). When the trial ends they pause until a
license key is added; tracing, search, dashboards, evaluations, and every other
open-source feature keep working, and no data is deleted. Pending Signal
backfills resume once a key is added. The [Slack integration](#slack-integration)
needs a license key from the start, trial or not.

Add the key in one of two places:

- **In the UI:** **Settings → License** in any workspace. Only workspace owners
  can add or replace the key, and it applies to the whole instance.
- **In `laminar.yaml`:** takes precedence over a key saved in the UI, and hides
  the UI form.

```yaml
secrets:
  data:
    LMNR_LICENSE_KEY: "lmnr_lic_..."
```

`LMNR_LICENSE_KEY` can also come from AWS Secrets Manager, Vault, or
`extraEnv` like any other secret (see [Secrets Management](#secrets-management));
both the frontend and the app-server read it.

Keys are verified offline, so no connection to Laminar is needed for the license
check. A key carries its expiry date; Settings → License and a banner on every
project page show the trial countdown and upcoming expiry. To get a key, renew,
or extend a trial, contact **founders@lmnr.ai**.

## Slack Integration

Laminar can post notifications and signal alerts to Slack. Self-hosters connect
Slack through Laminar Cloud's **broker**: your instance uses Laminar Cloud's
official Slack app — you do not register a Slack app of your own. Laminar Cloud
runs both legs of the OAuth flow on your behalf; the bot token is returned to
your instance server-to-server and is encrypted at rest. Your instance
authenticates to the broker with an **enterprise license key** issued by Laminar.

Set the broker URL and your license key in `laminar.yaml`:

```yaml
secrets:
  data:
    SLACK_BROKER_URL: "https://laminar.sh"
    LMNR_LICENSE_KEY: "your-enterprise-license-key"
```

`SLACK_BROKER_URL` is Laminar Cloud's frontend origin (`https://laminar.sh`) and
defaults to that value, so you normally only set the license key. It is the same
key described in [Enterprise License](#enterprise-license), and a key saved in
Settings → License works too. When a valid, unexpired key is present, the
"Connect Slack" button in workspace settings uses the brokered flow.

### Token encryption key

Slack bot tokens are encrypted at rest with `SLACK_ENCRYPTION_KEY` (a 64-char
hex string), read by both the frontend and the app-server-consumer. You do not
normally set this: when left empty, the chart defaults it to your
`AEAD_SECRET_KEY` so there is one encryption key to manage. Set
`SLACK_ENCRYPTION_KEY` explicitly in `secrets.data` only if you want Slack tokens
encrypted under a separate key. If `AEAD_SECRET_KEY` (or `SLACK_ENCRYPTION_KEY`)
comes from AWS Secrets Manager or Vault, the auto-default is skipped — provide
`SLACK_ENCRYPTION_KEY` through the same external store.

## Usage Telemetry

The frontend sends Laminar a usage heartbeat every 6 hours, once
per deployment however many replicas run. It contains:

- a random deployment ID, generated on first boot;
- the Laminar version and `ENVIRONMENT`;
- row counts per table and which optional features are enabled;
- the license status (trial, active, or expired) with the trial start and
  install dates;
- up to 20 domains of the instance's user email addresses (for example
  `example.com`, never full addresses).

It never contains trace content or other customer data, and no IP address is
stored. To opt out, set `LAMINAR_TELEMETRY_DISABLED` on the frontend through
`extraEnv`:

```yaml
frontend:
  extraEnv:
    - name: LAMINAR_TELEMETRY_DISABLED
      value: "true"
```

## LLM Provider

All AI features (chat-with-trace, SQL-with-AI, signals) share one unified set
of environment variables:

- `LLM_PROVIDER` — one of `gemini` (default), `openai`, `bedrock`. Set via
  `frontend.env.llmProvider`, `appServer.env.llmProvider`, and
  `appServerConsumer.env.llmProvider`. All three default to `gemini`.
- `LLM_API_KEY` — key for `gemini` or `openai`. Set via `secrets.data`.
- `LLM_BASE_URL` — optional, for OpenAI-compatible gateways (LiteLLM,
  OpenRouter, vLLM) or custom Gemini endpoints. Set via `*.env.llmBaseUrl`.
- `LLM_DEFAULT_HEADERS_JSON` — optional JSON object of default HTTP headers
  to send with LLM provider requests. Set non-sensitive values via
  `*.env.llmDefaultHeaders`; for sensitive header values, set
  `LLM_DEFAULT_HEADERS_JSON` through `*.extraEnv` and a Kubernetes Secret.
- `LLM_MODEL_SMALL` / `LLM_MODEL_MEDIUM` / `LLM_MODEL_LARGE` — optional
  per-tier model overrides. Per-provider defaults apply when unset. For
  Bedrock, these values are Inference Profile IDs.
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION` — used by
  `bedrock` instead of `LLM_API_KEY`. Set via `secrets.data`.

`signalsEnabled` and `agentChatEnabled` on the frontend default to `"true"`;
AI features in the frontend are active as soon as `LLM_API_KEY` (or AWS
credentials for Bedrock) is populated.

### Gemini (default)

Gemini is the default provider — just supply the key:

```yaml
secrets:
  data:
    LLM_API_KEY: "your-gemini-key"
```

### OpenAI (or OpenAI-compatible gateway)

```yaml
frontend:
  env:
    llmProvider: "openai"
    # Optional: OpenAI-compatible gateway (LiteLLM, OpenRouter, vLLM)
    # llmBaseUrl: "http://my-gateway:4000"
    # Optional: default non-sensitive HTTP headers for provider requests
    # llmDefaultHeaders:
    #   x-skip-generative-ai-check: "true"

appServer:
  env:
    llmProvider: "openai"
    # Optional: default non-sensitive HTTP headers for provider requests
    # llmDefaultHeaders:
    #   x-skip-generative-ai-check: "true"

appServerConsumer:
  env:
    llmProvider: "openai"
    # Optional: default non-sensitive HTTP headers for provider requests
    # llmDefaultHeaders:
    #   x-skip-generative-ai-check: "true"

secrets:
  data:
    LLM_API_KEY: "your-openai-or-gateway-key"
```

For sensitive header values, store the full JSON object in a Kubernetes Secret
and inject it with `extraEnv` instead of putting the values in `laminar.yaml`:

```yaml
appServerConsumer:
  extraEnv:
    - name: LLM_DEFAULT_HEADERS_JSON
      valueFrom:
        secretKeyRef:
          name: llm-default-headers
          key: headers-json
```

### AWS Bedrock

Bedrock uses AWS credentials from `secrets.data` instead of `LLM_API_KEY`.

```yaml
frontend:
  env:
    llmProvider: "bedrock"

appServer:
  env:
    llmProvider: "bedrock"

appServerConsumer:
  env:
    llmProvider: "bedrock"

secrets:
  data:
    AWS_ACCESS_KEY_ID: "your-aws-access-key-id"
    AWS_SECRET_ACCESS_KEY: "your-secret-access-key"
    AWS_REGION: "us-east-1" # or another aws region
```

### Model overrides (optional)

Per-provider defaults apply when unset. Override per size tier to pin specific
models (for Bedrock, values are Inference Profile IDs):

```yaml
appServerConsumer:
  env:
    llmModelSmall: "gemini-3-flash-preview"
    llmModelMedium: "gemini-3-flash-preview"
    llmModelLarge: "gemini-3-pro-preview"
```

### Disabling signals

Signals are enabled by default in the frontend. To disable:

```yaml
frontend:
  env:
    signalsEnabled: "false"
```

### Disabling chat-with-trace

The chat-with-trace feature is enabled by default in the frontend. To disable:

```yaml
frontend:
  env:
    agentChatEnabled: "false"
```

## Ingress and DNS

> For a full explanation of Laminar's network architecture — how the frontend and app server are exposed, when to use an ingress controller vs a LoadBalancer Service, and how TLS works on each provider — see [NETWORKING.md](./NETWORKING.md) and [examples/networking/](./examples/networking/).

### Custom Domain with External-DNS

Add to your `laminar.yaml`:

```yaml
global:
  nextPublicUrl: "https://app.yourdomain.com"

frontend:
  ingress:
    hostname: "app.yourdomain.com"
    externalDns:
      enabled: true
  env:
    nextauthUrl: "https://app.yourdomain.com"
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

### HTTPS with ACM Certificate

**AWS example**

Add to your `laminar.yaml`:

```yaml
global:
  nextPublicUrl: "https://app.yourdomain.com"

frontend:
  ingress:
    hostname: "app.yourdomain.com"
    annotations:
      alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
      alb.ingress.kubernetes.io/certificate-arn: "arn:aws:acm:region:account:certificate/xxx"
      alb.ingress.kubernetes.io/ssl-redirect: "443"
  env:
    nextauthUrl: "https://app.yourdomain.com"
```

Install with:

```bash
helm upgrade -i laminar . -f laminar.yaml
```

### Manual DNS

Set hostname but manage DNS yourself in your `laminar.yaml`:

```yaml
frontend:
  ingress:
    hostname: "app.yourdomain.com"
    externalDns:
      enabled: false
```

After deployment, create a CNAME record pointing to the ALB:

**For AWS:**

```bash
kubectl get ingress laminar-frontend-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

**For GCP:**

```bash
kubectl get ingress laminar-frontend-ingress -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

### HTTPS with cert-manager (automatic certificates)

cert-manager automatically provisions and renews free Let's Encrypt certificates. This works on any provider with an ingress controller (Traefik, nginx, etc.).

**1. Install cert-manager:**

```bash
helm repo add jetstack https://charts.jetstack.io && helm repo update
helm upgrade -i cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true
```

**2. Create a ClusterIssuer** (apply with `kubectl apply -f`):

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com # replace with your email
    privateKeySecretRef:
      name: letsencrypt-account-key
    solvers:
      - http01:
          ingress:
            ingressClassName: traefik # match your ingress controller
```

> The hostname must be publicly DNS-resolvable before deploying, so Let's Encrypt can complete the HTTP-01 challenge.

**3. Add to your `laminar.yaml`:**

```yaml
global:
  cloudProvider: "gcp"
  nextPublicUrl: "https://app.yourdomain.com"

frontend:
  ingress:
    hostname: "app.yourdomain.com"
    className: "traefik"
    tls:
      enabled: true
      clusterIssuer: "letsencrypt"
      secretName: "laminar-frontend-tls"
  env:
    nextauthUrl: "https://app.yourdomain.com"
```

> **Note:** When `frontend.ingress.hostname` is set on GCP, the frontend Service automatically uses `ClusterIP` instead of `LoadBalancer` — the Ingress handles external exposure.

### HTTPS with a pre-existing certificate

If you already have a certificate (from a paid CA, ACM export, or wildcard cert), import it as a Kubernetes TLS secret. Concatenate the certificate body and CA bundle into a full chain first:

```bash
cat cert.pem ca-bundle.pem > fullchain.pem

kubectl create secret tls laminar-frontend-tls \
  --cert=fullchain.pem --key=private-key.pem

kubectl create secret tls laminar-app-server-tls \
  --cert=fullchain.pem --key=private-key.pem
```

Then reference it in `laminar.yaml` without a `clusterIssuer`:

```yaml
frontend:
  ingress:
    hostname: "app.yourdomain.com"
    className: "traefik"
    tls:
      enabled: true
      secretName: "laminar-frontend-tls"
      clusterIssuer: "" # leave empty — cert-manager not needed
```

### App Server Ingress (GCP and other providers)

> **AWS users:** You most likely do **not** need this. The `appServer.loadBalancer` (NLB) already exposes the app server externally on port 443. See [HTTPS with ACM Certificate](#https-with-acm-certificate) for the AWS setup. Use this only if you explicitly prefer an ALB over NLB, or for gRPC-free HTTP-only setups.

For GCP, add an Ingress for the app server alongside the frontend. This is useful when you need to ingest traces from external services (e.g. runtime pods in other clusters).

Add to your `laminar.yaml`:

```yaml
appServer:
  ingress:
    hostname: "api.yourdomain.com"
    className: "traefik" # your ingress controller class
    externalDns:
      enabled: true # optional: requires external-dns
    tls:
      enabled: true
      clusterIssuer: "letsencrypt"
      secretName: "laminar-app-server-tls"
```

> **Note:** gRPC traffic (port 8443) is not handled by the Ingress. On AWS, the NLB (`appServer.loadBalancer`) handles gRPC regardless of whether you also use the Ingress.

### Serving under a sub-path (reverse proxy)

If you already terminate a domain for another app and want to expose Laminar under a sub-path of it (e.g. `https://app.yourdomain.com/lmnr`) instead of giving Laminar its own hostname, enable sub-path serving.

The sub-path is **baked into the frontend image at build time** — it cannot be flipped purely at runtime, because Next.js inlines the prefix into the bundle's asset URLs. The chart ships a dedicated `frontend-ee-basepath` image built with `/lmnr`. Set `frontend.subPath.enabled: true` and the chart selects that image and scopes the ingress for you:

```yaml
global:
  # The public URL MUST include the sub-path.
  nextPublicUrl: "https://app.yourdomain.com/lmnr"

frontend:
  subPath:
    enabled: true # serves under /lmnr; auto-selects frontend-ee-basepath
  ingress:
    hostname: "app.yourdomain.com"
    # ingress.path defaults to "/lmnr"; override only if your proxy
    # rewrites the prefix before forwarding.
```

Notes:

- The sub-path is fixed to `/lmnr` — that's the prefix the published `frontend-ee-basepath` image is built with, and it can't be changed from the chart (the prefix lives in the image, not in config). `frontend.subPath.enabled` selects that image and scopes the ingress in one switch, so the two can't disagree.
- The ingress `path` automatically follows `frontend.subPath.enabled`, so the proxy forwards `/lmnr` (and everything under it) to the frontend service. Override `frontend.ingress.path` only if your reverse proxy strips or rewrites the prefix before it reaches this cluster's ingress.
- Leave `frontend.subPath.enabled: false` (the default) for the default root-served deployment on the `frontend-ee` image.

## Storage Configuration

### Default Storage Class

By default, the chart creates a cluster-wide storage class with provider-specific defaults and configurable availability zones. The full configuration is in `values.yaml` and can be overridden:

```yaml
storage:
  storageClass:
    enabled: true
    name: "ebs-sc"
    type: "gp3" # EBS volume type
    reclaimPolicy: "Retain" # Keep volumes after deletion
    volumeBindingMode: "WaitForFirstConsumer"
    zones:
      - "us-east-1b" # Single AZ deployment
```

If your cluster does not permit chart users to create cluster-scoped `StorageClass` resources, disable creation:

```yaml
storage:
  storageClass:
    enabled: false
```

Persistence remains enabled for each service. When a service's `persistence.storageClass` is empty, the chart omits `storageClassName` from its PVC template and Kubernetes selects a default StorageClass already installed in the cluster. If the cluster has no default StorageClass, set `persistence.storageClass` explicitly for every persistent service or the PVCs will remain pending.

An explicit per-service StorageClass always takes precedence, regardless of `storage.storageClass.enabled`.

**Multi-AZ Configuration:**

For high availability across multiple zones in your `laminar.yaml`:

```yaml
storage:
  storageClass:
    zones:
      - "us-east-1a"
      - "us-east-1b"
      - "us-east-1c"
```

**Important:** Ensure your Kubernetes nodes are running in the zones you specify. Pods with persistent volumes can only be scheduled on nodes in the same zone as their volume.

### Per-Service Storage Classes

Each service can use a different storage class. Add to your `laminar.yaml`:

```yaml
postgres:
  persistence:
    storageClass: "io2" # High IOPS for database
    size: "100Gi"

clickhouse:
  persistence:
    storageClass: "gp3"
    size: "50Gi"

rabbitmq:
  persistence:
    storageClass: "gp3"
    size: "10Gi"
```

### EBS Volume Types

- **gp3** - General Purpose SSD (recommended, cost-effective)
- **gp2** - General Purpose SSD (legacy)
- **io1/io2** - Provisioned IOPS SSD (high performance)
- **st1** - Throughput Optimized HDD (big data)
- **sc1** - Cold HDD (infrequent access)

### Creating Custom Storage Classes

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: io2-sc
provisioner: ebs.csi.aws.com
parameters:
  type: io2
  iopsPerGB: "50"
  encrypted: "true"
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowedTopologies:
  - matchLabelExpressions:
      - key: topology.ebs.csi.aws.com/zone
        values:
          - us-east-1a
          - us-east-1b
```

## ClickHouse S3 Storage

Store ClickHouse data in S3 for cost efficiency and scalability. The `laminar.yaml` template includes this by default:

```yaml
clickhouse:
  persistence:
    enabled: false # Disable local storage (optional)

  s3:
    enabled: true
    endpoint: "https://my-bucket.s3.us-east-1.amazonaws.com/"
    region: "us-east-1"
    useEnvironmentCredentials: true # Use IAM role
    cache:
      enabled: true
      maxSize: "50Gi"
```

**Required IAM permissions:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

**Verify S3 storage:**

```bash
kubectl exec laminar-clickhouse-0 -- clickhouse-client --query "SELECT * FROM system.disks"
kubectl exec laminar-clickhouse-0 -- clickhouse-client --query "SELECT * FROM system.storage_policies"
```

### ClickHouse on GCS (GCP)

GCS supports an S3-compatible API but requires **HMAC credentials** — `useEnvironmentCredentials` does not work because the GKE metadata server returns OAuth2 tokens, which GCS's S3 API does not accept.

**1. Create a service account and generate HMAC keys:**

```bash
gcloud iam service-accounts create clickhouse-gcs --project=YOUR_PROJECT

gcloud storage buckets add-iam-policy-binding \
  gs:://YOUR_BUCKET_NAME \
  --member=serviceAccount:clickhouse-gcs@YOUR_PROJECT.iam.gserviceaccount.com \
  --role=roles/storage.objectAdmin

gcloud storage hmac create clickhouse-gcs@YOUR_PROJECT.iam.gserviceaccount.com \
  --project=YOUR_PROJECT
# Note the Access ID and Secret printed — you'll need them below
```

**2a. Inline credentials in `laminar.yaml` (simple, but credentials in values):**

```yaml
clickhouse:
  s3:
    enabled: true
    endpoint: "https://storage.googleapis.com/YOUR_BUCKET_NAME/"
    region: "" # not needed for GCS
    accessKeyId: "GOOG1E..." # HMAC Access ID from above
    secretAccessKey: "..." # HMAC Secret from above
    useEnvironmentCredentials: false
    cache:
      enabled: true
      maxSize: "10Gi"
```

**2b. Load credentials from a Kubernetes Secret (recommended):**

Create the secret once:

```bash
kubectl create secret generic clickhouse-gcs-credentials \
  --from-literal=access-key-id=GOOG1E... \
  --from-literal=secret-access-key=...
```

Then reference it in `laminar.yaml`:

```yaml
clickhouse:
  s3:
    enabled: true
    endpoint: "https://storage.googleapis.com/YOUR_BUCKET_NAME/"
    region: ""
    accessKeyIdFrom: "GCS_HMAC_KEY" # env var name to read the key from
    secretAccessKeyFrom: "GCS_HMAC_SECRET" # env var name to read the secret from
    useEnvironmentCredentials: false
    cache:
      enabled: true
      maxSize: "10Gi"
  extraEnv:
    - name: GCS_HMAC_KEY
      valueFrom:
        secretKeyRef:
          name: clickhouse-gcs-credentials
          key: access-key-id
    - name: GCS_HMAC_SECRET
      valueFrom:
        secretKeyRef:
          name: clickhouse-gcs-credentials
          key: secret-access-key
```

## Quickwit Storage Backend

Quickwit holds Laminar's full-text search index for spans. The chart treats `quickwit.s3.defaultIndexRootUri` as the master switch for the Quickwit stack: leave it empty and the Quickwit workloads are skipped, the `QUICKWIT_*_URL` env vars are dropped from the app pods, and search degrades gracefully (the rest of the platform is unaffected). Set it to a bucket you own to enable Quickwit. The same Quickwit deployment runs against any S3-compatible object store via `quickwit.s3.flavor` and `quickwit.s3.endpoint`.

### Default (AWS S3)

```yaml
quickwit:
  s3:
    defaultIndexRootUri: "s3://my-bucket/indexes"
    region: "us-east-1"
```

On EKS, credentials come from the node's IAM instance role via the AWS metadata service — no extra env vars needed.

### Quickwit on GCS (GKE)

Quickwit does not have a native GCP credential path. Use GCS's S3 interoperability layer with **HMAC keys**, fed in as `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.

This section assumes you've already followed [ClickHouse on GCS](#clickhouse-on-gcs-gcp) and have a `clickhouse-gcs` service account with HMAC keys. The chart is designed for one HMAC key pair to back both ClickHouse and Quickwit — you do **not** need a second SA or a second HMAC key.

**1. Grant the existing service account access to the Quickwit bucket:**

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://YOUR_QUICKWIT_BUCKET \
  --member=serviceAccount:clickhouse-gcs@YOUR_PROJECT.iam.gserviceaccount.com \
  --role=roles/storage.objectAdmin
```

`objectAdmin` is required — Quickwit deletes objects during split merges and garbage collection, so read-only or create-only roles will fail mid-indexing with `AccessDenied`.

**2. Make sure the HMAC credentials are in a Kubernetes secret.** If you followed step 2b of the ClickHouse section, reuse `clickhouse-gcs-credentials` — the snippet in step 3 below assumes that name. Otherwise, create a Quickwit-specific secret with the same HMAC key pair:

```bash
kubectl create secret generic quickwit-gcs-credentials \
  --from-literal=access-key-id=GOOG1... \
  --from-literal=secret-access-key=...
```

…and use `quickwit-gcs-credentials` as the `secretKeyRef.name` in step 3.

**3. Configure `laminar.yaml`:**

```yaml
quickwit:
  s3:
    defaultIndexRootUri: "s3://my-quickwit-bucket/indexes"
    region: "us-central1"
  extraEnv:
    - name: AWS_ACCESS_KEY_ID
      valueFrom:
        secretKeyRef:
          name: clickhouse-gcs-credentials
          key: access-key-id # HMAC Access ID
    - name: AWS_SECRET_ACCESS_KEY
      valueFrom:
        secretKeyRef:
          name: clickhouse-gcs-credentials
          key: secret-access-key # HMAC Secret
```

When `global.cloudProvider: gcp`, the chart auto-fills `quickwit.s3.flavor: "gcs"` and `quickwit.s3.endpoint: "https://storage.googleapis.com"` for you — that's the important bit, since Quickwit's `gcs` flavor disables multi-object delete and multipart upload (which GCS's S3 interop layer doesn't fully support). Set either knob explicitly only when you want to override the default, e.g. pointing at MinIO or a custom S3-compatible endpoint.

`quickwit.extraEnv` is propagated to all five Quickwit components (control-plane, indexer, janitor, metastore, searcher). For overrides that should only apply to one component, use the per-component knob — e.g. `quickwit.indexer.extraEnv` — which is appended after `quickwit.extraEnv`.

A complete example also lives in [`examples/quickwit-gcs-storage.yaml`](./examples/quickwit-gcs-storage.yaml).

See [Quickwit's storage configuration reference](https://quickwit.io/docs/configuration/storage-config) for the full list of supported flavors.

## PII Redaction

The PII redactor is an optional CPU-only gRPC service that strips personally identifiable information from spans before they are persisted. It is **disabled by default**. The detection model is baked into the image, so the service has no database or secret dependencies.

When enabled, the chart injects `PII_REDACTOR_URL` into both the `app-server` and `app-server-consumer` pods, which activates redaction (the consumer is where redaction actually runs during span processing).

Enable it in your `laminar.yaml`:

```yaml
piiRedactor:
  enabled: true
```

### Pinning to a dedicated node

PII detection is CPU-intensive ONNX inference, so you will typically want to run it on a dedicated compute-optimized machine. Use the standard `nodeSelector` / `affinity` / `tolerations` knobs (same pattern as every other service) to attach it to a specific node:

```yaml
piiRedactor:
  enabled: true
  nodeSelector:
    node.kubernetes.io/instance-type: c8i.2xlarge
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "pii-redactor"
      effect: "NoSchedule"
```

Or pin to an eksctl node group via affinity:

```yaml
piiRedactor:
  enabled: true
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: alpha.eksctl.io/nodegroup-name
                operator: In
                values:
                  - pii-redactor
```

### Tuning

Sizing and runtime behavior are configurable. The `env` values map to the service's `PII_*` environment variables; commented entries fall back to the service's own defaults:

```yaml
piiRedactor:
  enabled: true
  resources:
    requests:
      cpu: "2"
      memory: "4Gi"
    limits:
      cpu: "8"
      memory: "16Gi"
  env:
    port: 8910
    maxBatchSize: 16
    maxQueueDelayMs: 10
```

## Node Placement

### Node Selectors

Add to your `laminar.yaml` to control pod placement:

```yaml
postgres:
  nodeSelector:
    disktype: ssd
    node-type: database
```

### Node Affinity

Add to your `laminar.yaml`:

```yaml
appServer:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: alpha.eksctl.io/nodegroup-name
                operator: In
                values:
                  - compute-optimized
```

## Resource Limits

Each service can have resource limits configured. Add to your `laminar.yaml`:

```yaml
appServer:
  resources:
    requests:
      cpu: "0.5"
      memory: "1Gi"
    limits:
      cpu: "2"
      memory: "2Gi"

postgres:
  resources:
    requests:
      cpu: "0.5"
      memory: "1Gi"
    limits:
      cpu: "2"
      memory: "4Gi"
```

## Frontend Graceful Shutdown

When a rollout (e.g. `helm upgrade`) replaces a frontend pod, Kubernetes sends it SIGTERM and removes it from the load balancer at the same time. Next.js stops accepting connections as soon as it gets SIGTERM, but the load balancer (AWS ALB or GKE NEG) keeps routing requests to the pod for a few seconds until removal takes effect. Those requests fail with `502 Bad Gateway`.

To close that window, the frontend pod runs a `preStop` sleep before SIGTERM is delivered, so it keeps serving until the load balancer has stopped sending it traffic:

```yaml
frontend:
  # Seconds to keep serving after termination starts. 0 disables the preStop hook.
  preStopSleepSeconds: 20
  # Total shutdown budget, including the sleep. Must be greater than preStopSleepSeconds.
  terminationGracePeriodSeconds: 60
```

The defaults add about 20 seconds per frontend pod to a rollout. If your load balancer takes longer to deregister targets, raise `preStopSleepSeconds` (and `terminationGracePeriodSeconds` with it). The chart fails to render if `terminationGracePeriodSeconds` is not greater than `preStopSleepSeconds`.

## All Configuration Options

- **Base defaults:** See [values.yaml](./values.yaml) for all available options
- **Your overrides:** Edit [laminar.yaml](./laminar.yaml) with your specific settings
- Helm merges both files, with `laminar.yaml` taking precedence

## Examples

See the [examples/](./examples/) directory for complete configuration examples:

- `clickhouse-s3-storage.yaml` - ClickHouse with S3 backend
- `mixed-storage-classes.yaml` - Different storage classes per service
- `multiple-node-groups.yaml` - Deploy to different node groups
- `secrets/` - Secret management examples (AWS, Vault, mixed)

Use examples as additional override files:

```bash
helm upgrade -i laminar . -f laminar.yaml -f examples/mixed-storage-classes.yaml
```

## ClickHouse Logging

By default, ClickHouse logging is **disabled** (`level: none`) to reduce storage overhead and disk I/O. ClickHouse's default logging level is `trace`, which is [extremely verbose](https://clickhouse.com/docs/knowledgebase/why_default_logging_verbose) and can consume significant disk space and affect performance.

### Enabling Logging

To enable logging for debugging or monitoring:

1. Edit `templates/clickhouse-configmap.yaml`
2. Change the logger level from `none` to a desired level:
   ```xml
   <logger>
     <level>warning</level>  <!-- Change from 'none' to 'warning', 'error', or 'information' -->
   </logger>
   ```
3. Apply the changes:
   ```bash
   helm upgrade laminar-dataplane . --namespace laminar --reuse-values
   kubectl rollout restart statefulset laminar-clickhouse -n laminar
   ```

### Available Log Levels

From least to most verbose:

- `none` - Logging disabled (default)
- `fatal` - Only fatal errors
- `critical` - Critical errors
- `error` - All errors
- `warning` - Warnings and errors (recommended for production)
- `notice` - Important notices
- `information` - General informational messages
- `debug` - Debug information
- `trace` - Very detailed tracing (not recommended - extremely verbose)

**Recommendation:** Use `warning` or `error` for production environments. Avoid `trace` and `debug` levels unless actively troubleshooting specific issues.

### System Tables

ClickHouse also logs various operational data to system tables (query logs, metrics, etc.). These are controlled separately from the logger level. If you need these, you can add configurations like:

```xml
<clickhouse>
  <query_log>
    <database>system</database>
    <table>query_log</table>
    <partition_by>toYYYYMM(event_date)</partition_by>
    <ttl>event_date + INTERVAL 48 HOUR</ttl>
    <flush_interval_milliseconds>7500</flush_interval_milliseconds>
  </query_log>
</clickhouse>
```

We recommend setting short rotation periods on all of the tables,
if you enable logging at all.

For more information, see the [ClickHouse logging documentation](https://clickhouse.com/docs/knowledgebase/why_default_logging_verbose).

## Upgrading the Chart

The standard upgrade is:

```bash
helm upgrade -i laminar ./charts/laminar -f laminar.yaml
```

For routine upgrades within a minor (`0.1.x` → `0.1.y`), this is enough — Deployments roll over and StatefulSets restart their pods one at a time.

> **Before a major/minor bump, check [CHANGELOG.md](CHANGELOG.md).** It records breaking changes only — chart versions that require operator action or drop compatibility with older image tags.

### Upgrading from <= 0.1.11 to >= 0.1.12

`0.1.12` rebuilt the RabbitMQ and Quickwit indexer/searcher templates. Two things changed that an in-place `helm upgrade` cannot apply:

- **Quickwit indexer and searcher** gained a conditional `volumeClaimTemplates` block (active when `persistence.enabled: true`). `spec.volumeClaimTemplates` is immutable on a StatefulSet, so even if you leave persistence off, the diff trips Kubernetes' validation when other fields move around it.
- **RabbitMQ and the Quickwit indexer** picked up a `checksum/config` annotation on their pod templates, so a ConfigMap change (`rabbitmq.conf`, Quickwit `node.yaml`) now actually rolls the pods. On its own this is a normal pod-template diff and not a problem, but it lands in the same upgrade as the Quickwit volumeClaimTemplates change.

The upgrade fails with errors like:

```
Forbidden: updates to statefulset spec for fields other than 'replicas',
'ordinals', 'template', 'updateStrategy', 'persistentVolumeClaimRetentionPolicy'
and 'minReadySeconds' are forbidden
```

Delete the affected StatefulSets with `--cascade=orphan` (which keeps the running pods serving traffic) and let `helm upgrade` recreate them with the new spec:

```bash
kubectl delete statefulset laminar-rabbitmq --cascade=orphan
kubectl delete statefulset laminar-quickwit-indexer --cascade=orphan
kubectl delete statefulset laminar-quickwit-searcher --cascade=orphan

helm upgrade -i laminar ./charts/laminar -f laminar.yaml
```

The new StatefulSets adopt the existing pods (matched by labels), then each pod is restarted on its own with the updated template. PVCs are preserved — RabbitMQ keeps its WAL, and the Quickwit nodes keep their local working data. Any data that lives in S3 (Quickwit splits, ClickHouse on S3) is untouched regardless.

> ClickHouse and Postgres StatefulSets did not change in `0.1.12`. Don't delete them unless a future release note says to — losing the StatefulSet on a database with a PVC bound is recoverable, but it's a risk you don't need to take on a routine upgrade.

### Switching the Quickwit indexer/searcher to PVC-backed storage

Setting `quickwit.indexer.persistence.enabled: true` (or the same on `searcher`) on an existing install requires recreating the StatefulSet, because `volumeClaimTemplates` is immutable:

```bash
kubectl delete statefulset laminar-quickwit-indexer --cascade=orphan
helm upgrade -i laminar ./charts/laminar -f laminar.yaml
```

The new pod re-fetches working state from S3 on startup; final splits live in S3 regardless.

### When in doubt

`kubectl describe statefulset <name>` shows the current spec, and `helm get manifest laminar` shows what the chart wants it to be. Diff the two before deciding to delete anything.
