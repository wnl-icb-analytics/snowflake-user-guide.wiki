# Snowflake Pipeline Example - Cancer Radiotherapy
This demonstrates the pipeline used to build the pipeline for the [Cancer Radiotherapy Dashboard](https://app.powerbi.com/groups/7cc050dc-acac-4ac6-b8bd-5e917f711ba0/reports/c1e8301d-2078-46c9-9128-74d2ce378f14/812b4750e54fe2260143?ctid=2f7a9b80-2e65-4ed6-9851-2f727effb3a1&experience=power-bi). 

This pipeline uses raw data from ISL feeds and transforms it using best practice before creating the dedicated dashboard outputs. Albeit optional, this pipeline uses both the DEV (DEV__MODELLING and DEV__REPORTING) and PROD (MODELLING and REPORTING) databases.

## Data Flow

```mermaid
flowchart LR

    subgraph DL["DATA_LAKE"]
        subgraph DL.S["PMCT"]
            DL.COM[CwtMonthlySourceAppendReviseComm]
            DL.PRO[CwtMonthlySourceAppendReviseProv]
        end
    end

    subgraph DEVMOD.D["DEV__MODELLING"]
        subgraph DEVMOD.S["CANCER__CWT_NATIONAL"]
            DEVMOD.NM["CWT_NATIONAL_MONTHLY"]
            DEVMOD.RAD["CWT_RADIOTHERAPY"]
        end
    end

    subgraph MOD.D["MODELLING"]
        subgraph MOD.S["CANCER__CWT_NATIONAL"]
            MOD.NM["CWT_NATIONAL_MONTHLY"]
            MOD.RAD["CWT_RADIOTHERAPY"]
        end
    end

    subgraph DEVREP.D["DEV__REPORTING"]
        subgraph DEVREP.S["CANCER__RADIOTHERAPY"]
            DEVREP.COM["COMPLIANCE"]
            DEVREP.YA["YEARLY_AGG"]
        end
    end

    subgraph REP.D["REPORTING"]
        subgraph REP.S["CANCER__RADIOTHERAPY"]
            REP.COM["COMPLIANCE"]
            REP.YA["YEARLY_AGG"]
        end
    end

    subgraph DEVPUB.D["DEV__PUBLISHED_REPORTING__SECONDARY_USE"]
        subgraph DEVPUB.S["CANCER__RADIOTHERAPY"]
            DEVPUB.COM["COMPLIANCE"]
            DEVPUB.YA["YEARLY_AGG"]
        end
    end

    subgraph PUB.D["PUBLISHED_REPORTING__SECONDARY_USE"]
        subgraph PUB.S["CANCER__RADIOTHERAPY"]
            PUB.COM["COMPLIANCE"]
            PUB.YA["YEARLY_AGG"]
        end
    end

    DL.S --> DEVMOD.NM
    DL.S --> MOD.NM

    DEVMOD.NM --> DEVMOD.RAD
    MOD.NM --> MOD.RAD

    DEVMOD.RAD --> DEVREP.COM
    DEVREP.COM --> DEVREP.YA
    MOD.RAD --> REP.COM
    REP.COM --> REP.YA

    DEVREP.COM --> DEVPUB.COM
    DEVREP.YA --> DEVPUB.YA
    REP.COM --> PUB.COM
    REP.YA --> PUB.YA

```

## DEV Pipeline
This pipeline was built using the DEV environment first:  
`DATA_LAKE -> DEV__MODELLING -> DEV__REPORTING -> DEV__PUBLISHED_REPORTING__SECONDARY_USE`

Once completed, it was cloned into the PROD environment with the same structure by rerunning the DEV scripts with the destination changed to MODELLING, REPORTING, and PUBLISHED_REPORTING__SECONDARY_USE. The scripts are stored as their DEV versions with it being possible to recreate the PROD version using CTRL + F, Replace "DEV__" with "".

The benefit of this approach is that future edits/additions to the pipeline can be made to the DEV version of the pipeline. This leaves the PROD pipeline untouched while the changes are developed so the dashboard can be refreshed and maintained as usual in the meantime.

This is an optional approach to using the Snowflake environment. You can instead just use the PROD databases only:  
`DATA_LAKE -> MODELLING -> REPORTING -> PUBLISHED_REPORTING__SECONDARY_USE`

**For brevity, the process described below will only talk about using the PROD databases as the process is the same for both.**

## DATA_LAKE -> MODELLING
The raw data comes from two source tables:
* `DATA_LAKE.PMCT.CwtMonthlySourceAppendReviseComm`
* `DATA_LAKE.PMCT.CwtMonthlySourceAppendReviseProv`

This dataset is for monthly national Cancer Waiting Times (referred to as National CWT). One table contains provider level data (Prov) and one contains GP Practice level community data (Comm). These tables in their current state are difficult to use for the following reasons among others:

* The columns names aren't suitable and not all of them follow the naming convention for column names
* I need to query 2 tables for the same data when I would prefer to query just one
* There is a full date column but not financial year or financial month column
* The TYPE_OF_CANCER column has inconsistent formatting that has changed over time
* Some values of TYPE_OF_CANCER is 2 columns of information split by a hyphen (e.g. "Upper Gastrointestinal - Hepatobiliary")
* The STANDARD column has formatting inconsistent with other datasets (making JOINs between them awkward)
* There are reference tables I want to JOIN this data with but want to avoid writing these JOINs in every script when using the National CWT data

Before focusing on what is needed for the Radiotherapy Dashboard, we'll instead make a more ready-to-use version of the National CWT data in the MODELLING database. We'll make a dedicated schema for the National CWT dataset in MODELLING called CANCER__CWT_NATIONAL (note this is a schema for the dataset rather than a schema for the Radiotherapy Dashboard). This is done using a [dynamic table](https://docs.snowflake.com/en/user-guide/dynamic-tables-about) in this example but this could also be done using a view or a procedure. A dynamic table is useful here as the raw data is quite large and a dynamic table will pre-calculate the script output and save the result which prevents us losing time having to recalculate this table when we need the data.

The dynamic table is built by first writing a `SELECT FROM WHERE` script that gives me the desired output and then adding the create dynamic table details at the top. The whole dynamic table definition can be found [here](https://app.snowflake.com/atkjncu/ncl/#/data/databases/MODELLING/schemas/CANCER__CWT_NATIONAL/dynamic-table/CWT_NATIONAL_MONTHLY). The syntax that goes at the start of the create dynamic table script is shown below:
```{SQL}
CREATE OR REPLACE DYNAMIC TABLE MODELLING.CANCER__CWT_NATIONAL.CWT_NATIONAL_MONTHLY
TARGET_LAG = '1 day' --This determines how frequently the table will try to refresh 
WAREHOUSE = 'NCL_ANALYTICS_XS'
AS
* Your SELECT FROM WHERE Script *
``` 

## More on MODELLING
The newly created CWT_NATIONAL_MONTHLY dynamic table now gives us a more usable table for the National CWT dataset that can be used for the Radiotherapy Dashboard but also any other ad-hoc work or dashboards that require the National CWT dataset. Taking the approach of making a dedicated National CWT table in MODELLING will save time in the long term over making an all-in-one script for the Radiotherapy Dashboard. For example, this MODELLING table has already been reused for a different National CWT dashboard as seen [here](https://app.snowflake.com/atkjncu/ncl/#/data/databases/REPORTING/schemas/CANCER__CWT_SUMMARY_REPORTS/dynamic-table/CWT_NATIONAL_DASHBOARD).

The data required for the Radiotherapy Dashboard is a subset of the National CWT dataset. There is a potential use-case for a dedicated Radiotherapy dataset for future ad-hoc queries, so I will make another MODELLING table which will be a view of the National CWT data table that is filtered to only Radiotherapy data. A view can be used here as the query is lightweight so having to run this when needed won't be too inefficient. This view can be viewed [here](https://app.snowflake.com/atkjncu/ncl/#/data/databases/MODELLING/schemas/CANCER__CWT_NATIONAL/view/CWT_RADIOTHERAPY).

## MODELLING -> REPORTING
I now have a clean Snowflake table containing the Radiotherapy CWT data I want. I now want to create REPORTING tables that will act as the datasets in my PowerBI dashboard. First I create a schema for my dashboard in REPORTING called CANCER__RADIOTHERAPY (note unlike MODELLING this is a schema for the dashboard and not the National CWT dataset). 

In my PowerBI dashboard I want to import 2 tables where I will create a Snowflake REPORTING view for each:
* [COMPLIANCE](https://app.snowflake.com/atkjncu/ncl/#/data/databases/REPORTING/schemas/CANCER__RADIOTHERAPY/view/COMPLIANCE): A table with row level Radiotherapy CWT data to analyse compliance against a 31 Day Performance standard. I only care about trust level data for trusts in the North & East London Radiotherapy Network but also want aggregated values for other Radiotherapy Networks as well as London and England to use for benchmarking. I also want to report the data using a 12 month rolling average so will calculate it here to save me doing it in PowerBI.
* [YEARLY_ACTIVITY](https://app.snowflake.com/atkjncu/ncl/#/data/databases/REPORTING/schemas/CANCER__RADIOTHERAPY/view/YEARLY_ACTIVITY): A view to look at year on year growth for each Radiotherapy Network. This could be calculated in PowerBI by applying transformations to the COMPLIANCE table but doing this here as a standalone table keeps all the processing in Snowflake instead of split across Snowflake and PowerBI.

## REPORTING -> PUBLISHED_REPORTING__SECONDARY_USE
Only the PUBLISHED databases are visible to the NCL PowerBI environment so I will create a 1:1 view for each table (as seen [here](https://app.snowflake.com/atkjncu/ncl/#/data/databases/PUBLISHED_REPORTING__SECONDARY_USE/schemas/CANCER__RADIOTHERAPY/views)). 

This is essentially a copy of the REPORTING schema but we will use this step to make a couple of minor changes:
* Replace the column names used in REPORTING that follow the preferred naming convention with front-end friendly names so creating the dashboard is easier.
* Apply a WHERE clause to limit the data to '2022/23' and onwards as I don't need the dashboard to waste resources loading in historic data that won't be used. This is done here so the historic data is available in the MODELLING and REPORTING tables if it is ever needed for ad-hoc work.

## PUBLISHED_REPORTING__SECONDARY_USE -> PowerBI
The 2 created tables are imported into my Radiotherapy Dashboard. Follow [these guides](https://nhs.sharepoint.com/:f:/r/sites/msteams_3c6e53/Shared%20Documents/Snowflake%20Support/Connecting%20to%20Power%20BI?csf=1&web=1&e=zGYGcA) on how to do this.

### Contact
jake.kealey@nhs.net