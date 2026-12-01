---
title: Implementation Plan
nav_order: 9
---

# Implementation Plan: POC 1 and POC 2

> **What this is:** the order of work for delivering what's planned: who does each part, what it leaves behind, and how we know it's done. The prompts themselves are in the [POC Plan](03-poc-plan.md) and [POC 1 Prompts](06-poc1-prompts.md); the commands are in the [Setup Runbook](04-setup-runbook.md).

## Decisions (1 Dec 2026)

| # | Decision | Why |
|---|---|---|
| 1 | **POC 2 is delivered now as Pipeline as Prompt (POC 2a).** Prompts build a dbt pipeline for Silver and Gold. | It leaves a pipeline the team can reuse, and its Gold table becomes the benchmark for everything after it. |
| 2 | **The pipeline runs on command.** One command, `bash pipeline/run.sh`, refreshes Bronze, Silver and Gold. There is no schedule. | No scheduler to pay for or run. A scheduler added later calls the same command, so nothing is rewritten. |
| 3 | **Prompt as Pipeline (POC 2b) comes later**, after POC 2a is signed off. Its prompt and folders are ready in `prompt-as-pipeline/`. | 2b is scored against 2a's Gold table, so 2a must exist first. 2b also needs an HR lead to take part. |
| 4 | **The coding agent works at build time only.** When the command runs, only saved code runs: SQL files and dbt models. | That is what makes the result repeatable and auditable. The one model call left at run time is Gemini reading a *new* policy PDF, and only when one arrives. |
| 5 | **Everything runs as the `dak-pipeline` service account, by impersonation.** dbt uses OAuth with impersonation, not a key file. | Least privilege, with no secrets on disk. |

---

## 1. What "on command" means

```
  BUILD: once, by prompts                       RUN: any time, by one command
  ───────────────────────                       ─────────────────────────────
  Engineer ⇄ Claude Code + Data Agent Kit       bash pipeline/run.sh
        │                                            │
        │ writes and tests                           ├─ 1. Bronze: the incremental loads in pipeline/ingest/
        ▼                                            ├─ 2. dbt source freshness
  pipeline/ingest/*.sql      (POC 1)  ─────────────► ├─ 3. dbt build: Silver, Gold, every test
  pipeline/dbt/hr_attendance (POC 2a) ─────────────► └─ 4. one summary line → records/pipeline-runs.md
  pipeline/run.sh            (POC 2a.6)
```

- **Who triggers it:** an engineer runs it in Git Bash or Cloud Shell. Or they tell the agent "run the pipeline", and the agent runs the command exactly as saved, without changing any code.
- **Safe to repeat:** running it twice adds no Bronze rows and leaves Gold unchanged.
- **Stops on failure:** the script stops at the first failed step. If a dbt test fails, the models that depend on it are skipped and the run reports the failure.
- **Leaves a trail:** every run appends one line to `records/pipeline-runs.md`: when it ran, Bronze rows added per table, the dbt result, and the compliant and non-compliant counts.
- **Later:** a scheduler (Cloud Scheduler with a Cloud Run job, or Composer) calls the same command. That is a next-stage item, not part of this POC.

---

## 2. Phases at a glance

| Phase | What | Plan steps | Who | Time | Status |
|---|---|---|---|---|---|
| 0 | Ready the tools and the project | Runbook A, B | You | 30 min | Source systems live since 29 Nov 2026; check the rest |
| 1 | **POC 1:** sources → Bronze | 1.1–1.9 | You prompt; the agent builds | 2–3 h | Next |
| 2 | **POC 2a build:** Bronze → Silver → Gold with dbt | 2a.1–2a.5 | You prompt; the agent builds; HR approves the rules | 2–3 h | After phase 1 |
| 3 | **Run on command:** one command refreshes everything | 2a.6 | You prompt; the agent writes the script | 1 h | After phase 2 |
| 4 | **Prove and answer:** score against the answer key | 2a.7 | You | 1 h | After phase 3 |
| 5 | **Report and pause** | — | You, with the agent drafting | 30 min | After phase 4 |
| Later | **POC 2b:** Prompt as Pipeline | 2b.1–2b.2 | HR lead prompts; you watch | Half a day | After 2a sign-off |

