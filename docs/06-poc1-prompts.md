---
title: POC 1 Prompts
nav_order: 7
---

# POC 1 Prompts: Sources to Bronze

> **For:** the engineer running POC 1, once setup is done (Data Agent Kit installed, gcloud signed in, sample data loaded into Cloud SQL and Cloud Storage). The prompts are written the way you'd brief a colleague: plain sentences, saying what you want and why. The standing rules (standards, plan first, dry-run, no secrets, Bronze is an exact copy) live in `AGENTS.md`, which Claude Code loads automatically, so the prompts don't repeat them.

**How to use:** start Claude Code inside `eie-gcp-poc/`. Paste one prompt, read the plan it shows you, say "go ahead" (or correct it), then check the result against the **What to check** note. Fill your evidence-log row and commit before moving on.

---

## 1.0 Check everything is ready

> Before we start, can you check everything's ready? Tell me which GCP project and account you're using, whether you're acting as the dak-pipeline service account, and which Data Agent Kit tools you can reach. Then check the sources are there: the hris database in Cloud SQL with its two tables, and the badge files and policy PDF in the raw bucket. Just look, don't change anything, and tell me if anything's missing.

**What to check:** 8 departments, 200 employees, 30 badge folders, 1 PDF, and nothing reported missing.

---

## 1.1 Write down the requirement

> Help me write down what this POC is for. In the end we want to answer one question: which employees didn't meet the attendance policy last month, and why. HR leads will look at it once a month, and our Decision Copilot will use it too. Data should load daily. Everything is synthetic, but treat names and emails as personal data. Put it in records/requirements.md. Half a page is plenty.

**What to check:** it reads like your requirement, not the agent's guess. Edit it if not.

---

## 1.3 Get to know the sources

> I'd like to understand the source data before we copy anything. Look at the two Cloud SQL tables, the badge files and the policy PDF where they are, and tell me what you find: how much data there is, what the columns look like, what could serve as a key, nulls, duplicates, odd formats, anything that looks like personal data, and how well the badge events match up with employees. Write it up in records/source_inventory.md and finish with a list of data quality problems, each with a count.

**What to check:** count the problems it found. Write that number in the evidence log, then compare it with the answer key afterwards.

---

## 1.4 Design Bronze before building it

> Now let's design the Bronze layer before we build anything. For each source, tell me which table it lands in, what the columns and types will be, how a load finds new data next time, and how we make sure that running it twice never duplicates anything. Think through what happens if a load fails halfway, or if a change arrives late. Put it in records/design.md, and don't create anything yet: I want to review it first.

**What to check:** this is **your** judgement step. Read the design and push back on anything that changes source values, auto-detects types for the files, or can't prove a re-run adds nothing.

---

## 1.5a Set up BigQuery

> The design looks good. Please set up BigQuery for it: the three datasets, a connection to the Cloud SQL database using the read-only bq_reader user, and a connection we can use for the files and for Gemini. Ask me for the bq_reader password when you need it, and don't save it anywhere. Keep the commands in pipeline/ingest/00_setup_bigquery.sh so we can rebuild all this later. When you're done, prove the Cloud SQL connection works by counting the employees through it.

**What to check:** the datasets and connections exist with labels, and the count through the connection is 200.

---

## 1.5b Bring the HR database into Bronze

> Let's bring the HR database into Bronze. I want one script per table that I can run at any time. The first run copies everything; after that, a run only picks up rows that changed since last time (use updated_at), and running it twice in a row must never add duplicates. Keep the values exactly as they are in the source. Run it, then run it again straight away so we can see the second run adds nothing.

**What to check:** 200 employees and 8 departments; the second run adds 0; the scripts are in `pipeline/ingest/`.

---

## 1.6 Bring the badge files into Bronze

> Next, the badge files. Load every daily file into Bronze exactly as it is. Keep every field as text, plus the original line, because the timestamps aren't consistent and we'll sort that out in Silver later. Remember which file each row came from, so a later run only loads files we haven't seen. If there are duplicates inside the files, leave them: that's how the source sent them. Run it twice to show the second run does nothing.

**What to check:** 5,820 rows from 30 distinct files; the second run adds 0; no cleaning happened.

---

## 1.7 Bring the policy PDF into Bronze

