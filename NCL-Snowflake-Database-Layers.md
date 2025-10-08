### 🛠️ DRAFT

# NCL Snowflake Database Architecture

## Quick Summary

| Database Layer | Purpose | DEV Variant | PowerBI Production |
|----------------|---------|-------------|--------------------|
| **DATA_LAKE** | Raw data repository for external source views - OneLondon-provided data | ❌ No | ❌ No |
| **DATA_LAKE__NCL** | Raw data repository for locally maintained datasets | ❌ No | ❌ No |
| **MODELLING** | Initial transformations and filters | ✅ Yes | ❌ No |
| **REPORTING** | Analytics-ready datasets | ✅ Yes | ❌ No |
| **PUBLISHED_REPORTING__SECONDARY_USE** | Standard reporting layer for most use cases (default) | ✅ Yes | ✅ Yes |
| **PUBLISHED_REPORTING__DIRECT_CARE** | Restricted reporting layer for individual patient care | ✅ Yes | ✅ Yes |

**Note:** Double underscores (`__`) denote database variants (e.g., DEV__MODELLING, PUBLISHED_REPORTING__SECONDARY_USE)

**Development/promotion workflow:** DATA_LAKE → DEV__MODELLING → MODELLING → DEV__REPORTING → REPORTING → PUBLISHED_REPORTING

**Production Data flow:** DATA_LAKE → MODELLING → REPORTING → PUBLISHED_REPORTING

## Overview

The NCL Snowflake environment is organised into four database layers, each serving a specific purpose in the data pipeline. Each layer (except DATA_LAKE) has development (DEV) and production variants to support safe development practices. This architecture ensures clean separation of concerns, proper access controls, and a clear path from raw data to analytics-ready datasets.

## Database Structure

### 1. DATA_LAKE

The DATA_LAKE serves as the central repository for raw data, managed by OneLondon.

**Key Features:**
- Contains 1:1 views that reference source data from "Data_Store_*" databases. Note the exceptions to this are ServicesDataLocal and Dictionary which appear as separate databases.
- ANALYST and ENGINEER roles do not see "Data_Store_*" Objects to maintain a clean Snowsight UI
- **No DEV variant** - DATA_LAKE and DATA_LAKE__NCL are the only databases without a DEV__ counterpart
- Uses source field names and formats (ie does not have to use standard naming conventions)
- CONTROL schema contains automated procedures that update views nightly

### 2. DATA_LAKE__NCL

DATA_LAKE__NCL serves as the repository for raw data maintained by the NCL team.

**Key Features:**
- There are two schemas [DATA_MANAGEMENT and ANALYST_MANAGED] which separate locally-maintained data which has been curated and is managed by the Data Management team [DATA_MANAGEMENT] and locally-maintained data which can be added and maintained by those using the ANALYST role [ANALYST_MANAGED]. Over time, it is expected that the data ingestion pipelines will be reviewed and re-developed for all local ingestions and data flows under ANALYST_MANAGED will be phased out.
- **No DEV variant** - DATA_LAKE and DATA_LAKE__NCL are the only databases without a DEV__ counterpart

### 3. MODELLING & DEV__MODELLING

**Please note that the use of the DEV environments are encouraged but not mandatory.**<sup>[<i>[citation needed](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/NCL-Snowflake-Database-Layers)</i>]</sup>

The initial data transformation stage where raw data begins its journey toward analytics-ready datasets.

**Purpose:**
- Filter source data
- Reshape and restructure data
- Categorise and classify data
- Link multiple data sources together
- Apply modular business logic and transformations (e.g., creating reusable age bands, standardising date formats, mapping to reference data)
- **Not for final business definitions or metrics** (these belong in REPORTING)

**Key Concepts:**
- Objects serve as building blocks for intermediate transformation steps
- NCL managed REFERENCE tables are stored in `MODELLING.NCL_REFERENCE`
- Develop in DEV__MODELLING first, then promote to MODELLING after [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process)
- Direct development in MODELLING should be limited to minor fixes or urgent patches

### 4. REPORTING & DEV__REPORTING

**Please note that the use of the DEV environments are encouraged but not mandatory.**

The analytics-ready layer containing cleaned, transformed datasets with well-defined measures.

**Purpose:**
- House tidied up datasets ready for consumption
- Define business metrics, KPIs, and final measures
- Provide analytics-ready data with standardised definitions
- Serve as the source for published reporting layers

**Development Process:**
- Create new objects in DEV__REPORTING first
- Test thoroughly before promotion
- Promote to REPORTING after [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process)


For reporting tables which feed **migrated reports which have not been refactored** to follow our new ways of working (eg breaking down the code into its constituent parts), use the MIGRATED_REPORTS schema and use the name of the report with any suffix as required, for example:

