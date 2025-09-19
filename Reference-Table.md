Reference tables

Reference, or lookup data is defined here as data which is static, or updates infrequently.

## Location
* OneLondon managed reference data is located in "Dictionary"."dbo" as a share. Note the difference in naming convention to NCL managed tables.
* NCL managed reference data is located in MODELLING.LOOKUP_NCL.

## Source
* All new data ingested into Snowflake should pass through the bronze layer first. For NCL managed reference data, that means source data should be ingested into DATA_LAKE__NCL before being transformed and combined with other reference data in MODELLING.LOOKUP_NCL in the silver layer.

## Documentation
* Please use the description field in reference tables to describe the purpose and use of the table. These descriptions are the source of documentation, and should not be repeated on the wiki.

## Ownership and review
* Unless otherwise stated, NCL managed reference tables are maintained by the data management team. The data management team will prune tables which are duplicated, and are responsible for informing analyst users of changes.
* Reference tables are periodically reviewed by the Reporting Standards Group, making changes and deciding on conventions such as what the local short name for providers should be.