> Now the policy PDF. I want its full text in Bronze: not a summary, the whole thing with its section numbers, extracted with Gemini through BigQuery. Keep track of which version of the file we've already read, so running it again doesn't add it twice but a changed PDF would come in. Show me the text when you're done; I'll compare it with the PDF myself. If BigQuery can't do the extraction, stop and tell me why before you try anything else.

**What to check:** open the PDF next to the text. Both pages should be there, with sections 2.1–2.5 intact. A re-run adds 0.

---

## 1.8a Prove Bronze matches the sources

> Can you prove Bronze matches the sources? Compare the counts table by table, file by file, and for the PDF. Then run all four loads again and show me that none of them adds anything. Write it up in records/reconciliation.md.

**What to check:** every line matches, and every re-run adds 0.

---

## 1.8b Test the incremental loads

**First, you change the sources** (as yourself, with impersonation off):

```bash
gcloud config unset auth/impersonate_service_account
gcloud storage cp eie-gcp-poc/sample-data/incremental/cloudsql/incremental.sql gs://eie-gcp-raw/_setup/cloudsql/
gcloud sql import sql hr-ops gs://eie-gcp-raw/_setup/cloudsql/incremental.sql --database=hris --user=postgres --quiet
gcloud storage cp -r eie-gcp-poc/sample-data/incremental/gcs/badge/dt=2026-10-31 gs://eie-gcp-raw/badge/
gcloud config set auth/impersonate_service_account dak-pipeline@eie-gcp.iam.gserviceaccount.com
```

Then, without telling the agent what you changed:

> I've just changed some things in the sources. Run all the loads again and tell me exactly what came in, and why each row qualified. Then run them once more to show nothing else arrives. Add an "Incremental test" section to records/reconciliation.md.

**What to check:** it should find, on its own, 4 employee rows (3 new hires and a new version of E1043), 13 badge rows from 31 October, and nothing else. The final re-run adds 0.

---

## 1.9 Wrap up POC 1

> Let's wrap up POC 1. Write a one-page summary for our architects in records/poc1-summary.md: what we built, the Bronze tables with their row counts, how each source loads incrementally and stays safe to re-run, what we proved, and what we'd still need for production. Then suggest what I should write in the evidence log for today.

---

## Bonus: a quick question on Bronze

> Quick question, and please don't create anything to answer it: using what's in Bronze, how many people badged in at each office each week in October, and how many badge-ins came from badges that don't belong to any employee?

**What to check:** it answers with a query and creates nothing. Note how long it took. That's your evidence for answering an ad-hoc question straight from consolidated data.

For **Prompt as Pipeline**, where one prompt goes from the sources to a Gold table with no pipeline built, see [Prompt as Pipeline](07-prompt-as-pipeline.md).

---

## Optional: POC 1 in one prompt ("Pipeline as Prompt")

For a live demo to the architects, after you've done it step by step once, try the whole of POC 1 as a single brief:

> We need the HR attendance data consolidated in BigQuery. The sources are the hris database in Cloud SQL, the daily badge files and the attendance policy PDF in our raw bucket. Land all of it in Bronze exactly as it comes, the PDF as its full text, so we can query everything in one place. Every load should pick up only what's new since the last run, and running any load twice must never duplicate anything. Profile the sources first, show me your design before building, keep all the code in the repo, and finish by proving the counts match the sources. Check with me before you create anything.

Compare the time and the number of interventions with your step-by-step run. That comparison is a strong slide for "Pipeline as Prompt".

---

## If the agent gets stuck

Say it the way you'd help a colleague:

| What's happening | What to say |
|---|---|
| It can't get the "since last time" filter into the Cloud SQL query | "You can build the inner query as text with the latest updated_at from Bronze, then run it with EXECUTE IMMEDIATE." |
| Loading the badge files fails on the timestamps | "Don't let BigQuery guess the types. Read every field as text; Silver will parse them." |
| It hits permission errors on the PDF or Gemini | "Check that the files-and-Gemini connection's service account can read the bucket and use Vertex AI." |
| The Cloud SQL connection won't connect | "Check the connection uses bq_reader and that its service account has the Cloud SQL Client role." |
| It starts cleaning data in Bronze | "Let's not. Bronze stays an exact copy; cleaning is for Silver in POC 2." |

Each of these counts as one **intervention** in the evidence log. Write down which one you used and why.

---

*Previous: [Standards](05-standards.md) · Plan: [POC Plan](03-poc-plan.md)*