REPORTING / MIGRATED_REPORTS / AE_DASHBOARD_ACTIVITY

REPORTING / MIGRATED_REPORTS / AE_DASHBOARD_POPULATION

Note you will still need to create reporting objects (views or otherwise) in PUBLISHED_REPORTING... for your final outputs for migrated reports.


### 5. PUBLISHED_REPORTING

The final consumption layer with two distinct variants based on data use.

**PUBLISHED_REPORTING__SECONDARY_USE**
- **Definition:** The default for most analytics work - any use case that isn't direct patient care
- Includes population health analytics, research, service improvement, operational reporting, and performance monitoring
- Contains only outward-facing objects exposed to PowerBI and other visualisation tools

**PUBLISHED_REPORTING__DIRECT_CARE**
- **Definition:** For data used directly in organising individual patient care
- Requires patient consent for access
- Subject to additional governance requirements
- Dynamic access controls in place for GP data based on consent preferences

**Structure:**
- Objects in PUBLISHED_REPORTING are typically views or tables derived from objects in REPORTING
- Logic in this layer should not introduce new concepts or business logic.
- Limited transformations are permitted:
  - Column renaming for visualisation tools (e.g., "PCT_NAME" → "Primary Care Trust")
  - Simple WHERE clauses (e.g., filtering to a specific period or organisation or indicator etc.)
  - Basic aggregations or PIVOTs (e.g., to provide cuts of the data ready for specific charts or pages) 
- Provides consumption-ready views of predefined data.

**Naming Conventions:**
For new work and migrated objects which adhere to the new ways of working:

If this is a **routine report/dashboard**, create a new schema with the name of the report and write any reporting layer objects to this schema, for example:

PUBLISHED_REPORTING__SECONDARY_USE / REFERRALS_DASHBOARD / REFERRALS_DASHBOARD_REFERRALS

PUBLISHED_REPORTING__SECONDARY_USE / REFERRALS_DASHBOARD / REFERRALS_DASHBOARD_A_AND_G

For **project and ad hoc work**, use the PUBLIC schema, and use the "ID" + the ID number from the project log to save any work, for example:

PUBLISHED_REPORTING__SECONDARY_USE / PUBLIC / ID234_MENTAL_HEALTH_BED_MODEL

**All reporting outputs which leave the team (dashboards, reports, project work, ad hocs etc) need to be linked to an object in one of the PUBLISHED_REPORTING schema.**

**External Tool Access:**
- **Development/Testing:** Users can connect with personal accounts to any database layer for dashboard development and user feedback
- **Production:** Service accounts (for automated refresh) can only access PUBLISHED_REPORTING layers
- **Best Practice:** Build and test dashboards using any layer and your ANALYST role, but production dashboards must use PUBLISHED_REPORTING

## Development Workflow

```mermaid
flowchart LR
    id1[(Data Lake raw tables)]
   id2@{ shape: procs, label: "Modelling views"} 
   id3@{ shape: procs, label: "Reporting tables"} 
   id4@{ shape: cyl, label: "Published Reporting tables" }
   id5(Reuse in other pipelines)
   id6(Use in intended product e.g., powerBI dashboard)

id1 --> id2
id2 --> id3
id3 --> id4
id3 --> id5
id4 --> id6
```


**Note:** Step 1 (data ingestion) is handled by the Data Management team, including ingestion of locally maintained datasets and creation of 1:1 views from external sources. Most analysts will start from step 2 onwards using the ANALYST role.

1. **Raw Data Access**: Data Management team handles source data ingestion into DATA_LAKE (1:1 views and locally maintained datasets)
2. **Initial Transformation**: Create a series of small transformations in DEV__MODELLING
3. **Peer Review**: Review code and logic before promotion (required for complex changes)
4. **Promotion to MODELLING**: Move approved objects to production MODELLING database
5. **Analytics Development**: Build analytics-ready objects in DEV__REPORTING
6. **Production Reporting**: Promote to REPORTING after review
7. **Publishing**: Create appropriate views in PUBLISHED_REPORTING variants

**Development Standards:**
- Use DEV environments for all new development and changes
- Exceptions for direct production work should be rare and justified (e.g., critical fixes)
- Tools like dbt can help automate promotion processes
- For detailed promotion guidance, see [promotion documentation] (link to be added)

**Important:** The development workflow above shows code promotion paths. Data always flows through the production databases (DATA_LAKE → MODELLING → REPORTING → PUBLISHED_REPORTING) regardless of where you develop.

## Examples

### Example 1: Cervical Cancer Screening Report

This example demonstrates the power of separation of concerns - each table has a single responsibility, making the data reusable and maintainable.

#### The Data Flow

**DATA_LAKE**
- `GP_DATA.OBSERVATION` - Raw clinical events
- `GP_DATA.PERSON` - Raw demographics
- `REFERENCE.PCD_REFSET` - Primary Care Domain SNOMED code reference data from NHSE

