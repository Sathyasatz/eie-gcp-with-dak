---
title: Proposal
nav_order: 0
---

# Proposal: Build GCP Data Pipelines with Pipeline as Prompt

> **For:** solution and data architects. **From:** the EIE Pitcrew, GCP. **Status:** for decision, December 2026. **Reading time:** 10 minutes.

**In one sentence:** an engineer writes one expert brief, an AI coding agent with Google's Data Agent Kit builds a complete, standard data pipeline from it once, and from then on the pipeline runs on its own with no AI. The first half is built and verified; we ask for three decisions to finish and judge it.

---

## 1. The decisions we are asking for

| # | Decision | What it costs | When |
|---|---|---|---|
| 1 | **Approve POC 2:** the agent finishes the same pipeline: Silver, Gold, tests and the run command | About 4 hours of one engineer; under $5 of GCP | Now |
| 2 | **Agree the pass bar** (section 7) that would make Pipeline as Prompt a standard Pitcrew method for GCP builds | One review meeting | With decision 1 |
| 3 | **Approve the Prompt as Pipeline trial:** one HR lead asks for the same answer in one plain-language prompt, scored against the pipeline | About 1 hour of one HR lead | After POC 2 passes |

---

## 2. Why this matters

- **Pipelines take days to build by hand.** For a scope like this one (three sources, medallion layers, tests, docs), a typical engineer estimate is 3–5 days.
- **The tooling is now ready.** Google's Data Agent Kit, generally available since 1 October 2026 and free, gives coding agents such as Claude Code 41 GCP data-engineering skills and 13 remote MCP tool servers: the know-how and the hands.
- **Trust is the real question.** An AI that writes the answer every time is hard to audit. This method keeps the AI at build time only: what runs every day is plain code in git, reviewed and tested.

---

## 3. What we propose

**Pipeline as Prompt** is a way of working, not a tool. It rests on three files and four human checkpoints.

| Part | What it is | Why it matters |
|---|---|---|
| `PROMPT.md` | One brief, written like a senior data engineer's: business need, sources, architecture decisions, engineering standards, folder layout, and what "done" means | The agent gets an expert specification, not a vague wish |
| `AGENTS.md` | Standing rules the agent loads automatically: plan first, dry-run every query, Bronze is an exact copy, every load re-runnable, no secrets, label everything, report failures | Guardrails hold on every run without repeating them |
| Standards page | Naming, layers, audit columns, security and cost rules | Every build looks the same, whoever (or whatever) builds it |
| Four checkpoints | The agent stops for approval at: the design, Bronze reconciled, the policy rules, the finished pipeline | The engineer decides; the agent builds |

**The result:** a pipeline folder the engineer did not write: configuration, ingest SQL, a dbt project, tests, documentation and `./run.sh`. After the build, the pipeline runs day by day with one command, and a scheduler can call that same command later.

---

## 4. Evidence so far: POC 1 (2 December 2026)

POC 1 is the first half of the pipeline: three different kinds of source copied, unchanged, into BigQuery Bronze.

| Check | Result |
|---|---|
| HR database (Cloud SQL): departments, employees | 8 and 200 rows, all matching the source |
| Badge files (Cloud Storage, JSON) | 30 files, 5,820 lines, all matching, every line kept byte for byte |
| Policy document (PDF) | 1 version, full text matching the PDF word for word |
| Running every load a second time | 0 rows added |
| Data-quality issues found while profiling | 12, each with a count and a plan for where it is handled |
| Engineer interventions | 1: choosing the PDF fallback described below |
| Cost | About 12 MB of BigQuery processing, inside the free tier: $0 |

**What did not go to plan, stated plainly:**
- The agent first planned to read the PDF with Gemini in BigQuery, which is blocked on a free-trial billing account. It now reads the PDF's text layer with **pypdf**, an open-source library, at no cost.
- Creating BigQuery connections needs admin rights the pipeline's identity should not have. That became a one-time setup step run by the engineer.
- The agent hit and fixed three bugs in its own scripts; the failed runs stay in the run log.
- Profiling was not a blind test (the session had seen part of the data generator), and times per checkpoint were not recorded. Both are fixed for POC 2.

