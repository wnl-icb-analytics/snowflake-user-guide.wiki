# Automated Tasks - Draft
🛑 **Note this is only a draft** 🛑

## Overview
Tasks can be used to automate and schedule SQL processes in Snowflake. A common use case for tasks would be to schedule a procedure to run on a regular occurrence. See the official documentation for more information: [Snowflake - Introduction to tasks](https://docs.snowflake.com/en/user-guide/tasks-intro?from_column=20423&from=20423).

Tasks can be defined and created with the ANALYST or ENGINEER roles (in the databases that these roles have write access to) but tasks can only be resumed (turned on) using the TASK_ADMIN role. However, a task created by a TASK_ADMIN role can be resumed using ANALYST or ENGINEER. This is because tasks can be configured to be excessively intensive (i.e. tasks that run every few seconds) so the involvement of a TASK_ADMIN is required as a means of approval.

## Schedule and Triggers
Tasks execute when specified in their definition. The two main event triggers to consider are:
* Timers: Tasks execute at specified time. This can be defined as an occurrence (i.e. every X hours) or using a CRON statement (see: [CRON Converter](https://crontab.cronhub.io/))
* Data Streams: Tasks execute when a specified resource (defined by a [Snowflake stream](https://docs.snowflake.com/en/sql-reference/sql/create-stream)) receives new data.
 
## Usage
For a given procedure `MODELLING.MAIN_DATA.CREATE_ERS_REFERRALS()` that creates a table. A task that executes daily at 1AM can be created as such:

```
CREATE OR REPLACE TASK MODELLING.MAIN_DATA.TASK_ERS_REFERRALS
    WAREHOUSE=NCL_ANALYTICS_XS
    SCHEDULE='USING CRON 0 1 * * * Europe/London'
    AS 
    CALL MODELLING.MAIN_DATA.CREATE_ERS_REFERRALS();
```

Once executed, this task will be visible in the Snowflake UI under the schema specified in the CREATE statement in the Tasks subsection.
 
<img width="756" height="663" alt="image" src="https://github.com/user-attachments/assets/340d2ac5-fbf2-49f7-b42f-b5a3ec9317d2" />
 
The task will be created in a "suspend" state where the task exists but will not execute. If the task was created by an ANALYST or ENGINEER role, the TASK_ADMIN role is required to "resume" the task and make it active. Resuming a task can be done in the Snowflake UI by opening the task in the Database Explorer.

<img width="1255" height="419" alt="image" src="https://github.com/user-attachments/assets/05438ba2-6024-4bd0-a329-3b0de8f4011d" />

## Role Permission Matrix
<img width="1250" height="250" alt="image" src="https://github.com/user-attachments/assets/3163f2cb-62ca-4a13-bd2e-0566eaa31a09" />
