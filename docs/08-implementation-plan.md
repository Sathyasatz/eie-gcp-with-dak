---
title: Implementation Plan
nav_order: 9
---

# Implementation Plan

> **What this is:** the order of work, who does each part, what it leaves behind, and how we know it's done. The prompt and the checks are on [Pipeline as Prompt](06-pipeline-as-prompt.md); the commands are in the [Setup Runbook](04-setup-runbook.md).

## Decisions (1 Dec 2026)

| # | Decision | Why |
|---|---|---|
| 1 | **Pipeline as Prompt means one complete pipeline, built once by the AI from one prompt.** It goes from the sources to Bronze, Silver and Gold, with tests, docs and one run command. | That is what a data engineering team delivers. The AI's job is to build it to expert standard, once. |
| 2 | **After the build, the pipeline runs day by day, whenever needed, with no AI:** `./run.sh`. There is no scheduler yet. | It's repeatable and auditable, and costs nothing to keep. A scheduler can call the same command later without changes. |
| 3 | **POC 1 and POC 2 are the two stages of that one build:** POC 1 is sources → Bronze, and POC 2 is Bronze → Silver → Gold. | Each stage gets its own proof and its own checkpoint. |
| 4 | **Each mode starts from one prompt only.** `poc/pipeline-as-prompt/` and `poc/prompt-as-pipeline/` each hold just `PROMPT.md`. | Whatever exists beyond the prompt was built by the agent, so the POC measures the agent, not us. |
| 5 | **Prompt as Pipeline comes later,** after the build is signed off. | It is scored against the pipeline's Gold table, so that table must exist first. |
| 6 | **Everything runs as `dak-pipeline` by impersonation;** dbt uses OAuth with impersonation. | Least privilege, and no secrets on disk. |

---

## 1. Phases at a glance

| Phase | What | Who | Time | Status |
|---|---|---|---|---|
| 0 | Ready the tools and the project | You | 30 min | ✅ Done |
| 1 | **POC 1:** paste the prompt; the agent profiles, designs (checkpoint 1), and builds and reconciles Bronze (checkpoint 2) | Agent builds; you approve | 2–3 h | ✅ Done 2 Dec 2026 (branch `poc1-reference`) |
| 2 | **POC 2:** the agent proposes the rules (checkpoint 3), builds dbt Silver and Gold, writes `run.sh` and proves the day-by-day run (checkpoint 4) | Agent builds; you and HR approve | 3–4 h | **Next** |
| 3 | **Score and report:** compare Gold with the answer key; complete the evidence log | You | 1 h | After phase 2 |
| 4 | **Operate:** run `./run.sh` whenever the data is needed | Anyone | Minutes | From then on |
| Later | **Prompt as Pipeline:** the HR prompt, run twice | HR lead; you watch | Half a day | After sign-off |

**Suggested timing:** phases 0–1 on day 1; phases 2–3 on day 2. Fill the evidence log (`records/evidence-log.md` in the POC repository) at every checkpoint, not at the end.

---

## 2. Phase 0: ready the tools and the project

Already done (29 Nov 2026): Cloud SQL `hr-ops` with 8 departments and 200 employees, bucket `eie-gcp-raw` with 30 badge files and the policy PDF, and the `dak-pipeline` service account.

- [ ] `gcloud --version` and `bq version` work in Git Bash
- [ ] Python 3.11 or later, then `pip install dbt-bigquery`, then `dbt --version`
- [ ] In Claude Code, `/mcp` shows the Data Agent Kit BigQuery servers as connected
- [ ] Impersonation is on: `gcloud config get-value auth/impersonate_service_account` shows `dak-pipeline@eie-gcp.iam.gserviceaccount.com`
- [ ] Cloud SQL is running: `gcloud sql instances patch hr-ops --activation-policy=ALWAYS`
- [ ] The answer key is at `../eie-gcp-answer-key/`, outside the project
- [ ] The $10 budget alert exists
- [ ] `poc/pipeline-as-prompt/` contains only `PROMPT.md`

---

## POC 1 result (2 Dec 2026)

