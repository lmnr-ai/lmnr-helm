# Quick Start Guide

Get Laminar running on your Kubernetes cluster in minutes.

## Prerequisites

- Kubernetes cluster (EKS or GKE recommended)
- Helm 3.x
- **AWS**: [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) and [EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) installed
- **GCP**: GCE Ingress and Persistent Disk CSI Driver (usually pre-installed on GKE)

> **Note on Namespaces:** By default, all resources are created in the `default` namespace. If you prefer using a custom namespace (e.g., `laminar`), add `--namespace laminar --create-namespace` to all `helm` commands and `-n laminar` to all `kubectl` commands in this guide.

## Installation

### Step 1: Customize Configuration

Edit `laminar.yaml` and replace **all** placeholder values with your actual settings:

- Set `global.cloudProvider` to `aws` or `gcp`
- Set your cloud credentials (AWS keys, Gemini API key)
- Set the required secrets in `secrets.data`: `NEXTAUTH_SECRET`, `AEAD_SECRET_KEY`, `POSTGRES_PASSWORD`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_RO_PASSWORD`, `RABBITMQ_DEFAULT_PASS`, `RABBITMQ_ERLANG_COOKIE`. The chart has no defaults for them and won't install until they're set. Generate all seven and paste the output:

  ```bash
  for k in NEXTAUTH_SECRET AEAD_SECRET_KEY POSTGRES_PASSWORD CLICKHOUSE_PASSWORD CLICKHOUSE_RO_PASSWORD RABBITMQ_DEFAULT_PASS RABBITMQ_ERLANG_COOKIE; do
    echo "    $k: \"$(openssl rand -hex 32)\""
  done
  ```

  Keep all of them: the databases keep the password they first started with, and `AEAD_SECRET_KEY` encrypts stored API keys.
- Replace `<bucket-name>` and `<region>` in `clickhouse.s3` with your real S3 bucket and region
- Replace `your-bucket-name` and `<region>` in `quickwit.s3` with your real S3 bucket and region
- Set your availability zone(s) in `storage.storageClass.zones` (required for AWS EBS)

> **Important:** Angle-bracket placeholders like `<region>` will be interpreted as XML tags in the ClickHouse config and cause pods to crash. Make sure every placeholder is replaced with a real value.

### Step 2: Install with Customized Settings

Install Laminar with your customized configuration:

```bash
helm upgrade -i laminar ./charts/laminar -f laminar.yaml
```

### Step 3: Get the Load Balancer URL

Wait for the load balancer to be provisioned (1-2 minutes), then get the URL:

**For AWS:**
```bash
kubectl get ingress laminar-frontend-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

**For GCP (no custom hostname):**
```bash
kubectl get svc laminar-frontend-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

### Step 4: Configure Frontend URLs

Update `laminar.yaml` with the URL/IP or upgrade directly:

**For AWS:**
```bash
URL=$(kubectl get ingress laminar-frontend-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
helm upgrade -i laminar ./charts/laminar -f laminar.yaml \
  --set frontend.env.nextauthUrl="http://$URL" \
  --set global.nextPublicUrl="http://$URL"
```

**For GCP:**
```bash
IP=$(kubectl get svc laminar-frontend-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
helm upgrade -i laminar ./charts/laminar -f laminar.yaml \
  --set frontend.env.nextauthUrl="http://$IP" \
  --set global.nextPublicUrl="http://$IP"
```

### Step 5: Access the Application

Open your browser and navigate to the URL or IP retrieved in Step 4.

### Step 6: Configure the SDK

Get the app-server load balancer URL — this is the `baseUrl` your SDK will send traces to.

**For AWS:**
```bash
LMNR_BASE_URL=$(kubectl get svc laminar-app-server-load-balancer -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')\
    && echo "http://$LMNR_BASE_URL" # or https
```

**For GCP:**
```bash
LMNR_BASE_URL=$(kubectl get svc laminar-app-server-load-balancer -o jsonpath='{.status.loadBalancer.ingress[0].ip}')\
    && echo "http://$LMNR_BASE_URL" # or https
```

You now should use this URL as the `baseUrl` in the SDK when initializing `Laminar` and/or `LaminarClient`.

## Verify Installation

Check that all pods are running:

```bash
kubectl get pods
```

Expected output (all pods should be `Running` or `1/1`):

```
NAME                                              READY   STATUS    AGE
laminar-app-server-xxx                            2/2     Running   5m
laminar-app-server-consumer-xxx                   1/1     Running   5m
laminar-clickhouse-0                              1/1     Running   5m
laminar-frontend-xxx                              1/1     Running   5m
laminar-postgres-0                                1/1     Running   5m
laminar-quickwit-control-plane-xxx                1/1     Running   5m
laminar-quickwit-indexer-0                        1/1     Running   5m
laminar-quickwit-janitor-xxx                      1/1     Running   5m
laminar-quickwit-metastore-xxx                    1/1     Running   5m
laminar-quickwit-searcher-0                       1/1     Running   5m
laminar-rabbitmq-0                                1/1     Running   5m
laminar-redis-xxx                                 1/1     Running   5m
```

## Troubleshooting

### Pods stuck in Pending

Check if the CSI driver is installed and storage class exists:

```bash
kubectl get storageclass
kubectl describe pod <pod-name>
```

### Pods stuck in Init state

Services are waiting for dependencies. Check which service is not ready:

```bash
kubectl logs <pod-name> -c wait-for-postgres
kubectl logs <pod-name> -c wait-for-redis
```

### Load Balancer not created

Verify the correct `cloudProvider` is set in `laminar.yaml`. 

**For AWS**, verify the Load Balancer Controller is installed:
```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

**For GCP**, verify the service status:
```bash
kubectl describe svc laminar-frontend-service
```

## Next Steps

- **HTTPS / TLS** — see [CONFIGURATION.md — Ingress and DNS](./CONFIGURATION.md#ingress-and-dns) for cert-manager (automatic), ACM (AWS), or importing your own certificate
- **GCS storage for ClickHouse on GCP** — see [CONFIGURATION.md — ClickHouse S3 Storage](./CONFIGURATION.md#clickhouse-s3-storage)
- **Slack notifications** — set an enterprise license key (`LMNR_LICENSE_KEY`) in `laminar.yaml` to enable Slack notifications and alerts. This connects your self-hosted instance to the official Laminar Slack app. To get a license key, contact **founders@lmnr.ai**.
- See [CONFIGURATION.md](./CONFIGURATION.md) for all production settings, secrets management, and storage
- See [DEPENDENCIES.md](./DEPENDENCIES.md) for understanding service startup order