**Suggested timing:** phases 0–1 on day 1; phases 2–5 on day 2. Fill the evidence log (`records/evidence-log.md` in the POC repository) as you go, not at the end.

---

## 3. Phase 0: ready the tools and the project

Done already (29 Nov 2026): Cloud SQL `hr-ops` with 8 departments and 200 employees, bucket `eie-gcp-raw` with 30 badge files and the policy PDF, and the `dak-pipeline` service account.

Check before phase 1:
- [ ] `gcloud --version` and `bq version` work in Git Bash
- [ ] In Claude Code, `/mcp` shows the Data Agent Kit BigQuery servers as connected
- [ ] Impersonation works: `gcloud config get-value auth/impersonate_service_account` shows `dak-pipeline@eie-gcp.iam.gserviceaccount.com`
- [ ] Cloud SQL is running: `gcloud sql instances patch hr-ops --activation-policy=ALWAYS`
- [ ] The answer key is at `../eie-gcp-answer-key/`, outside the project
- [ ] The $10 budget alert exists

Check before phase 2:
- [ ] Python 3.11 or later, then `pip install dbt-bigquery`, then `dbt --version`

---

## 4. Phase 1: POC 1, sources → Bronze

**How:** paste the [POC 1 Prompts](06-poc1-prompts.md) one at a time, in a Claude Code session opened in `eie-gcp-poc/`.

**One thing to watch for phase 3:** each load must be a script that can run at any time. The first run copies everything; later runs bring only what's new. The POC 1 prompts already ask for this. If the agent mixes one-time setup into a load script, ask it to move the setup into `00_setup_bigquery.sh`.

**Leaves behind:**

| File | What |
|---|---|
| `pipeline/ingest/00_setup_bigquery.sh` | Datasets and connections: run once |
| `pipeline/ingest/hris__departments.sql`, `hris__employees.sql`, `badge__events.sql`, `policy__documents.sql` | The re-runnable loads that `run.sh` will call |
| `records/requirements.md`, `source_inventory.md`, `design.md`, `reconciliation.md`, `poc1-summary.md` | The working documents |

**Done when:** the "POC 1 is done when" list in the [POC Plan](03-poc-plan.md) is ticked.

---

## 5. Phase 2: POC 2a build, Bronze → Silver → Gold

**How:** prompts 2a.1–2a.5 in the [POC Plan](03-poc-plan.md), in a fresh session.

| Step | What the agent builds | Your decision point |
|---|---|---|
| 2a.1 | The dbt project `pipeline/dbt/hr_attendance/` and its profile (OAuth, impersonating `dak-pipeline`) | Approve the project layout |
| 2a.2 | Silver: `stg_*`, `int_attendance_events`, `quarantine_badge_events` | Check the dedupe and time-zone logic |
| 2a.2 | `seeds/policy_rules.csv`, proposed from the PDF | **You and HR approve the rules** before Gold uses them |
| 2a.3 | Gold: `dim_employee`, `fct_daily_attendance`, `attendance_compliance` | No hard-coded thresholds |
| 2a.4 | Tests on every layer | Every failure fixed and explained |
| 2a.5 | Docs, lineage, PII tags | Lineage reaches all three sources |

**Done when:** `dbt build` passes, and `gold_hr.attendance_compliance` uses all three sources.

---

## 6. Phase 3: run on command

**Prompt 2a.6a, write the command:**

> Make the whole pipeline runnable on command, with no prompt and no schedule. Write pipeline/run.sh (bash, stop at the first error) that, as the dak-pipeline service account, runs the Bronze loads saved in pipeline/ingest/ in order (departments, employees, badge events, policy documents), then dbt source freshness, then dbt build for hr_attendance. At the end, print the rows each Bronze table gained, the dbt result, and the compliant and non-compliant counts from gold_hr.attendance_compliance, and append them as one line to records/pipeline-runs.md. Use only the code already in pipeline/; don't change any model or load. Show me the script before you run it.

**Prompt 2a.6b, prove it:**

