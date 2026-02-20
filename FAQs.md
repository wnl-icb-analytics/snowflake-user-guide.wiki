**I don’t understand why we have created so many different databases in the warehouse and I’m finding this really confusing. Is there a quick guide?** 

The warehouse design is based on industry best practice and promotes the idea of moving data from an unprocessed or raw state to one which is cleaned and transformed, and ready to use for reports and analytics.  

Over time, analysts will have access to more and more ‘reporting ready’ data in which to turnaround requests more quickly and/or spend more time analysing, adding insight and ‘storytelling’ with data, rather than cleaning, transforming and extracting, and understanding the nuances of each individual dataset. Not all these building blocks are in place yet, and this will be an incremental process, so it is understandable if we are not fully reaping the benefit of this design yet. As more data is cleaned and transformed, this will save time in future as this will only need to be done once. This also helps with consistent reporting, definitions and promotes the use of Reproducible Analytical Pipelines (RAP) which we need to adopt as a team. 

There are more databases listed within the Snowflake environment than most team members need to worry about; the main areas are listed below: 

**DATA_LAKE** 

This is where the raw data supplied by OneLondon is loaded. Each schema corresponds to a schema within the SQL Sandpit environment. All objects within this data warehouse are views (but are select * from the original tables). Please refer to the table DATA_LAKE/CONTROL/SOURCE_MAPPING.  

Over time, you can expect to spend less and less time dealing with data directly in this database.  

Note that if OneLondon adds a new database, schema or table centrally, the Data Management team need to facilitate the load of this into the NCL Snowflake environment as it will not happen automatically. 

 
**DATA_LAKE__NCL** 

This is where locally-managed raw data is stored. This should be the only location to where data is imported. 

**Dictionary** 

This is the OneLondon Dictionary which holds centrally-supplied reference tables. It sits outside DATA_LAKE as the schema names are in some cases the same as those for other objects. 

**MODELLING (and DEV__MODELLING)**

This is where the raw data is cleaned and transformed. It is likely to remain at record level and not have calculations applied. Over time, there should be less and less transformation and cleansing required by analysts as this will have already been done. You should check what is already available in this environment before creating new cleansed objects. Objects should be built in dataset-specific schemas and are intended to be used for multiple reports. 

The sort of activities you would undertake in MODELLING include: 

De-duplication 

Correction for data quality issues 

Removal of unnecessary fields 

Re-shaping the data 

Transformations in MODELLING should be thought of as a ‘once for all’ approach so should not be too niche for a specific reporting use case. 

You will also find common reference tables in the LOOKUP_NCL schema. 

 
**REPORTING (and DEV__REPORTING)** 

REPORTING contains business ready data – that is, clean, well-structured data with useful measures and aggregations applied. 

There are two types of objects within REPORTING: 

Marts and generic datasets which can be used for a variety of downstream use cases. For example, a table holding the number of admissions per patient per year. 

Report-specific objects which will be the building blocks of reporting outputs. 

The sorts of activities you would undertake in REPORTING include: 

Aggregation 

Filtering 

Adding calculations 

Adding business logic 

The final step of your process in REPORTING will be to create the outputs which will link to your reporting product. All that is generally left to do in PUBLISHED is re-name the fields to ‘report friendly’ names. 

 

**PUBLISHED_REPORTING__DIRECT_CARE (and DEV equivalent)**

These contain the objects that link to your reporting outputs. In this database, build objects which feed direct care products – ie those which will be used by clinicians to individually identify patients (they will have the re-id function built in). 

Create a new schema for each report. 

 
**PUBLISHED_REPORTING__SECONDARY_USE (and DEV equivalent)**

These contain the objects that link to your reporting outputs, where the reporting output is for secondary use (most team outputs). 

For routine reports/dashboards and significant projects – create a new schema. 

For ‘ad hoc’ work / short projects – use the AD_HOC schema, and create your objects prefixed with ‘ID’+ID number from work log (eg ‘ID234_AE_ATTENDANCES_BY_AGE’). 

 
**How do I find objects in the warehouse and how do I know what is ok to use?**

The easiest way to find objects is to use the search function at the top of the left hand menu. 


You should only use objects built in the production MODELLING or REPORTING warehouses for outputs – not those in the DEV environments. These objects must not be altered without consulting the owner and doing a full risk assessment of other dependencies on these objects. 

Reference tables to use are in MODELLING / LOOKUP_NCL      

MainData objects to use are in REPORTING / MAIN_DATA 

 
**I heard that we must not use CASE WHEN statements in our code. Is this true?**

