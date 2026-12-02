# Datadog with Terraform (dashboards and monitors)

The dashboards (`../dashboards/*.json`) and monitors (`../monitors/*.json`) are declared in Terraform: a JSON file dropped in the folder becomes a Datadog object, without touching the `.tf` files.

## How it works

```mermaid
flowchart TD
    A[PR with a JSON file] --> B[CI: plan]
    B --> C[Review and merge]
    C --> D[CI: apply]
    D --> E[Datadog up to date]
```

- `main.tf` loops over the files with `for_each = fileset(...)`. The key of each resource is the file name (for example `overview.json`).
- The state (the list of what Terraform created) is stored in **HCP Terraform**, not in Git. Without it, every CI run would create every object again as a duplicate.
- Terraform runs in **GitHub Actions** (workflow [`.github/workflows/terraform-datadog.yaml`](../../../.github/workflows/terraform-datadog.yaml)): `plan` on pull requests that touch `infrastructure/monitoring/` (called by `ci-lint.yaml`), `apply` on push to `main`. HCP only keeps the state.
- Changes flow one way: the repository wins. A change made in the Datadog UI is overwritten by the next `apply`.

## Setup (done once)

### 1. HCP Terraform

1. Organization: `Volontariapp`.
2. Workspace: `Volontariapp-deploy`, CLI-driven.
3. Settings > General > **Execution mode: Local**. Otherwise HCP runs Terraform itself, has no Datadog keys, and `plan` fails with `credentials are required unless validate = false`. The default mode of the project is Remote: change it explicitly and save.
4. Settings > General > Remote state sharing: **Share with specific workspaces**, without adding any (least privilege, no other workspace needs to read this state).
5. Token: account Tokens page, **Create an API token**. This token acts with the rights of the account that created it.

### 2. Datadog keys

In Datadog, Organization Settings:

- a dedicated **API key** (suggested name: `terraform-deploy`), separate from `k8s-agent`, which is used by the cluster agent;
- an **Application key** with write access to monitors and dashboards.

The site is `us5`: the API URL is `https://api.us5.datadoghq.com/` (variable `datadog_api_url` in `provider.tf`).

### 3. GitHub secrets of the `deploy` repository

The values are typed by the person in charge, never written to a file or into a conversation. The command prompts for the value with hidden input:

```bash
gh secret set DD_API_KEY -R Volontariapp/deploy
gh secret set DD_APP_KEY -R Volontariapp/deploy
gh secret set TF_API_TOKEN -R Volontariapp/deploy
```

| Secret | Content | Read by |
| :--- | :--- | :--- |
| `DD_API_KEY` | Datadog API key | the Datadog provider |
| `DD_APP_KEY` | Datadog Application key | the Datadog provider |
| `TF_API_TOKEN` | HCP Terraform API token | `hashicorp/setup-terraform`, to connect to the workspace |

Check: `gh secret list -R Volontariapp/deploy` must show the three names.

### 4. Repository variable `TF_APPLY_ENABLED`

The `apply` job runs only when the repository variable `TF_APPLY_ENABLED` is `true` (Settings > Secrets and variables > Actions > Variables, or `gh variable set TF_APPLY_ENABLED --body true -R Volontariapp/deploy`). It has been set to `true` since 2026-11-06. On a new setup, set it **after** importing the existing objects (next section), never before.

## Add, change, delete

| Action | How |
| :--- | :--- |
| Add a dashboard or a monitor | drop `new.json` in `../dashboards/` or `../monitors/` |
| Change | edit the JSON |
| Delete | delete the file: on the next `apply`, the object is **destroyed in Datadog** |

Read the `plan` output in the pull request before merging: it announces the creations, changes and destructions.

Local test (keys typed without writing them to a file):

```bash
read -rs DD_API_KEY && export DD_API_KEY
read -rs DD_APP_KEY && export DD_APP_KEY
terraform login
terraform init
terraform plan
```

## Attaching objects that already exist in Datadog (import)

An object created by hand before Terraform is not in the state. The first `plan` then announces `N to add`, and an `apply` would create a **duplicate**. Attach each existing object with `terraform import`, giving the resource key and the Datadog ID (read from the URL of the dashboard or monitor):

```bash
terraform import 'datadog_dashboard_json.all["overview.json"]' <dashboard-id>
terraform import 'datadog_monitor_json.all["redis-streams-dlq.json"]' <monitor-id>
```

