# Monitoring and observability

This folder (`infrastructure/monitoring/`) holds the monitoring and observability resources of the Kubernetes cluster: the Datadog agent, the dashboards and the monitors.

## Datadog agent

[`datadog-agent-app.yaml`](datadog-agent-app.yaml) is an ArgoCD Application (`datadog-agent-install`) that installs the official Helm chart `datadog/datadog` in the `datadog` namespace. It is not referenced under `infrastructure/argocd/apps/prod/`, so the root Application `bootstrap-prod` does not create it. The services send OTLP data to `datadog-agent-install.datadog.svc.cluster.local:4317`.

Main settings: site `us5.datadoghq.com`, cluster name `volontariapp-cluster`, kube-state-metrics enabled, OTLP gRPC receiver on `0.0.0.0:4317`.

### Keys (Sealed Secrets)

The API key is never committed in clear text. The chart reads it from the `datadog-keys` secret (`apiKeyExistingSecret`), deployed as a SealedSecret by [`infrastructure/security/sealed-secrets/datadog-keys-sealed.yaml`](../security/sealed-secrets/datadog-keys-sealed.yaml).

> To rotate or recreate the keys, follow [`infrastructure/security/sealed-secrets/DATADOG_KEYS.md`](../security/sealed-secrets/DATADOG_KEYS.md).

### Install and upgrade

The chart version is pinned by `targetRevision` (currently `3.245.1`) to avoid unplanned upgrades. To upgrade the agent, bump this version in a pull request.

## Log collection

Logs are collected by the Datadog DaemonSet (`datadog.logs.enabled: true`), which reads the K3s / containerd log files directly (`containerCollectUsingFiles: true`).

### Scope and container filtering

To control ingestion volume and noise:
* **Inclusions (`containerIncludeLogs`):** only the application namespaces (`prod`, `dev`).
* **Exclusions (`containerExcludeLogs`):**
  * System and infrastructure namespaces: `kube-system`, `argocd`, `traefik`, `cert-manager`, `datadog`.
  * The Datadog agent itself: `name:datadog-agent`, `image:.*datadog.*`.
  * Recurring init containers: `name:wait-for-.*`.
  * Raw databases: `name:.*-postgresql`, `name:.*redis.*`, `name:.*neo4j.*`, `image:.*postgres.*`, `image:.*redis.*`, `image:.*neo4j.*`.

### Log and trace correlation

Microservices log in JSON in production with `@volontariapp/logger`, which adds:
* `trace_id`
* `dd.trace_id` (lower 64 bits, decimal)
* `dd.span_id` (lower 64 bits, decimal)

Datadog uses these fields to link each log line to its distributed APM trace.

## Datadog dashboards

The `dashboards/` folder holds the JSON definitions of the Datadog dashboards (dashboard as code). The titles in Datadog are in French.

* **[`dashboards/overview.json`](dashboards/overview.json):** health and performance of the platform.
  * **Scope:** `api-gateway`, `ms-*` microservices, `ws-service` and the runners (`outbox-*`, `worker-*`, `post-processor-*`).
  * **Golden signals:** throughput (hits/s), latency percentiles (p50, p95, p99) and error rate (%).
  * **Template variables:** `$service`.

* **[`dashboards/infra-db.json`](dashboards/infra-db.json):** infrastructure and data persistence.
  * **Scope:** the Kubernetes (K3s) cluster, containers and pods, PostgreSQL databases, Redis, and persistent volumes (MinIO S3, Neo4j).
  * **Key metrics:**
    * **Kubernetes:** pod status (running, pending), container restarts, total CPU and memory per pod.
    * **PostgreSQL:** active connections per database (`db`), transaction throughput (commits and rollbacks), rows read and written, database size on disk.
    * **Redis:** RSS versus allocated memory, command throughput (ops/s), connected clients, cache hit and miss ratio.
    * **Persistent volumes (PVC):** used space and usage ratio per component.
  * **Template variables:** `$kube_namespace` (default `prod`), `$pod_name` and `$db`.

