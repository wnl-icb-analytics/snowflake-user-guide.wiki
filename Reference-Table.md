Reference tables

Reference, or lookup data is defined here as data which is static, or updates infrequently.

## Location
* OneLondon managed reference data is located in "Dictionary"."dbo" as a share. Note the difference in naming convention to NCL managed tables.
* NCL managed reference data is located in MODELLING.LOOKUP_NCL.

## Source
* All new data ingested into Snowflake should pass through the bronze layer first. For NCL managed reference data, that means source data should be ingested into DATA_LAKE__NCL before being transformed and combined with other reference data in MODELLING.LOOKUP_NCL in the silver layer.