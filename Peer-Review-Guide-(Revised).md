# Peer Review Guide (Revised)
🛑 **Note this is only a draft** 🛑

## Purpose
Ensure Snowflake code that produces reporting outputs is accurate, reproducible, and appropriately governed. This guide is intentionally light. It checks whether the script does what it should, is built in the right place, and can be rerun reliably. It does not dictate personal syntax preferences. The original author remains responsible for definitions unless agreed otherwise.

Use this guide whenever Snowflake code feeds a stakeholder-facing output, including dashboards, extracts, scheduled jobs, or published views.

## When to Review
* Any script that creates or changes a stakeholder-facing output (views, tables, extracts, scheduled jobs).
* Any change that alters logic, structure, or results.

If in doubt, please review.

## Roles & Evidence
* **Author:** prepares summary and run steps.
* **Reviewer:** another analyst familiar with Snowflake and the domain. Not a co-author.
* **Decision:** Approved / Approved with minor comments / Changes requested.
* **Record:** reviewer, date, decision, brief notes. Keep the record with the code.

### Where to Record Evidence (Choose One):
* At the top of the script as a header comment.
* In a simple “Review Log” page in the wiki or SharePoint beside the script link.
* In a small text note saved next to the script in the shared folder.

### Minimal Note
`Peer review: <Author> / <Reviewer> / <YYYY-MM-DD>`

`Change: <1–3 sentences on purpose and impact>`

`Decision: Approved / Approved with minor comments / Changes requested`

`Notes: <what you tested and any follow-ups>`

## What to Check
Please confirm the following and note what you tested.

### Does it do the right thing?
* Run the script as the author described. Do the numbers look sensible for a normal period?
* Check one edge case (for example current month, null values, or a small provider).
* Reconcile one key number to a trusted source (for example last week’s validated figure).

### Are the joins and filters safe?
* Joins use the correct keys and do not create unexpected duplicates.
* Filters and date rules match the stated definition. Check that status flags and reporting periods are correct.

### Is naming and placement correct?
* Tables, views, and columns use the team’s naming style where it exists, and are readable.
* Objects live in the correct database and schema (for example raw, curated, presentation).
* Stakeholder-facing outputs are presented through a reporting view where possible.

### Can someone else run it?
* The script includes clear run steps (role, warehouse, database, schema, parameters if any).
* Access is least-privilege. No unnecessary exposure of person-level data.
* Runtime is reasonable for how often it will run. There is no obvious heavy `SELECT *` on very wide tables.

### If it will run regularly (only when relevant)
* Expected schedule, warehouse size, and runtime are noted.
* Simple rollback is possible (for example keep the previous view).
* A basic check exists (for example row count or KPI threshold) to catch obvious failures.

## How to review in 10–20 minutes
* Read the author’s summary and run steps.
* Run the script exactly as written.
* Spot-check joins, filters, and one edge case.
* Reconcile one number to a trusted source.
* Check naming and where the object lives.
* Record the decision and what you tested.

## Common issues to watch for
* Joining to reference tables without restricting to the current record where appropriate.
* Filtering on labels rather than stable codes.
* Reporting month logic that drops part of the current period by mistake.
* Timestamp vs date handling that shifts counts.