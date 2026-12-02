# deploy

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-%23ef7b4d.svg?style=for-the-badge&logo=argo&logoColor=white)
![K3s](https://img.shields.io/badge/K3s-FFC107?style=for-the-badge&logo=kubernetes&logoColor=black)

GitOps repository of the Volontariapp platform: Kubernetes manifests (Kustomize and Helm) synced by ArgoCD to a K3s cluster.

> [!IMPORTANT]
> This repository is the single source of truth for the cluster. Every change to the cluster state goes through a pull request on this repository and is then synced by ArgoCD.

---

## Architecture

The cluster follows the **app-of-apps** pattern. The root Application `bootstrap-prod` ([`infrastructure/argocd/bootstrap/prod.yaml`](infrastructure/argocd/bootstrap/prod.yaml)) points to [`infrastructure/argocd/apps/prod/`](infrastructure/argocd/apps/prod), which declares one ArgoCD Application per component. Every child Application syncs automatically (`prune` and `selfHeal`).

```mermaid
graph TD
  Git[deploy repository] --> Root[bootstrap-prod]

  subgraph "Cluster-wide"
    Root --> CS[cluster-security: Traefik config, cert-manager, namespaces, Sealed Secrets]
    Root --> PS[prod-security: network policies, resource quota]
  end

  subgraph "Namespace prod"
    Root --> SI[prod-shared-infra: Redis, shared secrets]
    Root --> ST[prod-storage-infra: MinIO, ClamAV]
    Root --> AG[prod-api-gateway]
    Root --> MS[prod-ms-user, prod-ms-post, prod-ms-event, prod-ms-social, prod-ms-storage, prod-ms-ranking]
    Root --> WS[prod-ws-service]
    Root --> TS[prod-traffic-simulator]
  end

  CM[cert-manager] -- DNS-01 --> LE[Let's Encrypt via Cloudflare]
  User((Client)) -- HTTPS --> TR[Traefik] --> AG
  AG -- gRPC --> MS
```

### ArgoCD Applications (`infrastructure/argocd/apps/prod/`)

| Application | Source path | Contents |
| :--- | :--- | :--- |
| `cluster-security` | `infrastructure/security/base` | Traefik settings (security headers, TLS options, rate limit, Helm chart config), cert-manager and its Cloudflare `ClusterIssuer`, namespaces, Sealed Secrets controller, Datadog keys |
| `prod-security` | `infrastructure/security/overlays/prod` | Network policies and the `prod` resource quota |
| `prod-shared-infra` | `apps/overlays/prod/shared-infra` | Redis (Bitnami chart), `db-secrets` and `ghcr-login` sealed secrets |
| `prod-storage-infra` | `apps/overlays/prod/storage-infra` | MinIO (S3 storage, `s3.cyrus-ag.com` ingress) and ClamAV (`clamd`) |
| `prod-api-gateway` | `apps/overlays/prod/api-gateway` | Gateway Deployment, HPA, PDB, ingress and wildcard certificate |
| `prod-ms-user`, `prod-ms-post`, `prod-ms-event`, `prod-ms-social`, `prod-ms-storage`, `prod-ms-ranking` | `apps/overlays/prod/<service>` | The microservice, its outbox, worker and post-processor runners, and its PostgreSQL database (plus Neo4j for `ms-social`) |
| `prod-ws-service` | `apps/overlays/prod/ws-service` | WebSocket service, `outbox-ws`, its PostgreSQL database and its own Redis |
| `prod-traffic-simulator` | `apps/overlays/prod/traffic-simulator` | Load and activity simulator |

Each service directory of `apps/base/` groups the workloads of one domain: for example `apps/base/ms-user/` holds `ms-user`, `outbox-user`, `worker-user` and `post-processor-user`. `ms-storage` also runs a purge CronJob every 15 minutes.

Images are pinned by commit (`ghcr.io/volontariapp/<image>:sha-<short sha>`) in `apps/base/`. The CI of each service repository updates these references on `main` through the `update-deploy` action of [ci-tools](https://github.com/Volontariapp/ci-tools).

---

## Security

### Pod Security Admission

The `prod` namespace enforces the **Restricted** Pod Security Standard (`enforce`, `audit` and `warn` labels in [`infrastructure/namespaces/namespaces.yaml`](infrastructure/namespaces/namespaces.yaml)). Workloads therefore run:

- as a non-root user;
- with a read-only root filesystem where the image allows it (`/tmp` is an `emptyDir` volume);
- without privilege escalation;
- with the `RuntimeDefault` seccomp profile and every Linux capability dropped (`drop: ["ALL"]`).

### Sealed Secrets (asymmetric encryption)

Secrets are committed only as **Bitnami Sealed Secrets** (controller chart `2.18.5`, namespace `kube-system`). They are encrypted locally with the public key of the cluster; only the in-cluster controller holds the private key that decrypts them.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant KS as kubeseal CLI
  participant Git as deploy repository
  participant SSC as Sealed Secrets controller
  participant K8s as Kubernetes Secret

  Dev->>KS: Plain Secret (dry-run, never committed)
  KS->>Dev: SealedSecret (encrypted)
  Dev->>Git: Pull request with the SealedSecret
  Git->>SSC: Synced by ArgoCD
  SSC->>SSC: Decrypts with the private key
  SSC->>K8s: Creates the native Secret
```

Sealed secrets in use:

| Secret | Namespace | File |
| :--- | :--- | :--- |
| `db-secrets` | `prod` | `apps/overlays/prod/shared-infra/db-sealed-secret.yaml` |
| `ghcr-login` | `prod` | `apps/overlays/prod/shared-infra/ghcr-sealed-secret.yaml` |
| `minio-credentials` | `prod` | `apps/overlays/prod/storage-infra/minio-sealed-secret.yaml` |
| `ranking-secrets` | `prod` | `apps/overlays/prod/ms-ranking/ranking-sealed-secret.yaml` |
| `traffic-simulator-admin` | `prod` | `apps/overlays/prod/traffic-simulator/simulator-admin-sealed-secret.yaml` |
| `cloudflare-api-token-secret` | `cert-manager` | `infrastructure/security/cert-manager/cloudflare-sealed-secret.yaml` |
| `datadog-keys` | `datadog` | `infrastructure/security/sealed-secrets/datadog-keys-sealed.yaml` |

`scripts/wizards/seal-ms-ranking-secrets.sh` walks a human through sealing the `ms-ranking` secrets. For Datadog keys, see [`infrastructure/security/sealed-secrets/DATADOG_KEYS.md`](infrastructure/security/sealed-secrets/DATADOG_KEYS.md).

### Network policies (default deny)

[`infrastructure/security/network-policies/overlays/prod/`](infrastructure/security/network-policies/overlays/prod) applies a **default-deny-all** policy (ingress and egress) to every pod of `prod`. Everything else is opened explicitly:

- **DNS:** egress to `kube-system` on port 53 (UDP and TCP) for every pod.
- **Databases:** PostgreSQL (5432), Neo4j (7474, 7687) and Redis (6379) accept connections only from the pods listed by their `app` label in `global-policies.yaml`.
- **Observability:** egress to the `datadog` namespace on 4317 (OTLP gRPC) and 8126 (APM) for every pod.
- **Per service:** one file per service (`api-gateway.yaml`, `ms-*.yaml`, `ws-service.yaml`, `runners-policies.yaml`, `ws-outbox-policy.yaml`, `storage-infra-policies.yaml`, `traffic-simulator.yaml`) opens the gRPC and HTTP flows it needs.

```mermaid
graph LR
  MS[ms-social pod] -- "5432 allowed" --> DB[ms-social-db-postgresql]
  MS -- "7687 allowed" --> NJ[neo4j]
  Other[pod not listed] -- "blocked" --> DB
```

---

## Service communication

- **Clients to the platform:** HTTPS through Traefik to `api-gateway` (`api-volontariapp.cyrus-ag.com` and `cyrus-ag.com`); the `/docs` path is routed to a blackhole service so the API documentation is not public. Files are served by MinIO on `s3.cyrus-ag.com`. Both ingresses use the wildcard certificate `volontariapp-wildcard-tls` (`*.cyrus-ag.com`).
- **Between services:** gRPC on container port `3000` (each microservice binds its own `MS_<NAME>_URL`, for example `MS_EVENT_URL=0.0.0.0:3000` in `ms-event`). Each service also exposes an HTTP port for health checks (`PORT`, for example `3001` for `ms-user`). The ClusterIP Service of a microservice maps port `80` to `3000`.
- `ms-user`, `ms-post`, `ms-event` and `ms-social` also have a headless Service (`<service>-headless`); most callers use `<service>-headless:3000`. `ms-storage`, `ms-ranking` and `ws-service` are reached through their ClusterIP Service on port `80`.
- The targets of each service are set by its `MS_*_URL` environment variables in `apps/base/<service>/deployment.yaml`.

### Databases

Each PostgreSQL instance is a Bitnami `postgresql` chart (`15.5.30`) rendered by Kustomize (`helmCharts`), one per service:

| Service | Instance | Image |
| :--- | :--- | :--- |
| `ms-user` | `ms-user-db-postgresql` | `postgres:16-alpine` |
| `ms-post` | `ms-post-db-postgresql` | `postgres:16-alpine` |
| `ms-event` | `ms-event-db-postgresql` | `postgis/postgis:16-3.4` |
| `ms-social` | `ms-social-db-postgresql` and Neo4j (`neo4j`, chart `5.20.0`, community edition) | `postgres:16-alpine` |
| `ms-storage` | `ms-storage-db-postgresql` | `postgres:16-alpine` |
| `ms-ranking` | `ms-ranking-db-postgresql` | `postgres:16-alpine` |
| `ws-service` | `ws-service-db-postgresql` | `postgres:16-alpine` |

Shared Redis comes from the Bitnami `redis` chart (`19.1.5`) in `shared-infra`. `ws-service` runs a dedicated Redis Deployment (`redis:7-alpine`).

---

## Startup ordering (init containers)

To avoid `CrashLoopBackOff` loops when a database starts slower than its service, every microservice and runner (and `ws-service`) has `busybox` init containers that block until its dependencies accept TCP connections. Each microservice and `ws-service` also runs its TypeORM migrations in an init container before the main container starts.

```yaml
initContainers:
  - name: wait-for-db
    image: busybox:1.28
    command: ['sh', '-c', 'until nc -zv ms-social-db-postgresql 5432; do echo waiting for postgres; sleep 2; done']
```

- **Predictability:** probes only start once the dependency is reachable.
- **Recovery:** if a database restarts, the service fails its probes and Kubernetes restarts it, so it waits again in its init containers.

---

## Neo4j password injection

Neo4j 5.x is strict about password changes. The patch [`apps/overlays/prod/ms-social/db-neo4j/neo4j-security-patch.yaml`](apps/overlays/prod/ms-social/db-neo4j/neo4j-security-patch.yaml) empties `NEO4J_AUTH_PATH` so that Neo4j reads `NEO4J_AUTH`, built at startup from the `neo4j-password` key of the `db-secrets` sealed secret:

```yaml
command:
  - '/bin/bash'
  - '-c'
  - 'export NEO4J_AUTH=neo4j/$NEO4J_TEMP_PASSWORD && /startup/docker-entrypoint.sh neo4j'
```

The real password therefore comes only from the SealedSecret: the repository contains no clear-text password.

---

## Resources and quotas

Every container declares its CPU and memory requests and limits in its manifest. The `prod` namespace has a `ResourceQuota` ([`infrastructure/security/resource-quotas/prod/resource-quota.yaml`](infrastructure/security/resource-quotas/prod/resource-quota.yaml)):

| Resource | Requests | Limits |
| :--- | :--- | :--- |
| CPU | `10` | `64` |
| Memory | `12Gi` | `28Gi` |

---

## Observability

The Datadog agent, dashboards and monitors are documented in [`infrastructure/monitoring/README.md`](infrastructure/monitoring/README.md). Dashboards and monitors are managed with Terraform: see [`infrastructure/monitoring/terraform/README.md`](infrastructure/monitoring/terraform/README.md).

---

## Repository structure

```text
.
├── .github/workflows/         # ci-lint.yaml (lint, scans), terraform-datadog.yaml
├── apps/
│   ├── base/                  # One folder per domain: Deployments, Services, runners
│   │   ├── api-gateway/
│   │   ├── ms-user/ ms-post/ ms-event/ ms-social/ ms-storage/ ms-ranking/
│   │   ├── ws-service/
│   │   ├── minio/ clamd/       # Used by storage-infra
│   │   └── traffic-simulator/
│   └── overlays/
│       └── prod/              # One overlay per ArgoCD Application, with databases and sealed secrets
├── infrastructure/
│   ├── argocd/                # Root Applications (bootstrap/), child Applications (apps/prod/), AppProject
│   ├── databases/             # Database manifests built by CI, not referenced by any ArgoCD Application
│   ├── monitoring/            # Datadog agent, dashboards, monitors, Terraform
│   ├── namespaces/            # prod (PSA restricted), traefik, cert-manager
│   └── security/
│       ├── cert-manager/      # cert-manager chart, Cloudflare ClusterIssuer (DNS-01)
│       ├── network-policies/  # Default deny and per-service policies
│       ├── resource-quotas/
│       ├── sealed-secrets/    # Controller chart and Datadog keys
│       └── traefik/           # Headers, TLS options, rate limit
├── scripts/wizards/           # Guided manual procedures
├── submodules/                # Source repositories of the platform (read-only here)
└── PROGRESS.md                # Technical log
```

`apps/base/mcp-meta-indexer/` is not listed in `apps/base/kustomization.yaml` and has no ArgoCD Application. `infrastructure/argocd/bootstrap/dev.yaml` points to `infrastructure/argocd/apps/dev`, which does not exist: only the production environment is deployed.

---

## Emergency runbook

### Scenario A: a database is corrupted or stuck

If a database (for example Neo4j) does not start after a secret change:

1. **Scale down:** `kubectl scale statefulset neo4j -n prod --replicas=0`
2. **Delete the volume:** find it with `kubectl get pvc -n prod`, then `kubectl delete pvc <pvc-name> -n prod` (this destroys the data).
3. **Scale up:** `kubectl scale statefulset neo4j -n prod --replicas=1`
4. **Sync:** ArgoCD recreates the volume.

### Scenario B: ArgoCD stays Out of Sync

If a component stays "Out of Sync" after your pushes:

1. Check the logs of the ArgoCD controller.
2. Use the **Replace** sync option instead of Apply when an immutable field changed.
3. Check that no Kustomize patch targets an object name that does not exist.

### Scenario C: expired or failing certificates

If `https://cyrus-ag.com` shows a certificate error:

1. Check the order: `kubectl get certificate,certificaterequest,order,challenge -n prod` (certificate `volontariapp-wildcard`).
2. Check the Cloudflare API secret: `kubectl describe secret cloudflare-api-token-secret -n cert-manager`.

---

## Glossary

- **PSA (Pod Security Admission):** built-in Kubernetes admission that enforces the Pod Security Standards (replaces PodSecurityPolicy).
- **Kustomize:** template-free customization of manifests; here it also renders Helm charts (`helmCharts`, `--enable-helm`).
- **DNS-01 challenge:** certificate validation through a DNS record, which allows wildcard certificates.
- **SealedSecret:** encrypted Kubernetes object that can be committed to Git.
- **StatefulSet:** Kubernetes controller for stateful workloads such as databases.
- **gRPC:** RPC framework based on Protocol Buffers and HTTP/2.

---

## CI

[`.github/workflows/ci-lint.yaml`](.github/workflows/ci-lint.yaml) runs on pushes and pull requests to `main`:

- **Gitleaks:** blocks clear-text secrets.
- **Kustomize build:** `infrastructure/databases/overlays/prod` and `apps/overlays/prod` must build (`--enable-helm`).
- **kube-score:** static analysis of the database and network policy manifests.
- **Trivy:** the shared `security-scan.yml` workflow of ci-tools.
- **Terraform plan:** when a pull request touches `infrastructure/monitoring/` ([`terraform-datadog.yaml`](.github/workflows/terraform-datadog.yaml)).
- **PR ready notification:** one Discord message once the checks are green.

## Related repositories

- [ci-tools](https://github.com/Volontariapp/ci-tools): shared workflows, including the `update-deploy` action
- [api-gateway](https://github.com/Volontariapp/api-gateway), [ms-user](https://github.com/Volontariapp/ms-user), [ms-post](https://github.com/Volontariapp/ms-post), [ms-event](https://github.com/Volontariapp/ms-event), [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage), [ms-ranking](https://github.com/Volontariapp/ms-ranking), [ws-service](https://github.com/Volontariapp/ws-service)
- [outbox-runners](https://github.com/Volontariapp/outbox-runners), [workers-runners](https://github.com/Volontariapp/workers-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner)
- [Volontariapp organization](https://github.com/Volontariapp)