The single quotes protect the brackets and quotes of the key from the shell. Success criterion: `terraform plan` shows `0 to add` (read any remaining changes one by one: a format difference between the repository JSON and the Datadog JSON can show up).

Alternative without import: delete the object in Datadog and let Terraform recreate it. It then gets a new ID: the dashboard URL changes and a monitor loses its history. The dashboard stays in the Dashboard List of the status page, which is managed by `dashboard-list.tf` (next section).

Objects to delete in Datadog before the first `apply`, one per file of the repository (search by title, touch no other object, keep no duplicate). The titles are the literal French titles of the objects:

| File | Title or name |
| :--- | :--- |
| `dashboards/overview.json` | `Vue d'ensemble - Plateforme (Santé, Débit, Latence, Erreurs)` |
| `dashboards/infra-db.json` | `Infrastructure & Bases de Données (Kubernetes, PostgreSQL, Redis, Stockage)` |
| `dashboards/storage.json` | `Métier & Stockage de Fichiers (Activité Produit, ms-storage, Scans & Médias)` |
| `dashboards/request-flow.json` | `Flux des Requêtes (api-gateway, ms-*, Outbox, Post-Processors, Workers)` |
| `dashboards/async-flows.json` | `Flux Asynchrones (Outbox, BullMQ, Redis Streams & DLQ)` |
| `monitors/redis-streams-dlq.json` | `[Volontariapp] DLQ Redis Streams non vide ({{stream.name}})` |
| `monitors/redis-streams-pending.json` | `[Volontariapp] Messages en attente Redis Streams ({{stream.name}} / {{group.name}})` |

Any change made in the UI to these objects since their import is lost: the repository JSON is the reference.

## Dashboard List of the status page

`dashboard-list.tf` declares the list (`datadog_dashboard_list.status_page`, named `Volontariapp`) and puts **every dashboard** of `dashboards/` in it. Adding a file adds it to the list, deleting one removes it, and a recreated dashboard (new ID) stays in it. The type of each item is read from the `layout_type` field of the JSON (`free` gives `custom_screenboard`, `ordered` gives `custom_timeboard`).

The list was created by Terraform on 2026-11-08 (ID `43251`, read in the `apply` logs). It replaces the old hand-made list (`43089`), which was empty: its manual dashboards had been deleted when Terraform recreated the dashboards. The old list is not managed by Terraform and is not deleted automatically: delete it in the UI (Dashboards, Dashboard Lists).

The content of the list is the repository's: a dashboard added to this list by hand is removed on the next `apply`. If the list ever leaves the state, attach it again rather than recreating it, otherwise its address changes: `terraform import datadog_dashboard_list.status_page <id>`.

## Wiring a Discord notification to a monitor

A monitor notifies through `@...` mentions written in its `message` field. Without a mention, the alert fires in Datadog but nobody is notified. The current monitors carry one handle per state: `@webhook-discord-alert` in `{{#is_alert}}`, `@webhook-discord-warn` in `{{#is_warning}}` and `@webhook-discord-recovery` in `{{#is_recovery}}` (details in `../README.md`, section "Discord webhook payload").

1. In Datadog, create the integration (Discord webhook) once. The webhook URL is a secret: it stays in Datadog and never enters the repository.
2. Note the handle Datadog gives to this integration (of the form `@...`, read in the UI).
3. Add this handle to the `message` field of the monitor JSON **in the repository**, for example in the `{{#is_alert}}...{{/is_alert}}` block. The handle is not a secret.
4. Open a pull request: the `plan` announces `1 to change`, then the `apply` updates the monitor in place, without recreating it.

Do not: add the mention in the UI (it is overwritten by the next `apply`), or copy the JSON exported from Datadog (it contains fields that the repository file does not have, and causes permanent differences in the `plan`). A new monitor carries its mention in its JSON from creation.

## Troubleshooting

| Message | Cause | Fix |
| :--- | :--- | :--- |
| `Running plan in HCP Terraform` then `credentials are required unless validate = false` | workspace in Remote mode | set Execution mode to Local and save |
| `N to add` although the objects already exist | objects not imported | see the import section above |
| `plan` fails on `init` | `TF_API_TOKEN` missing or expired | create a new token, `gh secret set TF_API_TOKEN` |

## Known limits

- The behavior of widget `id`s in dashboards is not verified: a permanent difference in the `plan` after import is possible.
- The exact permissions needed by the Application key were not checked in the Datadog documentation.
- The current HCP token is a user token: a token limited to the workspace would be better in the long run.