No. We are simply encouraging everyone to consider whether a reference table which other team members could utilise in future would be a better option. If you find yourself defining age bands, shortened provider or borough names etc within the code via a case statement, other team members are likely to need the same for their reports so build a reference table. This also promotes consistency between reporting outputs. 

 
**What does ‘breaking up’ or ‘modularising’ code mean?**

Essentially we are trying to avoid long scripts which are difficult to unpick and understand. We are therefore encouraging everyone to consider how they might break up their code into smaller parts, and the architecture of the Snowflake environment supports this. For example, if you are using any of the following, this may prompt you to consider whether you should break up the code into smaller parts: 

Temp tables 

CTEs 

CASE statements 

Subqueries 

 
**How do I add a new reference table?**

First, check to see whether it already exists, either within the Dictionary database, or within MODELLING / LOOKUP_NCL. If there is something similar within LOOKUP_NCL but not exactly what you need, co-ordinate with the owner (their details should be in the description) to see if it could be added to or amended. Ensure you do a full risk assessment of dependencies if you make any changes.  

If you are missing lookups for a national dataset supplied via OneLondon, raise a ticket to have this added. You may still need to create a new local reference table while this is being actioned. 

Assuming you need to create a new reference table:  

Import the raw data into an appropriately named table in DATA_LAKE__NCL / ANALYST_MANAGED 

Build object(s) (with transformation if necessary) within MODELLING / LOOKUP    

Ensure you complete the Description details with the source of the reference and your name as owner.  

As owner, you are responsible for keeping this up-to-date 

The Data Management team can assist with the creation of reference tables. 

 

**Why do all reporting outputs need to be created as objects in one of the PUBLISHED_REPORTING schema?**

This is one of the biggest changes to our ways of working, so it will take some getting used to. All reports / analytical insights which leave the team – on a dashboard, report or other analytical output – need to be based on one or more objects within the PUBLISHED_REPORTING schema, and should be linked to Power BI, Excel or another reporting output properly. No-one should be copying and pasting outputs from Snowflake into Excel in an output for a stakeholder.  

Note that automatic refreshes of Power BI reports will only be enabled for objects built within these schemas. 

Why are we doing this? 

We have full transparency of what data is leaving our secure environment. This is especially important now we have GP data within the warehouse which contains more sensitive and comprehensive information about individuals than is available with the commissioning datasets many team members are more familiar with. 

The restriction on Power BI automatic refreshes reduces the risk of data being shared inappropriately. 

As all reporting outputs (eg Power BI, Excel) are linked to an object, this makes troubleshooting, amending and replicating easier. 

Where views are used (although views do not have to be used), the code is embedded so there is further transparency, and this negates the need to save scripts separately. 

 

Are there any exceptions to this? 

No, not for stakeholder-facing outputs. All work should be logged and there should be a clear audit trail to the output. If you feel there is a use case where this is not appropriate, please flag to the Reporting Standards Group. 

There may be times when a formal output in Excel, Power BI, slides etc is not required – eg for a FOI request or ‘quick pull’ of data. In these instances, an object should still be built (which may be a simple view) so it can be replicated in future. 

For experimental work which is not leaving the team, there are more flexibilities. 

**Do all reporting objects need to be created as views?** 

No. Build the most appropriate object for your reporting output. If you are unsure what object is most appropriate, consider starting out with a view. 

**Are we banning Excel?**

No. It is likely there will be a requirement for some reports and other outputs to continue to be produced in Excel, either because it is the best tool for a particular job or strong stakeholder preference (although analysts should guide and advise, as experts). However, new dashboards should be built in Power BI as default, and this should be considered for ad hoc/project work, as well as utilising the visualisations available within Snowflake (eg Seaborn), other Python packages, and r. 

In future, there should be fewer outputs which are simple “data pulls” and therefore you will need to select the most appropriate medium to answer the analytical question you have been asked. 

**Where do I build new objects in the different environments and how do I name these?**

Within MODELLING, build your object in a schema specific to the dataset you are working on. There should not be report-specific schemas in this layer – report-specific schemas in MODELLING may be moved or removed by the data management team after consulting the Reporting Standards Group 

 
Within REPORTING, there are two scenarios: 

There will be some common data marts and objects that will be used in multiple reporting outputs. These should be stored in appropriately named schemas (eg MainData). 

There will be other objects which are report-specific and are not expected to be used in other reports (but may be). For routine reports/dashboards or significant projects, a separate schema should be created. For ad hoc/shorter project work, use the AD_HOC schema and name your objects prefixed with ‘ID’+ the ID number from the work log. 