---

## 5. How the pipeline works

![Architecture: three sources flow into Bronze (POC 1), then Silver and Gold with dbt (POC 2); ./run.sh runs it all](assets/architecture.png)

| Layer | What it holds | Rule |
|---|---|---|
| **Bronze** (`bronze_hr`) | An exact copy of each source, with audit columns | Never cleaned; append-only; every load incremental and safe to re-run |
| **Silver** (`silver_hr`) | Clean, typed, deduplicated data, swipes matched to people | Bad rows kept in a quarantine table with a reason, never dropped |
| **Gold** (`gold_hr`) | The answer: one row per employee per month, compliant or not, and why | Business rules live only here; thresholds come from rules HR approved |
| **Ops** (`ops_hr`) | Every file loaded and every step of every run | The audit trail for operations |

**Services:** Cloud SQL, Cloud Storage and BigQuery, plus dbt and pypdf. Nothing is always on except the source database, and no scheduler is needed for the POC.

---

## 6. Why it can be trusted

- **The AI proposes, a person approves, code applies.** The design, the extracted policy text and the policy rules are all checked by a person before use. Gold never depends on a model's answer at run time.
- **Least privilege.** The pipeline runs as its own service account by impersonation, with no key files. It reads the database through a read-only user and cannot create connections or grant access.
- **No secrets in files.** Passwords are typed at a prompt and stored only inside the BigQuery connection.
- **Personal data is known and tagged.** Names and emails are marked as personal data; in POC 2, policy tags restrict them to an HR group. All data in the POC is synthetic.
- **Everything is traceable.** Every Bronze row records its source, file, load time and batch; every run is logged; all code and decisions are in git.

---

## 7. The pass bar

If POC 2 meets every line below, we propose Pipeline as Prompt as a standard Pitcrew method for GCP builds.

| Criterion | Measured by |
|---|---|
| A complete pipeline from one prompt | Sources → Bronze → Silver → Gold, tests, docs and `./run.sh`, all written by the agent |
| Correct | Gold matches an answer key prepared in advance and kept out of the agent's reach |
| Tested | `dbt build` passes; every data issue found in profiling is handled or quarantined |
| Runs day by day with no AI | A second run changes nothing; after the sources change, only the changes arrive; a full refresh gives the same Gold |
| Handed over | A second engineer runs it from its `README.md` without help |
| Fast | Under one working day from the prompt to a verified pipeline, against 3–5 days by hand |
| Cheap | Under $5 of GCP for the whole POC |
| Honest | Every intervention recorded with its reason |

---

## 8. Risks and how we handle them

| Risk | Mitigation |
|---|---|
| The agent builds something different each time | Fixed standards, an approved design and the same checks at every checkpoint; differences are reviewed, not trusted |
| A load misses deletes or back-dated changes | Reconciliation compares key counts; streaming change capture is the long-term option |
| A scanned PDF has no text layer for pypdf | The load stops with a clear message; an OCR service would be needed |
| Results look better than they are | Synthetic, small data, stated as such; blind profiling and timed checkpoints in POC 2 |

---

## 9. What happens after each decision

1. **POC 2** runs from the same prompt: policy rules approved with HR, the dbt project built and tested, `./run.sh` proven day by day, Gold scored against the answer key.
2. **Review against the pass bar.** We bring the evidence log, the pipeline and the answer-key score.
3. **Prompt as Pipeline trial**, if approved: an HR lead's one prompt, run twice, compared with the pipeline's Gold.

---

**Read more:** [the presentation](index.html) · [the full story](story.md) · [the build prompt and checkpoints](06-pipeline-as-prompt.md) · [POC plan](03-poc-plan.md) · [standards](05-standards.md)
