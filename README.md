# Laminar Helm Chart

Deploy Laminar on Kubernetes with a single command.

## What's Included

- **Frontend** - Web application with ALB ingress
- **App Server** - Backend API with NLB for gRPC/HTTP
- **PostgreSQL** - Database for metadata (StatefulSet with persistence)
- **ClickHouse** - Primary database for user data (StatefulSet with persistence)
- **Redis** - Cache and session store
- **RabbitMQ** - Message queue (StatefulSet with persistence)
- **Quickwit** - Full-text search engine

## Quick Start

First, add the Laminar Helm repository:

```bash
helm repo add laminar https://lmnr-ai.github.io/lmnr-helm
helm repo update
```

Then clone this repository to get the `laminar.yaml` values file, which you'll edit and pass to the chart:

```bash
git clone https://github.com/lmnr-ai/lmnr-helm.git
cd lmnr-helm
```

Then, follow the steps below to install Laminar.

```bash
# 1. Edit laminar.yaml — replace ALL placeholder values (e.g. <region>, <bucket-name>)
#    with your actual cloud provider, credentials, S3 buckets, and availability zones.
#    See "Minimal Configuration" below for details.

# 2. Install
helm upgrade -i laminar laminar/laminar -f laminar.yaml

# 3. Get ALB URL (wait 1-2 minutes for provisioning)
ALB_URL=$(kubectl get ingress laminar-frontend-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

# 4. Configure frontend URLs
helm upgrade -i laminar laminar/laminar -f laminar.yaml \
  --set frontend.env.nextauthUrl="http://$ALB_URL" \
  --set global.nextPublicUrl="http://$ALB_URL"

# 5. Get the LMNR_BASE_URL (to send traces to)
LMNR_BASE_URL=$(kubectl get svc laminar-app-server-load-balancer -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') && echo $LMNR_BASE_URL

# 6. Initialize the SDK with your self-hosted base URL
#    TypeScript: Laminar.initialize({ baseUrl: "http://$LMNR_BASE_URL" })
#    Python:     Laminar.initialize(base_url="http://$LMNR_BASE_URL")
```

