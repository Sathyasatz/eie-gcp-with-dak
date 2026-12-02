---
title: Setup Runbook
nav_order: 5
---

# Setup Runbook: GCP for the Data Agent Kit POC

> **What this is:** every command needed to configure GCP and load the sample sources, in order. In the POC the **agent runs most of these from your prompts**. This page is the reference you use to **check the agent's plan before you approve it**, and the fallback if a step has to be done by hand.

| Part | What | Who |
|---|---|---|
| **A** | Local tools, sign-in, project, billing, budget, Data Agent Kit | **You, by hand, once** |
| **B** | APIs, service account, bucket, Cloud SQL, loading the sample data (POC steps 0 and 1.2) | Agent from your prompts; you approve |
| **C** | BigQuery datasets and connections (POC 1) | Connections and grants: **you, once** (admin rights). Datasets and tables: the agent's build. Done 2 Dec 2026 |
| **D** | Teardown | Agent lists everything; you confirm |

**Shell:** the commands are bash. On Windows, run them in **Git Bash** or **Cloud Shell**, not PowerShell. Run them from the folder that contains `eie-gcp-poc/`.

## Values used everywhere

```bash
export PROJECT_ID="eie-gcp"
export REGION="asia-south1"
export BUCKET="${PROJECT_ID}-raw"
export SQL_INSTANCE="hr-ops"
export SA_NAME="dak-pipeline"
export SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"
export ME="$(gcloud config get-value account)"          # your Google account
export LABELS="project=eie-poc,owner=pitcrew,env=sandbox"
```

---

## Part A: by hand, once

### A1. Install the tools (Windows)
```powershell
winget install Google.CloudSDK
winget install OpenJS.NodeJS.LTS
```
Open a new terminal, then check: `gcloud --version`, `bq version`, `node --version`.

### A2. Sign in
```bash
gcloud auth login                                  # opens the browser
gcloud auth application-default login              # credentials the agent's tools use
gcloud config set project $PROJECT_ID
gcloud auth application-default set-quota-project $PROJECT_ID
```

### A3. Project, billing and budget
Skip this if your admin creates the project for you. You need **Owner** on it.
```bash
gcloud projects create $PROJECT_ID --labels=$LABELS
gcloud billing accounts list                                   # note the ACCOUNT_ID
gcloud billing projects link $PROJECT_ID --billing-account=ACCOUNT_ID
gcloud services enable billingbudgets.googleapis.com
gcloud billing budgets create --billing-account=ACCOUNT_ID \
  --display-name="${PROJECT_ID} budget" --budget-amount=10USD \
  --filter-projects=projects/$PROJECT_ID \
  --threshold-rule=percent=0.5 --threshold-rule=percent=0.9 --threshold-rule=percent=1.0
```
Creating a budget needs rights on the billing account. If you don't have them, ask your admin to set the $10 alert.

### A4. Install Data Agent Kit in Claude Code
```bash
claude plugin marketplace add https://github.com/GoogleCloudPlatform/data-agent-kit-plugin
claude plugin install dak@dak-marketplace
```
In Claude Code, run `/dak:dak-setup` with project `eie-gcp`, region `asia-south1`, and the services **BigQuery, Cloud SQL, Cloud Storage, Knowledge Catalog**. Then **restart Claude Code**.

### A5. Check the answer key is out of reach
The answer key must stay at `../eie-gcp-answer-key/`, **outside** `eie-gcp-poc/`. Start Claude Code inside `eie-gcp-poc/`.

---

## Part B: configure GCP and load the sources (POC steps 0 and 1.2)

### B1. Enable the APIs
```bash
gcloud services enable \
  bigquery.googleapis.com bigqueryconnection.googleapis.com \
  sqladmin.googleapis.com storage.googleapis.com \
  aiplatform.googleapis.com dataplex.googleapis.com datacatalog.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com cloudresourcemanager.googleapis.com
```
Enabling an API also switches on its remote MCP server, which Data Agent Kit uses.

