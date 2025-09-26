# Peer Review Guide (Revised)
🛑 **Note this is only a draft** 🛑

## Purpose
Ensure Snowflake code that produces reporting outputs is accurate, reproducible, and appropriately governed. This guide is intentionally light. It checks whether the script does what it should, is built in the right place, and can be rerun reliably. It does not dictate personal syntax preferences. The original author remains responsible for definitions unless agreed otherwise.

Use this guide whenever Snowflake code feeds a stakeholder-facing output, including dashboards, extracts, scheduled jobs, or published views.

## When to Review
* Any script that creates or changes a stakeholder-facing output (views, tables, extracts, scheduled jobs).
* Any change that alters logic, structure, performance, or results.

If in doubt, please review.

## Roles & Evidence
* **Author:** prepares a short summary and run steps.
* **Reviewer:** another analyst familiar with the topic. Not a co-author.
* **Decision:** Approved / Approved with minor comments / Changes requested.
* **Record:** reviewer, date, decision, brief notes. Keep a record of the evidence at the top of the script as a header comment.

### Minimal Note
`Peer review: <Author> / <Reviewer> / <YYYY-MM-DD>`

`Change: <1–3 sentences on purpose and impact>`

`Decision: Approved / Approved with minor comments / Changes requested`

`Notes: <what you tested and any follow-ups>`

## How to Review
A brief but structured approach is encouraged:

* **Functionality:** Does the code do what it claims to do?
* **Clarity:** Is it understandable? Are comments and naming conventions followed?
* **Reproducibility:** Can someone else run it successfully?
* **Efficiency:** Are there any performance issues or unnecessary complexity?
* **Security & Governance:** Are data access, storage, and schema usage appropriate?

In practice, please confirm the following and note what you tested.

### Does it do the right thing?
* Run the script as the author described. Do the numbers look sensible for a normal period.
* Check one edge case, for example current month, null values, or a small provider.
* Reconcile one key number to a trusted source, for example last week’s validated figure.

### Are the joins and filters safe?
* Joins use the correct keys and do not create unexpected duplicates. Compare row counts before and after joins if unsure.
* Filters and date rules match the stated definition. Check that status flags and reporting periods are correct.

### Is naming and placement correct?
* Tables, views, and columns use the team’s naming style where it exists, and are readable.
* Objects live in the correct database and schema, for example raw, curated, presentation.
* Stakeholder-facing outputs are presented through a reporting view where possible.

### Can someone else run it?
* The script includes clear run steps (role, warehouse, database, schema, and any parameters).
* Access is least-privilege. No unnecessary exposure of person-level data or free-text fields with potential identifiers.
* Runtime is reasonable for how often it will run. Avoid unnecessary `SELECT *` on very wide tables.

### If it will run regularly
* Expected schedule, warehouse size, and typical runtime are noted.
* A simple rollback is possible, for example keep the previous view for 30 days.
* A basic health check exists, for example row count or KPI threshold to catch obvious failures.

## How to review in 10–20 minutes
* Read the author’s summary and run steps.
* Run the script exactly as written.
* Spot-check joins, filters, and one edge case.
* Reconcile one number to a trusted source.
* Check naming and where the object lives.
* Record the decision and what you tested.

## Common issues to watch for
* Joining to a reference table without restricting to the current record where appropriate.
* Filtering on labels rather than stable codes.
* Reporting month logic that drops part of the current period by mistake.
* Timestamp versus date handling that shifts counts.
* Quiet row duplication after many-to-many joins.

## When to escalate to the full QA process
* High-impact work, for example business cases, external publications, or modelling that informs major decisions.
* Complex pipelines with multiple dependencies or unusual methods.
* Use the extended QA checklist and obtain formal sign-off.

### Source
[Best Practice and Impact - Peer Review](https://best-practice-and-impact.github.io/qa-of-code-guidance/peer_review.html)