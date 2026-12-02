---
title: "Article: One Prompt, One Pipeline"
nav_order: 11
---

# One Prompt, One Data Pipeline: What Happened When an AI Agent Built Ours on Google Cloud

*An engineer's notes on "Pipeline as Prompt": using Claude Code with Google's Data Agent Kit to build a standard data pipeline once, and then running it with no AI at all.*

---

Most talk about AI and data engineering ends in one of two places. Either the AI writes a query every time someone asks a question, or it suggests snippets while a person does the real work. I wanted to test a third option.

**What if one well-written prompt could produce a complete, production-standard pipeline, and then the AI got out of the way?**

We call it **Pipeline as Prompt**. The prompt builds the pipeline once. After that, the pipeline runs day by day as plain code in git, with no model involved. This is the story of the first half of that experiment.

## The setup

The use case is deliberately ordinary, because ordinary is where pipelines spend their lives. An HR team wants to know, each month, **which employees didn't meet the office-attendance policy, and why.** Answering it means joining three very different sources:

- an **HR database** in Cloud SQL (PostgreSQL): 200 employees, 8 departments
- **badge-swipe exports** in Cloud Storage: one JSON file a day, 5,820 lines for October
- the **attendance policy** itself, a 2-page PDF where the rules are written as prose

All of it is synthetic, and it was seeded with the problems real data has: repeated events, two timestamp formats, unknown badges, untrimmed names, an email in the wrong case.

The tools: **Claude Code** as the coding agent, with **Google's Data Agent Kit**, a free plugin (generally available since October 2026). It gives the agent 41 GCP data-engineering skills and 13 remote MCP tool servers for BigQuery, Cloud SQL, Cloud Storage and more. The skills are the know-how; the tools are the hands.

## The prompt is a brief, not a wish

The first lesson came before any code ran. A prompt like *"build me a pipeline for HR data"* gets you something, but not a pipeline you would trust. So I wrote the prompt the way a senior data engineer would brief a team:

- **the business need:** who uses the answer, how fresh it must be, and which fields are personal data
- **the sources**, and how each one changes
- **the architecture decisions already made:** Bronze, Silver and Gold layers in BigQuery; dbt for transformation; policy thresholds held as approved data, never hard-coded; one command to run everything
- **the engineering standards:** every load incremental and safe to re-run, data-quality tests, time zones handled, configuration in one file, no secrets anywhere, a run log
- **the folder layout** to build
- **four checkpoints** where the agent must stop and wait for approval
- **what "done" means**

Here is the heart of it:

```
Build one complete, production-standard data pipeline for HR attendance
on GCP. Build it once, so that from then on it runs day by day with a
single command and no AI. Work the way a senior data engineer would:
profile before you design, design before you build, test everything,
and leave a pipeline that someone else can run and maintain.
```

Next to the prompt sits an `AGENTS.md` file that the agent loads automatically. It holds the standing rules: plan before changing anything, dry-run every query and report its cost, never clean data in Bronze, label every resource, report failures honestly.

## What the agent did

**It looked before it touched anything.** It profiled all three sources where they lived and came back with twelve data-quality issues, each with a count:

- 119 repeated badge events
- 310 timestamps in a second format with no time zone
- 5 badges that belong to nobody
- 19 emails in mixed case, and 2 with trailing spaces
- 4 employees with no department

It also noted an apostrophe in a surname. That one is a classic SQL-quoting trap, and it later shaped how the agent wrote its loads.

**It designed before it built.** It wrote a design document: Bronze tables, how each load finds new data, why a re-run never duplicates anything, and what happens when a load fails halfway or a file arrives late. It even proposed a deviation from my own standards. My standards said to keep the raw JSON line in a JSON column; the agent argued for a plain string, because the JSON type normalises text and Bronze must be byte-exact. I approved it. It was right.

**Then it built.** It wrote a one-time setup script, four re-runnable loads (one per source), a runner that dry-runs each step and logs it to an operations table, and a reconciliation query. Every load is incremental in its own way:

- the database by an `updated_at` watermark read from Bronze itself
- the badge files by "path not loaded yet"
- the PDF by "this exact file version not seen yet"

## The proof

Everything matched: 8 departments, 200 employees, 30 files and 5,820 lines, and 1 policy version. Every one of the 5,820 raw lines in Bronze equals its line in the file, byte for byte. The repeated events, the odd timestamps and the apostrophe all arrived exactly as delivered.

Then the test that matters most for a pipeline: **run everything again.** Zero rows were added, to every table.

The whole build processed about 12 MB in BigQuery. That is inside the free tier, so it cost nothing.

![Architecture: three sources flow into Bronze, then Silver and Gold with dbt; one command runs it all](https://sathyasatz.github.io/eie-gcp-with-dak/assets/architecture.png)

## What went wrong, because something always does

**The PDF.** The agent's design read the policy PDF with Gemini inside BigQuery. On a free-trial billing account, every Gemini model answered *"Access requires an eligible paid billing account."* The agent stopped and asked. The fallback it proposed is now the method: **pypdf**, an open-source library, reads the PDF's text layer exactly, at no cost. Gemini only earns its place for scanned documents, and this one isn't.

**Permissions.** Creating BigQuery connections needs admin rights that a pipeline's identity should never have. Instead of quietly over-granting, the design split the work. A one-time setup script runs as the engineer; the daily loads run as a least-privilege service account.

**Its own bugs.** The agent hit three bugs in its own scripts:

- a row count parsed wrongly in the run log
- a quoting slip in the database filter
- a checksum comparison mixing hex and base64

It found and fixed all three. The failed runs are still in the log, as they happened. I'd rather show that than a suspiciously clean history.

**My own experiment's flaw.** The build session had seen part of the script that generated the sample data, so "it found all twelve issues on its own" is not a clean blind test. I also didn't record times per checkpoint. Both get fixed in the next round.

## Pipeline as Prompt versus Prompt as Pipeline

There is a mirror image of this idea that we will test later: **Prompt as Pipeline.** There, a business user types a plain-language question every time and the agent works out the answer from the data on the spot. Nothing is built.

The two answer different needs:

- **Pipeline as Prompt** suits data that is needed every day, audited, and kept with history. The AI works once; the code works forever.
- **Prompt as Pipeline** suits a one-off answer on small data, when waiting for engineering isn't worth it. The AI works every time, which makes repeatability the open question.

Our plan is to build the pipeline first, then ask an HR lead to get the same answer with one prompt, and compare the two tables.

## What I'd tell another engineer

1. **Write the prompt like a brief.** Business need, decisions already made, standards, and what "done" means. The quality of the pipeline tracks the quality of the brief.
2. **Put the rules in a file the agent always reads.** Guardrails you have to repeat in every prompt will eventually be forgotten.
3. **Make it stop.** Checkpoints at the design, the first results and any business rule keep a person in charge of the decisions that matter.
4. **Keep the AI at build time.** What runs every day should be code you can read, test and diff. Approve what the model proposes, then let deterministic code apply it.
5. **Insist on the boring proofs.** Counts reconcile, re-runs add nothing, failures are logged. They are what turn "the AI built it" into "we can trust it".

## What's next

The second half, POC 2, uses the same prompt: Silver and Gold with dbt, tests, and a single `./run.sh` that takes the sources all the way to the answer. It will then be scored against an answer key the agent has never seen. If it passes, one prompt will have produced a complete pipeline that a second engineer can run from its README, in under a day.

I'll write that part up when it's done.

---

*All data in this project is synthetic. Built with Claude Code and Google Cloud's Data Agent Kit on BigQuery, Cloud SQL and Cloud Storage.*
