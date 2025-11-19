## Context
In the NCL Snowflake environment there are DEV versions of the MODELLING and REPORTING databases. DEV__MODELLING and DEV__REPORTING are referred to as the DEV environment (Development) while MODELLING and REPORTING are referred to as the PROD environment (Production).

Use of the DEV environment is entirely **optional** for building pipelines but this page describes their use and design.

## Pipeline Structures
In the Snowflake environment, best practice is to use the layers sequentially (top to bottom) as such:

| Database                                                              | Use                                       |
| --------------------------------------------------------------------- | ----------------------------------------- |
| DATA_LAKE / DATA_LAKE__NCL                                            | Raw and unaltered data                    |
| MODELLING                                                             | Clean and 'ready-to-use' datasets         |
| REPORTING                                                             | Output / Report specific tables           |
| PUBLISHED_REPORTING__DIRECT_CARE / PUBLISHED_REPORTING__SECONDARY_USE | Outputs visible to the PowerBI environment|

<br>

The DEV environments allows you to make a 'work-in-progress' copy of your existing pipelines. If you have a completed pipeline in the PROD environment (say version 1.0), you can develop the next iteration (say version 1.1) in the DEV environment without touching or breaking your PROD environment pipeline. 

This means the PROD environment pipeline can be used for BAU before the next iteration is finished without any disruption to dashboard refreshes or report delivery. You can also use the DEV environment to peer review changes before making them final in the PROD environment.

### Dataflow

```mermaid
flowchart LR
DL["DATA_LAKE / DATA_LAKE__NCL"]
DM["DEV__MODELLING"]
DR["DEV__REPORTING"]
M["MODELLING"]
R["REPORTING"]
DP1["DEV__PUBLISHED_REPORTING__DIRECT_CARE"]
DP2["DEV__PUBLISHED_REPORTING___SECONDARY_USE"]
P1["PUBLISHED_REPORTING__DIRECT_CARE"]
P2["PUBLISHED_REPORTING__SECONDARY_USE"]

DL --> DM
DL --> M
DM --> DR
DR --> DP1
DR --> DP2
M --> R
R --> P1
R --> P2
```

## Using the DEV Environment
In terms of building a new pipeline on Snowflake that is continuously maintained:
* Build the initial version of the pipeline in the DEV environment
* Save the scripts for the DEV environment (however your team regularly stores scripts)
* Create the PROD environment equivalent tables by opening the DEV environment scripts and using:
  * CRTL + F, Replace "DEV__" with ""
  * Run the script after making this change but do not save the scripts with "DEV__" removed
* For future changes: 
  * Make the changes first in the DEV enviornment
  * Have the updated DEV environment peer reviewed
  * Update the PROD environment pipeline using the method described above

You can also make a DEV copy of PowerBI dashboards that connects to the DEV__PUBLISHED databases, make updates in that file and then change the connections to the PROD PUBLISHED databases and save the file as a finished PROD copy for upload.

### Contact
jake.kealey@nhs.net