### B2. Pipeline service account (least privilege)
```bash
gcloud iam service-accounts create $SA_NAME --display-name="DAK pipeline (POC)"

for ROLE in roles/bigquery.dataEditor roles/bigquery.jobUser roles/bigquery.connectionUser \
            roles/storage.objectViewer roles/mcp.toolUser; do
  gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${SA_EMAIL}" --role=$ROLE --condition=None
done

# you may act as the service account, and use the MCP tools yourself
gcloud iam service-accounts add-iam-policy-binding $SA_EMAIL \
  --member="user:${ME}" --role=roles/iam.serviceAccountTokenCreator
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="user:${ME}" --role=roles/mcp.toolUser --condition=None
```
From the build onwards, the pipeline runs **as the service account**:
```bash
gcloud config set auth/impersonate_service_account $SA_EMAIL
gcloud auth application-default login --impersonate-service-account=$SA_EMAIL
```
Steps B3 and B4 create the *client's* systems, so they run as **you**, before impersonation is switched on.

### B3. Landing bucket and files
```bash
gcloud storage buckets create gs://$BUCKET --location=$REGION \
  --uniform-bucket-level-access --public-access-prevention --default-storage-class=STANDARD
gcloud storage buckets update gs://$BUCKET --update-labels=$LABELS

# landing data (the sources)
gcloud storage cp -r eie-gcp-poc/sample-data/base/gcs/badge  gs://$BUCKET/
gcloud storage cp -r eie-gcp-poc/sample-data/base/gcs/policy gs://$BUCKET/

# setup files for Cloud SQL (kept apart from landing data under _setup/)
gcloud storage cp eie-gcp-poc/sample-data/base/cloudsql/*.sql   gs://$BUCKET/_setup/cloudsql/
gcloud storage cp eie-gcp-poc/infra/cloudsql/readonly_user.sql  gs://$BUCKET/_setup/cloudsql/
```
**Check:** `gcloud storage ls gs://$BUCKET/badge/ | wc -l` shows **30**, and `gcloud storage ls gs://$BUCKET/policy/` shows the PDF.

### B4. Cloud SQL source database
```bash
# smallest shared-core instance: about 5-10 minutes to create
gcloud sql instances create $SQL_INSTANCE \
  --database-version=POSTGRES_16 --edition=ENTERPRISE --tier=db-f1-micro \
  --region=$REGION --availability-type=zonal \
  --storage-type=HDD --storage-size=10GB --no-backup \
  --labels=$LABELS

gcloud sql users set-password postgres --instance=$SQL_INSTANCE --prompt-for-password
gcloud sql databases create hris --instance=$SQL_INSTANCE

# let the instance read the setup files from the bucket
SQL_SA=$(gcloud sql instances describe $SQL_INSTANCE --format='value(serviceAccountEmailAddress)')
gcloud storage buckets add-iam-policy-binding gs://$BUCKET \
  --member="serviceAccount:${SQL_SA}" --role=roles/storage.objectViewer

# tables, then rows (8 departments, 200 employees)
gcloud sql import sql $SQL_INSTANCE gs://$BUCKET/_setup/cloudsql/schema.sql --database=hris --user=postgres --quiet
gcloud sql import sql $SQL_INSTANCE gs://$BUCKET/_setup/cloudsql/insert.sql --database=hris --user=postgres --quiet

# read-only user for BigQuery (password typed, never stored in a file)
gcloud sql users create bq_reader --instance=$SQL_INSTANCE --prompt-for-password
gcloud sql import sql $SQL_INSTANCE gs://$BUCKET/_setup/cloudsql/readonly_user.sql --database=hris --user=postgres --quiet
```
**Check** in Cloud SQL Studio (console → SQL → hr-ops → Cloud SQL Studio):
```sql
SELECT (SELECT count(*) FROM departments) AS departments, (SELECT count(*) FROM employees) AS employees;  -- 8, 200
```
To save money between work sessions: `gcloud sql instances patch $SQL_INSTANCE --activation-policy=NEVER` stops the instance, and `ALWAYS` starts it again. Storage is still billed while it's stopped.

---

## Part C: BigQuery resources (POC 1) · done 2 Dec 2026

> **Who runs what.** The connections (C2, C3) and their IAM grants need admin rights that `dak-pipeline` doesn't have, so they are **one-time setup run as you**, with impersonation off. In the POC 1 build this is `ingest/00_setup.sh`, which also creates the datasets and helper tables and asks for the `bq_reader` password at the prompt. The loads then run as `dak-pipeline`. The connections are kept between demos; `demo/reset.sh` removes them only with `--connections`.