**MODELLING** (Building blocks - each with one job)
- `SCREENING.CERVICAL_ELIGIBLE_POPULATION` - Females aged 25-64 eligible for cervical screening (3-year recall for 25-49, 5-year recall for 50-64)
- `SCREENING.ALL_SCREENING_EVENTS` - Observations filtered by PCD_REFSET where cluster_id = 'CERVICAL_SCREENING'

**REPORTING** (Combining blocks for analysis)
- `SCREENING.CERVICAL_COVERAGE_STATUS` - Joins eligibility + events = coverage
- `SCREENING.PRACTICE_PERFORMANCE` - Aggregated metrics by practice

**PUBLISHED_REPORTING__SECONDARY_USE**
- `SCREENING.CERVICAL_DASHBOARD` - User-friendly column names for PowerBI

#### Why Separation Matters

By giving each table one clear job, we create a system that's easy to understand and change:
- **Clarity**: Each table name tells you exactly what it contains - no surprises
- **Simple logic**: CERVICAL_ELIGIBLE_POPULATION just identifies eligible people. SCREENING_EVENTS just filters events. Easy to read, easy to verify
- **Performance**: Filter 100 million observations to screening events ONCE. Then each report just works with the smaller dataset
- **Easier debugging**: Numbers look wrong? Check the specific table - it only does one thing
- **New requirements**: Need to track a new screening outcome? The PCD_REFSET already has the codes clustered - just update your filter

### Example 2: Waiting Lists

In this commissioning example, we show how the process for creating a powerBI dashboard on waiting list coordination varies in the old and new infrastructure. In both examples a blue box indicates a powerBI view or table created by 1 .sql script. Both processes contain the same data manipulations but structured differently (in one or many .sql files).

#### In the new infrastructure
The basic cleaning tasks and validation, and core filtering tasks are divided into stages in the modelling layer. Each step represents a view, this is to enable automated testing and fast debugging when something goes wrong. These clean view is then used to create a series of trusted, easy-to-use person-level measures that can be used in multiple projects across the team by people who are less familiar with the data. Each final product runs off a bespoke table(s) in a designated schema in published reporting.

```mermaid
flowchart LR
   id1 --> id11 
   id3 --> id4 & id5 & id6
   id4 & id6 & id5 --> id7
   id7 --> id8
   id6 --> id13
   id13 --> id10
   id4 --> id12 
   id12 --> id9 
   

   subgraph Data Lake
   id1[(Raw WLMDS)]
   end

   subgraph Modelling
   id2 --> id3
   id11 --> id2
   id11(Standardised column names)
   id2(Fixed erroneous dates)
   id3(Filtered to current active waiting lists)
   end

   subgraph Reporting
   id4(Aggregated to total waiting lists per person)
   id5(Aggregated to total waiting lists per person per provider)
   id6(Aggregated to total number of providers used per person)
   end

   subgraph Published reporting
   id7(Bespoke dataset for reporting dashboard)
   id12(Bespoke dataset for RTT case finding)
   id13(Bespoke dataset for C-LTCS case finding)
   end
   
   subgraph Products
   id8(((PowerBI RTT)))
   id9(((RTT case finding)))
   id10(((C-LTCS case finding)))
   end
```

#### In the old way of working

Here one complex .sql pulls data from raw through to the specific project. If the .sql fails it is hard to know why, and no reusable products are made for other team members to use, all future work must be started from raw from scratch by a person that knows the data well. When multiple people make multiple products there is no requirement for definitions of metrics to be consistent across products.

```mermaid
flowchart LR
   id1 --> id7 
   id7 --> id8

   subgraph Data Lake
   id1[(Raw WLMDS)]
   end

   subgraph Published reporting
   id7(Bespoke dataset for reporting dashboard)
   end
   
   subgraph Products
   id8(((PowerBI RTT)))
   end
```
### Example 3: SUS main data

inset example here

## Benefits in Practice

With this modular approach:
- **Multiple teams** can build different reports from the same auto-refreshing building blocks, saving time and ensuring one version of the truth across the ICB
- **Changes propagate** - update eligibility criteria once, all downstream reports stay consistent  
- **New use cases** are quick - the hard work of identifying screening events and calculating status is already done
- **Points of failure** can be quickly identified and resolved
- **Quality testing** can be automated saving time and increasing reliability
- **Clear and easy to read** code - makes reviewing other peoples work and handover quick and simple

## Best Practices

- Always start development in DEV__ variants
- Follow [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process) process before promoting significant changes
- Use consistent naming conventions - see [NCL Snowflake naming conventions](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/NCL-Snowflake-naming-conventions)
- Document business logic and transformations
- Maintain clear lineage from source to published data