See [QUICKSTART.md](./QUICKSTART.md) for detailed installation steps.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         External Traffic                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│    ┌──────────────┐                    ┌──────────────┐         │
│    │   AWS ALB    │                    │   AWS NLB    │         │
│    │  (HTTP/S)    │                    │ (gRPC/HTTP)  │         │
│    └──────┬───────┘                    └──────┬───────┘         │
│           │                                   │                 │
│           ▼                                   ▼                 │
│    ┌──────────────┐                    ┌──────────────┐         │
│    │   Frontend   │───────────────────▶│  App Server  │         │
│    │   (Next.js)  │                    │   (Rust)     │         │
│    └──────┬───────┘                    └──────┬───────┘         │
│           │                                   │                 │
├───────────┼───────────────────────────────────┼─────────────────┤
│           │           Internal Services       │                 │
│           │                                   │                 │
│    ┌──────┴───────────────────────────────────┴──────┐          │
│    │                                                 │          │
│    ▼                  ▼                ▼             ▼          │
│ ┌──────┐        ┌──────────┐      ┌──────────┐  ┌──────────┐    │
│ │Redis │        │PostgreSQL│      │ClickHouse│  │ RabbitMQ │    │
│ └──────┘        └──────────┘      └──────────┘  └──────────┘    │
│                                                                 │
│                        ┌──────────┐                             │
│                        │ Quickwit │                             │
│                        └──────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- Kubernetes cluster (EKS or GKE recommended)
- Helm >=3.x
- **AWS**: [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) and [EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- **GCP**: Built-in GCE Ingress controller and GCE Persistent Disk CSI Driver

> **Note on Namespaces:** By default, all resources are created in the `default` namespace. Advanced users who prefer a custom namespace (e.g., `laminar`) should add `--namespace laminar --create-namespace` to `helm` commands and `-n laminar` to `kubectl` commands.

## Configuration

### Configuration Files

- **`laminar.yaml`** - Your custom configuration (edit this)
- **`values.yaml`** - Base defaults (don't edit, use for reference)

Helm merges both files, with `laminar.yaml` taking precedence.

### Minimal Configuration

Edit `laminar.yaml` and replace **all** placeholder values (`<region>`, `<bucket-name>`, etc.) with your actual values:

1. **Cloud Provider**: Set `global.cloudProvider` to `aws` or `gcp`
2. **Cloud credentials and S3 buckets** for trace storage
3. **Required secrets**: `NEXTAUTH_SECRET`, `AEAD_SECRET_KEY`, `POSTGRES_PASSWORD`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_RO_PASSWORD`, `RABBITMQ_DEFAULT_PASS`, `RABBITMQ_ERLANG_COOKIE`. Generate each with `openssl rand -hex 32`. The chart has no defaults for them and won't install until they're set. See [Required Secrets](CONFIGURATION.md#required-secrets).
4. **ClickHouse S3 bucket** endpoint and region — replace `<bucket-name>` and `<region>` with real values
5. **Quickwit S3 bucket** — replace `your-bucket-name` and `<region>` with real values
6. **Availability zones** (required for AWS EBS volumes)
7. **Frontend URLs** (can be set after initial deployment)

> **Important:** Angle-bracket placeholders like `<region>` will produce invalid XML in the ClickHouse config and cause CrashLoopBackOff errors if left unchanged.

```yaml
secrets:
  data:
    AWS_ACCESS_KEY_ID: "your-key"
    AWS_SECRET_ACCESS_KEY: "your-secret"
    # Required: generate each with `openssl rand -hex 32`
    NEXTAUTH_SECRET: ""
    AEAD_SECRET_KEY: ""
    POSTGRES_PASSWORD: ""
    CLICKHOUSE_PASSWORD: ""
    CLICKHOUSE_RO_USER: "ch_ro_user" # dedicated read-only user for user-written SQL
    CLICKHOUSE_RO_PASSWORD: ""
    RABBITMQ_DEFAULT_PASS: ""
    RABBITMQ_ERLANG_COOKIE: ""

clickhouse:
  s3:
    endpoint: "https://your-bucket.s3.us-east-1.amazonaws.com/"
    region: "us-east-1"

quickwit:
  s3:
    defaultIndexRootUri: "s3://your-bucket/indexes"
    region: "us-east-1"

storage:
  storageClass:
    zones:
      - "us-east-1b" # Required for AWS EBS, can be empty for GCP
```

### Production Configuration

For production deployments, additionally configure:

1. **Sign-in providers** for logging in to the UI platform. Self-hosted Laminar supports sign-in with GitHub, Google, Microsoft (Entra ID), Okta, and Keycloak (OIDC), and Okta SCIM provisioning. See [OAuth setup](./CONFIGURATION.md#oauth-setup) and [Okta SSO and SCIM](https://laminar.sh/docs/self-hosting/okta-scim).
2. **Secure passwords** for PostgreSQL, ClickHouse, and RabbitMQ (in secrets.data)
3. **External secret management** (AWS Secrets Manager, HashiCorp Vault, or `extraEnv` with `secretKeyRef` for pre-existing K8s Secrets)
4. **HTTPS / TLS** — via cert-manager (automatic Let's Encrypt), AWS ACM, or a pre-existing certificate imported as a Kubernetes secret
5. **Custom domain** with external-dns or manual DNS
6. **GCS storage for ClickHouse** on GCP — requires HMAC credentials (not environment credentials)

See [CONFIGURATION.md](./CONFIGURATION.md) for complete configuration reference.

### Images and licensing

Docker Compose runs the open-source images (`frontend` and `app-server` on `ghcr.io/lmnr-ai`), which are licensed under Apache 2.0 and don't include the enterprise features. The Helm chart deploys the Enterprise Edition images (`frontend-ee`, `app-server-ee`, `frontend-ee-basepath`, and `pii-redactor-ee` on `ghcr.io/lmnr-ai`) by default. They are licensed under the [Laminar Enterprise License (Elastic License 2.0)](https://laminar.sh/policies/ee-license).

The enterprise features are Signals, signal event clusters, alerts, the Slack integration, and the Laminar Agent (chat with trace, the agent on the CLI, and the `ask_agent` and `get_trace_context` MCP tools). On the Enterprise Edition images, they run for a 30-day trial. The trial starts the first time you install, or upgrade to, a release that includes licensing. After the trial, they need a license key. The Slack integration needs a license key from the start. Tracing, search, dashboards, evaluations, and the other open-source features keep working without a key, and no data is deleted.

To get a license key or a longer trial, contact **founders@lmnr.ai**. Add the key in the UI (**Settings → License**, workspace owners), or set it in `secrets.data`, which takes precedence:

```yaml
secrets:
  data:
    LMNR_LICENSE_KEY: "lmnr_lic_..."
```

See [Enterprise License](./CONFIGURATION.md#enterprise-license) for details.

### Outbound connections and usage telemetry

Self-hosted Laminar sends a usage heartbeat to Laminar every 6 hours. It contains row counts, which features are on, the license status, and up to 20 email domains of the instance's users (for example `example.com`, not full addresses). It contains no trace content, and no IP address is stored. To turn it off, set `LAMINAR_TELEMETRY_DISABLED=true` on the frontend (see [Usage Telemetry](./CONFIGURATION.md#usage-telemetry)).

For every connection a self-hosted deployment makes outside your infrastructure, what it is for, and how to turn it off, see [Outbound connections](https://laminar.sh/docs/self-hosting/outbound-connections).

## Common Operations

### Check Status

```bash
kubectl get pods
kubectl get svc
kubectl get ingress

```

### View Logs

```bash
kubectl logs -l app=laminar-frontend -f
kubectl logs -l app=laminar-app-server -f
```

### Access Databases

```bash
# PostgreSQL
kubectl exec -it laminar-postgres-0 -- psql -U lmnr -d lmnr

# ClickHouse
kubectl exec -it laminar-clickhouse-0 -- clickhouse-client
```

### Upgrade

```bash
helm upgrade -i laminar ./charts/laminar -f laminar.yaml
```

Upgrading from `<= 0.1.11` to `>= 0.1.12` requires deleting the RabbitMQ and Quickwit StatefulSets with `--cascade=orphan` first — see [CONFIGURATION.md — Upgrading the Chart](./CONFIGURATION.md#upgrading-the-chart).

### Uninstall

```bash
helm uninstall laminar

# To also delete persistent data:
kubectl delete pvc -l app=laminar-postgres
kubectl delete pvc -l app=laminar-clickhouse
kubectl delete pvc -l app=laminar-rabbitmq
```

## Documentation

- [QUICKSTART.md](./QUICKSTART.md) - Quickstart tutorial
- [NETWORKING.md](./NETWORKING.md) - Networking architecture, TLS, DNS, and ingress setup
- [CONFIGURATION.md](./CONFIGURATION.md) - All configuration options
- [DEPENDENCIES.md](./DEPENDENCIES.md) - How service startup order works
- [examples/](./examples/) - Example configurations
- [examples/networking/](./examples/networking/) - Traefik, cert-manager, and external-dns configurations
