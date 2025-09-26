# Peer Review Guide (Revised)
🛑 **Note this is only a draft** 🛑

## Purpose
Ensure Snowflake code that produces reporting outputs is accurate, reproducible, and appropriately governed. This guide is intentionally light. It checks whether the script does what it should, is built in the right place, and can be rerun reliably. It does not dictate personal syntax preferences. The original author remains responsible for definitions unless agreed otherwise.

**Use this guide whenever Snowflake code feeds a stakeholder-facing output**, including dashboards, extracts, scheduled jobs, or published views.

## Scope
### In scope
* New or changed reporting objects: views, tables, materialised views, procedures, tasks.
* Changes that materially alter logic, structure, performance, or outputs.
* Edits to shared layers used by multiple products.