* **[`dashboards/storage.json`](dashboards/storage.json):** product activity and file storage.
  * **Scope:** signups (`ms-user`), events (`ms-event`), posts (`ms-post`), participations (`ms-social`), and the full lifecycle of `ms-storage`.
  * **Key metrics:**
    * **Product activity:** signups, events created, posts created, social interactions.
    * **gRPC storage (`ms-storage`):** throughput per RPC (`GetUploadUrl`, `ConfirmUpload`, `DeleteFile`, `GetFileMetadata`), p50 and p95 latency, and errors per method.
    * **Security and asynchronous pipeline:** upload confirmations (SYNC and ASYNC), file releases, MinIO S3 disk usage and size of the `ms-storage` database.
  * **Template variables:** `$service` and `$kube_namespace`.

* **[`dashboards/request-flow.json`](dashboards/request-flow.json):** end-to-end request path (see the table below).
  * **Template variables:** `$service` and `$env`.

* **[`dashboards/async-flows.json`](dashboards/async-flows.json):** asynchronous flows, outbox and message queues.
  * **Scope:** SQL transactional outbox (`outbox-*`), BullMQ workers and jobs (`worker-*`), Redis Streams (`shared-infra`), dead letter queues (DLQ), post-processors (`post-processor-*`) and the WebSocket relay (`ws-service`).
  * **Key metrics:**
    * **Key indicators:** messages in DLQ, global outbox throughput, global worker throughput, post-processor throughput and total asynchronous errors.
    * **Transactional outbox:** dequeue throughput per service (req/s), dequeue errors, p50 and p95 latency, and the busiest outbox methods.
    * **BullMQ jobs:** execution throughput per worker (jobs/s), errors and failures (`job_audit FAILED`), p95 latency and the most executed job handlers.
    * **Redis Streams and DLQ:** global Redis command throughput (ops/s), dead letter queue streams (`*-dlq`), Redis RSS memory (MiB) and connected clients.
    * **Post-processing and WebSocket:** post-processor absorption throughput (events/s), stuck sagas and errors, p50 and p95 latency, and real-time delivery through `ws-service`.
  * **Template variables:** `$service`, `$env` and `$kube_namespace`.

## Internal status page and team guide

The status page of the platform lives in Datadog as a pinned **Dashboard List**, which avoids depending on (and paying for) an external service.

