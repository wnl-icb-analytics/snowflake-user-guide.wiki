### 🛠️ DRAFT

# NCL Snowflake Database Layers

## Quick Summary

| Database | Purpose | DEV Variant | PowerBI Access |
|----------|---------|-------------|----------------|
| **DATA_LAKE** | Raw data access via 1:1 views | ❌ No | ❌ No |
| **MODELLING** | Initial transformations and filters | ✅ Yes | ❌ No |
| **REPORTING** | Analytics-ready datasets | ✅ Yes | ❌ No |
| **PUBLISHED_REPORTING__SECONDARY_USE** | Outward-facing objects for visualisation tools | ✅ Yes | ✅ Yes |
| **PUBLISHED_REPORTING__DIRECT_CARE** | Outward-facing objects for direct care dashboards | ✅ Yes | ✅ Yes |

**Note:** Double underscores (`__`) denote database variants (e.g., DEV__MODELLING, PUBLISHED_REPORTING__SECONDARY_USE)

**Development flow:** DATA_LAKE → DEV__MODELLING → MODELLING → DEV__REPORTING → REPORTING → PUBLISHED_REPORTING

## Overview

The NCL Snowflake environment is organised into four main databases, each serving a specific purpose in the data pipeline. This architecture ensures clean separation of concerns, proper access controls, and a clear path from raw data to analytics-ready datasets.

## Database Structure

### 1. DATA_LAKE

The DATA_LAKE serves as the central repository for all raw data accessed through 1:1 views.

**Key Features:**
- Creates 1:1 views that reference source data from "Data Store" databases
- ANALYST and ENGINEER roles only see DATA_LAKE views (not source data) to maintain a clean Snowsight UI
- **No DEV variant** - DATA_LAKE is the only database without a DEV__ counterpart

**CONTROL Schema:**
- Contains procedures that update DATA_LAKE views (runs nightly)
- Generates logs capturing schema evolution changes
- `SOURCE_MAPPING` table contains:
  - Source database names
  - Source schema names
  - Target schema names
  - Comment column (populates comments on created objects)
  - Should be updated if any objects are missing from DATA_LAKE
- Only the DATA_PLATFORM_MANAGER role can modify procedures and SOURCE_MAPPING

### 2. MODELLING & DEV__MODELLING

The initial data transformation stage where raw data begins its journey toward analytics-ready datasets.

**Purpose:**
- Filter source data
- Reshape and restructure data
- Categorise and classify data
- Link multiple data sources together
- Apply modular business logic and transformations
- **Not for final business definitions or metrics** (these belong in REPORTING)

**Key Concepts:**
- Objects serve as building blocks for intermediate transformation steps
- NCL managed REFERENCE tables are stored in `MODELLING.NCL_REFERENCE`
- Changes should be made first in DEV__MODELLING, then promoted to MODELLING after [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process)

**Promotion Tools:**
- Use variables for database/schema names
- Leverage tools like dbt for automated promotion

### 3. REPORTING & DEV__REPORTING

The analytics-ready layer containing cleaned, transformed datasets with well-defined measures.

**Purpose:**
- House tidied up datasets ready for consumption
- Define business metrics, KPIs, and final measures
- Provide analytics-ready data with standardised definitions
- Serve as the source for published reporting layers

**Development Process:**
- Create new objects in DEV__REPORTING first
- Make changes to existing objects in DEV__REPORTING
- Promote to REPORTING after [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process) and testing

### 4. PUBLISHED_REPORTING

The final consumption layer with two distinct variants based on data use:

**PUBLISHED_REPORTING__SECONDARY_USE**
- Contains only outward-facing objects exposed to PowerBI and other visualisation tools
- For secondary use dashboards supporting population health, research, and service improvement

**PUBLISHED_REPORTING__DIRECT_CARE**
- For data used directly in organising individual patient care
- Subject to additional governance requirements
- Dynamic access controls in place for GP data

**Structure:**
- Objects in PUBLISHED_REPORTING are typically 1:1 views pointing to tables in REPORTING
- No further data transformation should occur at this layer
- Column renaming is permitted for visualisation tools (e.g., "PCT_NAME" → "Primary Care Trust", "A_E_ATTENDANCES" → "A&E Attendances")
- Provides a curated, governed view of analytics-ready data

