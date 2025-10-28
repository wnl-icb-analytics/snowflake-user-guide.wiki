## NCL Peer Review Guide

## Purpose
Ensure Snowflake code that produces reporting outputs is accurate, reproducible, and appropriately governed. This process is intended to be 'light touch' and informal, although there will be some work which will require a more in-depth QA process. This process is designed to check whether the script does what it should, is built in the right place, with the right naming conventions and can be rerun reliably. It does not dictate personal syntax preferences. The original author remains responsible for definitions unless agreed otherwise. Peer review can be conducted by anyone with familiarity with the NCL Snowflake environment and SQL code.

Peer review should happen when any changes are made to the Snowflake environment (creation/change of objects). All stakeholder-facing output should be reviewed including ad hoc work.

## When to Review
* Any script that creates or changes a stakeholder-facing output (views, tables, extracts, scheduled jobs).
* Any change that alters logic, structure, performance, or results.

## What to Review
* Does the code do what it is designed to do? Do joins and where clauses make sense?
* Is the object being built in the right data layer?
* Have opportunities been taken to breakdown the code into components, to aid reproducibility, transparency and collaboration?
* Have the right naming conventions been used?

## Documenting Peer Review
* Include a comment in the code, such as 'Peer reviewed by XX on 28/10/25. No changes required'