All reconciliation checks matched (8 / 200 / 5,820 lines from 30 files / 1 PDF), and the final second run added 0 rows. Gemini was blocked on the free trial, so the PDF was read with pypdf. The build is kept on the branch `poc1-reference`; `main` keeps only the prompt. Details: [Pipeline as Prompt](06-pipeline-as-prompt.md#poc-1-result-2-dec-2026).

**Before POC 2:** decide whether to continue from the reference build (check out the branch, so Bronze's code is in place) or run the whole prompt again from a clean `main`. The POC 2 day-by-day test needs `run.sh` to call the POC 1 loads.

---

## 3. Phases 1–2: the build

Open Claude Code in `eie-gcp-poc/` and paste `poc/pipeline-as-prompt/PROMPT.md`. The agent stops at four checkpoints:

| Checkpoint | Stage | You decide | Evidence |
|---|---|---|---|
| 1 · Design | POC 1 | Approve or correct `docs/design.md` | Number of data-quality issues found |
| 2 · Bronze reconciled | POC 1 | Accept the counts and the extracted policy text | Counts, re-run adds 0 |
| 3 · Policy rules | POC 2 | Approve `policy_rules.csv` with HR | Rules found, out of 3 |
| 4 · Pipeline finished | POC 2 | Accept the run proof and the answer | `dbt build` result, re-run, day-by-day test, full refresh |

What to check at each one, and what to say if it gets stuck: [Pipeline as Prompt](06-pipeline-as-prompt.md).

**Leaves behind, in `poc/pipeline-as-prompt/`:**

| Path | What |
|---|---|
| `README.md` | What the pipeline does, how to run it, how to recover |
| `run.sh` | The one command: ingest → `dbt source freshness` → `dbt build` → run log |
| `config/pipeline.env` | Project, region, datasets; no secrets |
| `ingest/` | `00_setup.sh` (once), and one re-runnable load per source |
| `dbt/hr_attendance/` | Silver, Gold, the approved seed, tests, docs |
| `docs/` | `source_inventory.md`, `design.md`, `reconciliation.md`, `summary.md` |

---

## 4. Phase 3: score and report

1. **Score Gold yourself, outside the agent's session.** Compare `gold_hr.attendance_compliance` with the answer key: in-scope headcount, the non-compliant list and each reason. Compare the data-quality issues the agent found with the key's list.
2. **Complete the evidence log:** time, interventions and cost per checkpoint, against the traditional estimate of 3–5 days.
3. **Pause, don't tear down,** until Prompt as Pipeline has run: stop Cloud SQL with `--activation-policy=NEVER`.
4. **Commit** `poc/` and `records/`.

---

## 5. Phase 4: operate, day by day

```bash
cd eie-gcp-poc/poc/pipeline-as-prompt
./run.sh                   # only what's new: sources → Bronze → Silver → Gold, with tests
./run.sh --full-refresh    # rebuild everything from the sources
```

- No prompt, no agent: plain code in git.
- Safe to repeat: a second run changes nothing.
- A failed step stops the run, and the failure shows in `ops_hr.pipeline_runs`.
- **Next stage:** a scheduler calls the same command; CI runs `dbt build` on every change.

---

## 6. Later: Prompt as Pipeline

**Start when:**
- [ ] The build is signed off, so its Gold table is the benchmark
- [ ] An HR lead is available for about an hour
- [ ] Their account can read `bronze_hr`, write `gold_hr` only, and run BigQuery jobs

**Then:** follow [Prompt as Pipeline](07-prompt-as-pipeline.md). Run the prompt twice. Compare both runs with the pipeline's Gold and the answer key, then tear everything down.

---

## 7. Risks and fallbacks

| Risk | Fallback | Record it in |
|---|---|---|
| A DAK skill or connector doesn't cover a step | The agent uses `gcloud`, `bq` or `dbt` directly | Evidence log |
| Gemini can't extract the PDF text | **Happened in POC 1:** Gemini is blocked on the free-trial billing account. Fallback in use: pypdf reads the text layer locally (`POLICY_EXTRACTOR=pypdf`); a scanned PDF would need Gemini or Document AI on a paid account | Evidence log |
| The agent cleans data in Bronze, or hard-codes a threshold | Stop it (see the nudges on [Pipeline as Prompt](06-pipeline-as-prompt.md)) | Interventions |
| It runs SQL in the console but doesn't save it | Ask for it to be saved and called from `run.sh` | Interventions |
| dbt can't authenticate | Re-run `gcloud auth application-default login --impersonate-service-account=…`; no key files | Evidence log |
| Cost creeps up | Budget alert at $10; every query is dry-run first; stop Cloud SQL between sessions | GCP cost column |

---

*Previous: [Prompt as Pipeline](07-prompt-as-pipeline.md) · Back to [The full story](story.md)*