The agent creates these while it builds POC 1. Check its plan against this list.

### C1. Datasets, one per layer
```bash
for LAYER in bronze silver gold; do
  bq --location=$REGION mk --dataset \
     --label=project:eie-poc --label=owner:pitcrew --label=env:sandbox --label=layer:$LAYER \
     --description="${LAYER} layer, HR domain" ${PROJECT_ID}:${LAYER}_hr
done
```

### C2. Connection to Cloud SQL
```bash
bq mk --connection --location=$REGION --project_id=$PROJECT_ID \
  --connection_type=CLOUD_SQL \
  --properties="{\"instanceId\":\"${PROJECT_ID}:${REGION}:${SQL_INSTANCE}\",\"database\":\"hris\",\"type\":\"POSTGRES\"}" \
  --connection_credential='{"username":"bq_reader","password":"<typed at the prompt, not saved>"}' \
  hr-ops-conn

CONN_SA=$(bq show --format=json --connection ${PROJECT_ID}.${REGION}.hr-ops-conn | python -c "import sys,json;print(json.load(sys.stdin)['cloudSql']['serviceAccountId'])")
gcloud projects add-iam-policy-binding $PROJECT_ID --member="serviceAccount:${CONN_SA}" --role=roles/cloudsql.client --condition=None
```
Federated queries then use `EXTERNAL_QUERY('asia-south1.hr-ops-conn', '...')`.

### C3. Connection for files and Gemini
```bash
bq mk --connection --location=$REGION --project_id=$PROJECT_ID --connection_type=CLOUD_RESOURCE lake-conn

LAKE_SA=$(bq show --format=json --connection ${PROJECT_ID}.${REGION}.lake-conn | python -c "import sys,json;print(json.load(sys.stdin)['cloudResource']['serviceAccountId'])")
gcloud storage buckets add-iam-policy-binding gs://$BUCKET --member="serviceAccount:${LAKE_SA}" --role=roles/storage.objectViewer
gcloud projects add-iam-policy-binding $PROJECT_ID --member="serviceAccount:${LAKE_SA}" --role=roles/aiplatform.user --condition=None
```
This one connection backs the badge external table, the PDF object table and the Gemini remote model.

### C4. What should exist after POC 1

| Resource | Name |
|---|---|
| Bucket | `gs://eie-gcp-raw` with `badge/` (31 files after the incremental step), `policy/` (1 PDF), `_setup/` |
| Cloud SQL | `hr-ops`, database `hris`, users `postgres` and `bq_reader` |
| Datasets | `bronze_hr` (filled), `silver_hr`, `gold_hr` (empty until POC 2) |
| Connections | `asia-south1.hr-ops-conn`, `asia-south1.lake-conn` |
| Bronze tables | `hris__employees`, `hris__departments`, `badge__events`, `policy__documents` |
| Helper objects | `ext_badge_files` (external table), `ext_policy_files` (object table), `gemini` (remote model) |

---

## Part D: teardown (after Prompt as Pipeline)

Until Prompt as Pipeline has run, **pause instead**: `gcloud sql instances patch $SQL_INSTANCE --activation-policy=NEVER`. It needs Bronze and the pipeline's Gold. When everything is done:

```bash
gcloud config unset auth/impersonate_service_account
gcloud storage ls --project=$PROJECT_ID; bq ls --project_id=$PROJECT_ID     # list first, then confirm

gcloud sql instances delete $SQL_INSTANCE --quiet
for D in bronze_hr silver_hr gold_hr ops_hr; do bq rm -r -f -d ${PROJECT_ID}:$D; done
bq rm -f --connection ${PROJECT_ID}.${REGION}.hr-ops-conn
bq rm -f --connection ${PROJECT_ID}.${REGION}.lake-conn
gcloud storage rm -r gs://$BUCKET

# or remove everything at once (the project can be restored for 30 days)
# gcloud projects delete $PROJECT_ID
```
Keep `poc/` (the prompts and the pipeline the agent built) and `records/` in git. They are the deliverables.

---

*Previous: [POC Plan](03-poc-plan.md) · Next: [Standards](05-standards.md)*
