## Name
Circulation Activity Report

## Description
We should be able to pull the number of checkouts, recalls, holds, and renewals by location, patron type, and classification. 

## Fields
Required with some caveats below. Report data consists of data fields (also referred to as columns). This can be a simple bulleted list of the data fields or columns that are in the report.

Not all reports require that their fields be documented however and it is up to the report author to decide what to document. For example, for reports which may be run inside of FOLIO (an "in-app report") it may be enough to state that the report is available there. For SQL reports, it may be enough to provide a link to the report itself.

## Data source name
Required. Where the data for the report comes from. A label. Examples include:
* LDP UI
* FOLIO Analytics - An existing community-generated SQL report will work
* Query Builder - Basically a completely new report from scratch
* FOLIO In-App Report (with app name)
* LDLite
* Other sources outside of FOLIO

## How To Run
Required. Instructions for how to run the report. For example, for an in-app report (a report that can be generated through the FOLIO UI), it is enough to state how to navigate to the section of FOLIO and perhaps provide some instruction if needed on how to use the UI to generate results. For reports that require SQL execution, instructions should include how to run the SQL using an SQL client.

## History
Optional. How has this report been used in the past? What system was utilized in the past to generate the data for this report. Sierra? Other library systems? What was the query that worked in the historical system?

# What Should Not Be Included In Documentation
Ephemeral items should not be included in the report documentation. For example, the following items may more properly be placed into the Github Issue associated with the report because they are ephemeral:
* Work estimates
* Priority
* Data field mapping between Sierra and FOLIO