> **Direct link to the team status page:** [Datadog, Volontariapp Dashboard List](https://us5.datadoghq.com/dashboard/lists/manual/43251)

### 1. Dashboards of the status page

| Dashboard | Source (dashboard as code) | Role and scope | When to open it |
| :--- | :--- | :--- | :--- |
| **Platform overview** | [`dashboards/overview.json`](dashboards/overview.json) | **Health and golden signals:** global HTTP and gRPC throughput, median (p50) and critical (p95) latency, errors per microservice and runner. | **Daily**, and **first** on any alert. |
| **Infrastructure and databases** | [`dashboards/infra-db.json`](dashboards/infra-db.json) | **Persistence and containers:** pod status (crash loops, restarts), CPU and RAM, PostgreSQL connections and transactions per service, Redis metrics (`shared-infra`), PVC usage. | When the application is slow, a database runs out of connections or a pod is unstable. |
| **Product and file storage** | [`dashboards/storage.json`](dashboards/storage.json) | **Product activity and S3 lifecycle:** business volumes (signups, events, posts, interactions), `ms-storage` gRPC uploads, antivirus scans and MinIO S3 usage. | To follow product adoption and investigate media processing failures. |
| **Request flow** | [`dashboards/request-flow.json`](dashboards/request-flow.json) | **End-to-end path:** Service Map (api-gateway to `ms-*` over gRPC, runners, ws-service), throughput, latency and errors per hop. For the cascade of one `trace_id`, use "View related traces" from a widget in anomaly. The asynchronous section is built on `Consumer` and `Producer` spans: for each event type (`@type`), the service that emits it (outbox) and the ones that consume it (post-processors, workers, ws-service), with throughput and errors. The Service Map does not link these hops, because the `traceparent` is captured when the event is written. | To understand where traffic goes and at which hop a request fails. |
| **Asynchronous flows** | [`dashboards/async-flows.json`](dashboards/async-flows.json) | **Resilience and event-driven flows:** outbox latency and throughput, BullMQ jobs, `job_audit` status, Redis streams, dead letter queues (DLQ) and WebSocket notifications. | When a WebSocket notification is late, the outbox is stuck or an asynchronous incident happens. |

---

### 2. Alert triage (Discord)

When an alert reaches the Discord alert channels (see "Discord webhook payload" below):

1. **Step 1, isolate the service (Overview):**
   * Open the **Overview** dashboard.
   * Check the *HTTP errors per service* and *gRPC errors per service* widgets.
   * If latency degrades, find out whether it is on the HTTP edge (`api-gateway`) or between services (gRPC).
2. **Step 2, dig deeper:**
   * **Database error or restarting pod:** switch to **Infrastructure and databases**. Check whether a database saturates its connections (`sum:postgresql.connections`) or a pod is OOMKilled (`kubernetes.containers.restarts`).
   * **Image, avatar or event cover upload error:** switch to **Product and file storage**. Check the gRPC errors on `ConfirmUpload` or `GetUploadUrl`.
   * **The business action succeeded but the notification or side effect never arrives:** inspect the asynchronous flows and the state of the runners.
3. **Step 3, correlate traces and logs:**
   * In any widget in anomaly, click the error bar or point and choose **"View related traces"**.
   * The APM trace gives the details span by span, with the correlated JSON logs (`trace_id`, `dd.trace_id`), without leaving Datadog.

---

### 3. Updating a dashboard (dashboard as code)

Every dashboard is versioned in `infrastructure/monitoring/dashboards/`, and Terraform pushes them to Datadog (see [`terraform/README.md`](terraform/README.md)). The CI runs `terraform apply` on merge when the repository variable `TF_APPLY_ENABLED` is `true` (it has been `true` since 2026-11-06). The repository wins: a change made only in the Datadog UI is overwritten by the next `apply`.

1. Make your changes in the Datadog UI or directly in the JSON file.
2. Copy the JSON into `infrastructure/monitoring/dashboards/<name>.json`.
3. Check the JSON syntax:
   ```bash
   python3 -m json.tool infrastructure/monitoring/dashboards/<name>.json > /dev/null
   ```
4. Open a pull request: the CI runs `terraform plan`. Read the plan before merging.
5. Once merged, the CI runs `terraform apply` and updates Datadog.

If `TF_APPLY_ENABLED` is ever set back to something other than `true`, reimport the JSON by hand after the merge (Datadog menu **`...` > "Import dashboard JSON"**).

---

### 4. Monitors (monitor as code)

Monitors are versioned like dashboards, in `infrastructure/monitoring/monitors/`, and follow the same procedure as section 3 (validate the JSON with `python3 -m json.tool`, pull request, Terraform `apply` on merge). Notifications go to Discord through Datadog webhooks: each monitor mentions them in its `message` field in the JSON (a handle added by hand in the UI would be overwritten by the `apply`). Monitor names in Datadog are in French.

| Monitor | Source | Condition | Why |
| :--- | :--- | :--- | :--- |
| **Non-empty Redis Streams DLQ** | [`monitors/redis-streams-dlq.json`](monitors/redis-streams-dlq.json) | `max(last_5m)` of `volontariapp.redis_streams.dlq_length` by `stream` above 0 | A message in a DLQ has exhausted its retries and was acknowledged: the event did not have its effect. The DLQ is never purged automatically: the alert lasts until a manual `XDEL` (see the runbook) and is notified again once a day (24 h). Messages are kept on purpose to analyze the failure: a DLQ can stay non-empty for several days without urgency. |
| **Pending Redis Streams messages** | [`monitors/redis-streams-pending.json`](monitors/redis-streams-pending.json) | `min(last_15m)` of `volontariapp.redis_streams.pending` by `stream` and `group` above 100 (warning) or 500 (critical) | A group that keeps unacknowledged messages for a full 15 minutes is stuck or too slow; `min` ignores short spikes. |
| **gRPC server errors** | [`monitors/apm-error-rate-grpc.json`](monitors/apm-error-rate-grpc.json) | `sum(last_10m)` of `trace.grpc.server.request.errors` excluding `rpc.grpc.status_code` 1, 3, 5, 6, 7, 9, 11, 16 (`NOT IN`), divided by `trace.grpc.server.request.hits` + 100, by `service` and `resource_name`, above 5 % | Covers the `ms-*` services. One alert per service and gRPC method. Codes caused by the caller trigger nothing; everything else counts, including an unexpected code or an error without a code, so that a new failure is not hidden. |
| **APM error rate, HTTP servers** | [`monitors/apm-error-rate-http.json`](monitors/apm-error-rate-http.json) | same query on `trace.http.server.request.*`, by `service` | Covers `api-gateway` and `ws-service`. |
| **APM error rate, asynchronous consumers** | [`monitors/apm-error-rate-consumer.json`](monitors/apm-error-rate-consumer.json) | same query on `trace.Consumer.*`, by `service` | Covers the workers, the post-processors and any service that consumes messages. |
| **APM error rate, outbox runners** | [`monitors/apm-error-rate-producer.json`](monitors/apm-error-rate-producer.json) | same query on `trace.Producer.*`, by `service` | Covers the outbox runners. |

The Redis Streams metrics come from `@volontariapp/post-processors` 3.5.0 and exist in Datadog only once the runners use that version. Every instance of a runner publishes the same gauges: aggregate with `max by {stream, group}`, never `sum` (otherwise the value is multiplied by the number of pods). A missing gauge means that the Redis read failed, not that the queue is empty; `notify_no_data` is therefore disabled.

> Starting thresholds, not calibrated: the 500 pending messages threshold and the 15-minute window are cautious values chosen without production data. Adjust them after a week of real metrics. The Redis Streams monitors use the `{*}` filter, not restricted to one environment: the `env` tag of these metrics was not confirmed in Datadog.

#### Discord webhook payload

Three Datadog webhooks, one per severity, each posting to its own Discord channel. A monitor handle is `@webhook-` followed by the webhook name; it is written in the block of the matching state in the `message` field (`{{#is_alert}}`, `{{#is_warning}}`, `{{#is_recovery}}`), because a handle placed in a block is only notified for that state ([Datadog, variables](https://docs.datadoghq.com/monitors/notify/variables/)).

| Datadog webhook | Handle | Monitor state | Color |
| :--- | :--- | :--- | :--- |
| `discord-alert` | `@webhook-discord-alert` | `is_alert` (critical) | red, `15158332` |
| `discord-warn` | `@webhook-discord-warn` | `is_warning`, and `is_alert` of the DLQ monitor | orange, `15105570` |
| `discord-recovery` | `@webhook-discord-recovery` | `is_recovery` (every monitor) | green, `3066993` |

The non-empty DLQ alert goes to `discord-warn`: a DLQ can stay non-empty for several days without urgency.

The payloads are not in the repository: they are set in Datadog, **Integrations > Webhooks > Configuration > (webhook name) > Payload**. The Discord webhook URL (a secret) is another field of the same form and is never copied here. The three payloads are identical except for `color`. Payload of `discord-alert`, in place since 2026-11-08:

```json
{
  "embeds": [
    {
      "title": "$EVENT_TITLE",
      "url": "https://us5.datadoghq.com/monitors/$ALERT_ID",
      "color": 15158332,
      "description": "$TEXT_ONLY_MSG",
      "image": {
        "url": "$SNAPSHOT"
      }
    }
  ]
}
```

- **Description:** `$TEXT_ONLY_MSG` repeats the `message` field of the monitor (explanation and runbook). Datadog appends its own links (graph, status, edit, related logs), and the handle (`@webhook-discord-alert`, `-warn` or `-recovery`) appears in clear text.
- **Title link:** points to the monitor (`$ALERT_ID`), not to the event page (`$LINK`), which does not say where the alert comes from. The Datadog site of the organization is `us5`: a link to `app.datadoghq.com` (US1 site) would not find the monitor.
- **No date field:** `$DATE` is a timestamp in milliseconds that cannot be formatted; Discord already shows the time of the message.
- **Color:** fixed per webhook (no known Datadog variable can change it, not verified). This is why there is one webhook per severity: recovery goes through `discord-recovery` and shows in green instead of staying red.
- **Graph:** the image comes from `$SNAPSHOT`. It did not show on the test notification of 2026-11-08; to be confirmed on a real alert.
- **Testing:** in a monitor, **Test Notifications** posts a real message in the Discord channels (warn the team first). Check one message per channel, with the right color.

#### Redis Streams runbook

1. **Identify the stream and the group** in the alert title (`stream`, `group`).
2. **DLQ alert:** inspect the latest messages with `XRANGE <stream>-dlq - + COUNT 10`. Each entry carries `messageId`, `error`, `payload` and `timestamp`. Copy the `payload` before any action: never `XDEL` without a backup. An infrastructure error (database or Redis unavailable) does not go to the DLQ, so a DLQ entry is a business error or a bug.
3. **Pending messages alert:** `XPENDING <stream> <group>` for the total, then `XPENDING <stream> <group> - + 10` for the IDs and the consumer. If a consumer has been idle for more than 5 minutes, claim with `XCLAIM <stream> <group> <healthy-consumer> 300000 <messageId>`.
4. **Fix the root cause** (post-processor bug or invalid data in the database) before replaying.
5. **Replay** with `XADD`, check the processing in the logs, then delete the DLQ entry, clean the `retry:post-processor:<group>:<messageId>*` keys, and reconcile the `event_queue` or `jobs_outbox` row of the emitting service.

The step-by-step procedure, with the full commands, is in the `volontariapp-async-remediation` skill of the `meta` repository. Alert owners are not defined yet.

#### APM error rate monitors

Four monitors, one per span family, because each family has its own `hits` and `errors` metrics. Each one is a multi-alert monitor: the service name is in the alert title (`by {service}`, and `by {service,resource_name}` for gRPC). Common condition: `sum(last_10m):` errors `.as_count()` divided by (hits `.as_count()` + 100), above 0.05, on `env:prod`.

- **Traffic guard:** the `+ 100` in the denominator prevents an almost idle service from alerting on 1 error out of 2 requests. With this term, an alert needs at least 6 errors in 10 minutes, even with no other traffic; for a busy service, the threshold stays close to 5 %.
- **Why one monitor per family:** a single monitor would have to add metrics with different names grouped by `service`. The Datadog documentation does not describe this case (a group missing from one term). Four simple queries avoid guessing.
- **gRPC monitor, error codes kept:** on 2026-11-08, over the last 4 hours of `env:prod`, the only gRPC server errors observed had codes 7 (permission denied, several dozen per graph point), 5 (not found) and 6 (already exists, a single point). No server failure. The monitor therefore excludes the codes caused by the caller (1, 3, 5, 6, 7, 9, 11, 16) with `NOT IN`, instead of listing the codes to count: an unexpected code or an error without a code still counts. The `NOT IN` query was tested in Metrics Explorer on 2026-11-08; without this filter the monitor fired continuously on normal traffic. The continuous code 7 is not explained (source not identified): to investigate separately, it does not trigger an alert.
- **No alert on missing data** (`notify_no_data: false`): a stopped service is a different topic (availability monitor). A service without errors has no `errors` series and therefore does not appear in the result: this is the intended behavior, but it is not documented explicitly.
- **Families and services covered:** `trace.grpc.server.request.*` for the `ms-*` services, `trace.http.server.request.*` for `api-gateway` and `ws-service`, `trace.Consumer.*` for the workers, the post-processors and any service that consumes messages, `trace.Producer.*` for the outbox runners (names taken from `dashboards/request-flow.json` and from the operations seen in APM).

> To check, not confirmed: `trace.Producer.errors` is assumed by analogy with `trace.Consumer.errors` (only `trace.Producer.hits` was seen in the Explorer). The 5 % threshold, the 10-minute window and the `+ 100` term are starting values, not calibrated. The evaluation order is documented by Datadog for `sum` with `.as_count()` (aggregation before the division, see [as_count() in Monitor Evaluations](https://docs.datadoghq.com/monitors/guide/as-count-in-monitor-evaluations/)), but not combined with a constant term and `by {service}`: to test on a service in error.

#### APM errors runbook

1. **Read the alert title:** family (gRPC, HTTP, consumers, outbox) and `service`.
2. **Open APM:** Datadog, APM, Services, then the service. Look at the error curve and the resource table sorted by error rate to find the route, RPC or message type at fault.
3. **Read a trace in error:** open a trace from that resource, find the red span and its exception message.
4. **Correlate with the logs:** logs carry `dd.trace_id` (see "Log and trace correlation"); open the logs of the trace from the trace panel.
5. **Check what changed:** latest deployment of the service (ArgoCD), incident on a dependency (database, Redis, another service).
6. **Consumers and outbox:** if the errors come from a post-processor, also look at the DLQ (Redis Streams runbook above); infrastructure errors are retried and do not go to the DLQ.