> Prove the command works. Run pipeline/run.sh twice: the second run should add nothing to Bronze and leave Gold unchanged; show me how you checked. Then drop silver_hr and gold_hr tables only, run it once more, and show that Gold comes back row for row the same. Add a "Run on command" section to records/reconciliation.md.

**What to check:**
- The script only calls files that already exist in `pipeline/`; no new logic is hidden in it.
- The second run adds 0 rows to every Bronze table, and Gold is unchanged.
- After the rebuild, Gold matches the previous Gold exactly (compared both ways with `EXCEPT DISTINCT`).
- `records/pipeline-runs.md` has one line per run.

---

## 7. Phase 4: prove and answer

1. **Answer the business question** with prompt 2a.7 in the [POC Plan](03-poc-plan.md): who was not compliant in October, by department, and why. It uses only `gold_hr`.
2. **Score it yourself, outside the agent's session:** compare `gold_hr.attendance_compliance` with the answer key, covering in-scope headcount, the non-compliant list and the reason for each. Compare the data-quality issues the agent handled with the issue list in the key.
3. Record the result in the evidence log's "Matches answer key?" column.

---

## 8. Phase 5: report and pause

- **Summary:** ask the agent for `records/poc2-summary.md`, one page for the architects: what was built, the run command, the test results, the answer-key match, time, interventions and cost.
- **Evidence log:** total time, prompts and interventions, with the traditional estimate (3–5 days) next to it.
- **Pause rather than tear down, until POC 2b is done:** stop Cloud SQL (`--activation-policy=NEVER`). BigQuery and Cloud Storage at this size cost cents a month. POC 2b needs Bronze and POC 2a's Gold to still be there.
- **Commit** `pipeline/` and `records/`. They are the deliverables.

---

## 9. Later: POC 2b, Prompt as Pipeline

**Start when:**
- [ ] POC 2a is signed off, so its Gold table is the benchmark
- [ ] An HR lead is available for about an hour
- [ ] Access is set up: the HR lead's account can read `bronze_hr`, write `gold_hr` only, and run BigQuery jobs
- [ ] Cloud SQL can stay stopped: 2b reads only Bronze

**Then:** follow [POC 2b · Prompt as Pipeline](07-prompt-as-pipeline.md). The HR lead runs the prompt twice (2b.1, 2b.2). You compare `gold_hr.attendance_compliance_by_prompt` with POC 2a's Gold and with the answer key, then tear everything down.

---

## 10. Risks and fallbacks

| Risk | Fallback | Record it in |
|---|---|---|
| A DAK skill or connector doesn't cover a step | The agent uses `gcloud`, `bq` or `dbt` directly | Evidence log |
| Gemini can't extract the PDF text | Document AI (`ML.PROCESS_DOCUMENT`), with your approval | Evidence log |
| The agent cleans data in Bronze | Stop it: Bronze stays an exact copy (see the nudges in [POC 1 Prompts](06-poc1-prompts.md)) | Interventions |
| A load script isn't safe to re-run | Fix it in phase 1; `run.sh` depends on it | `reconciliation.md` |
| dbt can't authenticate | Re-run `gcloud auth application-default login --impersonate-service-account=…`; no key files | Evidence log |
| Cost creeps up | Budget alert at $10; every query is dry-run first; stop Cloud SQL between sessions | GCP cost column |

---

## 11. Deliverables checklist

| Phase | In git |
|---|---|
| 1 | `pipeline/ingest/` (setup script and four loads), `records/requirements.md`, `source_inventory.md`, `design.md`, `reconciliation.md`, `poc1-summary.md` |
| 2 | `pipeline/dbt/hr_attendance/` (models, seed, tests, docs) |
| 3 | `pipeline/run.sh`, `records/pipeline-runs.md`, the "Run on command" section of `reconciliation.md` |
| 4–5 | `records/poc2-summary.md`, the completed `records/evidence-log.md` |
| Later | `prompt-as-pipeline/runs/` (one record per 2b run) |

---

*Previous: [POC 2b · Prompt as Pipeline](07-prompt-as-pipeline.md) · Back to [The full story](story.md)*