**External Tool Access:**
- Visualisation tools (e.g. PowerBI) should only access objects in PUBLISHED_REPORTING areas
- Dynamic access controls automatically apply to the One London GP Data based on whether the report is in DIRECT_CARE or SECONDARY_USE environment based on individuals consent preferences

## Partner Managed Databases

### PARTNER_MANAGED_DATABASE

Designed for external partner organisations such as local authority teams.

**Implementation:**
- Project-specific filtering occurs in REPORTING or MODELLING layers
- Dedicated views are created for each partner organisation based on their access requirements
- Objects in PARTNER_MANAGED_DATABASE are manually created 1:1 views that point to these filtered views
- No data transformation occurs in PARTNER_MANAGED_DATABASE - it purely provides access control

**Example:** Islington Public Health team access
- A filtered view is created in REPORTING (e.g., `REPORTING.ISLINGTON_PH.POPULATION_HEALTH_DATA`)
- A corresponding view is manually created in PARTNER_MANAGED_DATABASE that points to this filtered view
- Maintains data governance while enabling collaboration

## Development Workflow

1. **Raw Data Access**: Source data flows into DATA_LAKE as 1:1 views
2. **Initial Transformation**: Create transformations in DEV__MODELLING
3. **[peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process)**: Review code and logic before promotion
4. **Promotion to MODELLING**: Move approved objects to production MODELLING database
5. **Analytics Development**: Build analytics-ready objects in DEV__REPORTING
6. **Production Reporting**: Promote to REPORTING after review
7. **Publishing**: Create appropriate views in PUBLISHED_REPORTING variants

## Example Scenario: Cervical Cancer Screening Report

This simplified example illustrates how data flows through the layers when building a cervical screening coverage report. In practice, the actual tables and transformations are more complex:

### DATA_LAKE
- `DATA_LAKE.GP_DATA.OBSERVATION` - 1:1 view of raw clinical observations (includes screening tests)
- `DATA_LAKE.GP_DATA.PERSON` - 1:1 view of patient records

### MODELLING
Building blocks for analysis:
- `MODELLING.SCREENING.CERVICAL_SCREENING_EVENTS` - Filters OBSERVATION table for cervical screening codes
- `MODELLING.SCREENING.ELIGIBLE_POPULATION` - People aged 25-64 from PERSON table, classified by screening interval:
  - 25-49 years: 3-year recall
  - 50-64 years: 5-year recall
- `MODELLING.SCREENING.SCREENING_HISTORY` - Historical view tracking screening events over time

### REPORTING
Analytics-ready datasets:
- `REPORTING.SCREENING.CERVICAL_SCREENING_STATUS` - Current screening status for each eligible person:
  - Last screening date
  - Next due date
  - Screening history
  - Eligibility status
- `REPORTING.SCREENING.PRACTICE_PERFORMANCE` - Aggregated practice-level metrics:
  - Coverage percentages
  - Benchmarking against NCL average
  - Time series trends

### PUBLISHED_REPORTING__SECONDARY_USE
PowerBI-ready views:
- `PUBLISHED_REPORTING__SECONDARY_USE.SCREENING.CERVICAL_COVERAGE_DASHBOARD` - Renamed columns for clarity:
  - "LAST_SCREEN_DT" → "Last Screening Date"
  - "PCT_COVERAGE" → "Coverage %"
  - Practice-level aggregations for dashboard filters

**Note:** This is a simplified example. Real implementations involve:
- More complex table structures and joins
- Additional data quality checks and transformations
- Multiple source systems beyond GP data
- Detailed business rules for eligibility and exclusions

Historical tracking can exist at multiple layers - MODELLING for building screening histories, REPORTING for time-series analytics.

## Best Practices

- Always start development in DEV__ variants (except DATA_LAKE)
- Follow [peer review](https://github.com/ncl-icb-analytics/snowflake-user-guide/wiki/Peer-Review-Process) process before promoting objects
- Use consistent naming conventions across all databases
- Document business logic and transformations
- Maintain clear lineage from source to published data

## Access Control

- ANALYST and ENGINEER roles have appropriate access to each database layer
- DATA_PLATFORM_MANAGER role manages DATA_LAKE procedures and SOURCE_MAPPING
- Source data visibility is controlled through DATA_LAKE views
- Partner access is managed through dedicated PARTNER_MANAGED_DATABASE objects