Within the PUBLISHED_REPORTING databases: For routine reports/dashboards or significant projects, a separate schema should be created. For ad hoc/shorter project work, use the AD_HOC schema and name your objects prefixed with ‘ID’+ the ID number from the work log. 

  
**Will all reports/analytical outputs require me to work in all the different layers?**

No, and, over time, this should become less likely. Over time, most work analytical work will be done in REPORTING and PUBLISHED. 

For simple requests based on existing REPORTING datasets (eg MainData), you can write your published output object straight in PUBLISHED_REPORTING. 

 
**When working in different layers, do these need to be sequential, or can I ‘skip’ layers?** 

In most cases, the pipeline will be DATA_LAKE to MODELLING to REPORTING to PUBLISHED. 

If you are working in MODELLING, you would not be using objects in REPORTING or PUBLISHED. 

There may be some fringe cases where the ‘MODELLING’ phase could be skipped if the raw data is considered clean enough to use downstream in the process, although care should be taken to ensure naming conventions are adhered to downstream. 

**Where do I store my scripts and how do I do this?**

A working group has been set up to develop recommendations. Please speak to Marco for more details.

 
**I don’t have time to work like this**

We do expect that the new ways of working will increase the time it takes to produce work in the short-term. When you are negotiating deadlines, please factor in additional time and make stakeholders aware of the reasons for the longer timeframe, and your Head of Analytics/Assistant Director of Analytics will support you with these conversations and prioritisation. This is a significant change, but it will get easier. 

 
**Can I still use the SQL Server Sandpit?**

No. All work should now be built in Snowflake. If there is a reason you think you need to use the Sandpit for anything, please flag this to your line manager / any of the management team and we will support you accordingly. As at February 2026, there are a handful of live reports still running off SQL Server as migration is finalised. 

 

**I have a new request, where do I start?**

Log the request 

Has anyone done anything similar before? Check the log. 

Is this information available within an existing routine report / dashboard? If not, could it be added easily if you think it would have multiple use cases? 

Do you think this data should be available via a routine report / dashboard? If yes, flag to your manager/team lead but continue with the below steps. 

What data sources do you need for this request? If all the data you need is already in the Snowflake environment… 

First step: check ‘reporting ready’ datasets within REPORTING – these should be clean and ready to use. Depending on the complexity required, you may need to create new report-specific objects in REPORTING, or for simple aggregations using MainData, you can build straight in PUBLISHED. 

If not available in REPORTING, is there transformed data within MODELLING you could utilise? If this is the case, use this to build in REPORTING and, finally, in PUBLISHED. 

Otherwise, look to transform and clean DATA_LAKE data in MODELLING, add insight in REPORTING and build your report objects in PUBLISHED. 

If you need to ingest a new data source, see FAQ below. 

 

**How do I ingest a new data source?**

It depends – talk to the data management team about your requirements. 


**When should I be using DEV_ environments?**

MODELLING, REPORTING and both PUBLISHED_REPORTING databases all have ‘DEV’ variants. These are intended for development of work which can take place away from any live reporting objects / production environments. If you are making changes to live reports, you must use the DEV environment. DBT tooling makes switching between DEV and PROD environments easier. Otherwise, it is good practice to do so but not essential, especially not for relatively quick work. 

 
**Why do I need my code to be peer reviewed?**

To ensure we are delivering high quality work, which is reproducible, and to promote continuous improvement in the team. 


**When should my code be peer reviewed?**

Before a change is made to production. Making small changes and testing and reviewing frequently will help make reliable and high-quality changes. 

 
**What should the peer review be checking?**

Have objects been built in the right place? 

Does it use the correct naming conventions? 

Have reference tables been used appropriately rather than lots of ‘case whens’ (etc)? 

Does the code produce what was intended? Are joins and where clauses correct? 

 

**How do I show my code has been peer reviewed?**

Add comment to the code. For example, ‘Code written by PS 9/9. Peer reviewed by EB 10/9’   

 

**I just want to play around with some data/test something out. How do I do this?**

If you want to ingest data for testing/playing, it can be imported to DATA_LAKE_NCL / SCRATCH. Items in here will be automatically deleted after 30 days. 

For downstream testing and experimenting, use worksheets or the appropriate DEV environment. 

 

**What is DBT and when should I consider using it?**

Eddie has prepared a useful introduction here: https://dbt-presentation.vercel.app/  

Please speak to Eddie or Emily for further information. 

 

**How do I use r with Snowflake?**

We are currently (January 2026) trialling software which integrates the use of r with Snowflake. Please speak to Emily for further details.
