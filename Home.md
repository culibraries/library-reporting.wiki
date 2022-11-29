This is the central repository for CU Boulder's FOLIO reporting queries that run on the Library Data Platform (LDP).  Reports are database queries written in SQL that can be used to extract data from MetaDB.

# File Organization - Where to find reports
![File Structure image](https://github.com/culibraries/library-reporting/blob/main/images/fileStructure.png)

The top folder containing all the MetaDB report queries is [metadb/report_queries/](https://github.com/culibraries/library-reporting/blob/main/metadb/report_queries/). 

Within the top folder ***metadb/report_queries/***, reports are divided into tracks (ie: acquisitions, patron_services, etc).  Each track holds a number of reports named after the track abbreviation and a number.  For example *PS100* for the report query numbered 100 in the Patron Services track.

Each report has two files:
* An sql file containing the report's SQL query.
* A README file containing information about the report.

Templates for these two files can be found in the [example-report folder](https://github.com/culibraries/library-reporting/tree/main/example-report).

A Table of Contents linking to each report is provided in [metadb/report_queries/README.md](https://github.com/culibraries/library-reporting/blob/main/metadb/report_queries/README.md).

# Utilizing FOLIO LDP Community Contributions
The FOLIO LDP community has a similar repository containing Report queries called [FOLIO Analytics](https://github.com/folio-org/folio-analytics).  FOLIO Analytics may be used as a starting point for CU Boulder's own Report queries.

There are a few documents that you may find helpful when attempting to map reporting needs to resources in FOLIO.
* **[Sierra vs FOLIO](https://docs.google.com/spreadsheets/d/1cKzZ4nt_vESqxObsnvdmOKdkPb041ZqMtbc2bXEkjmU/edit#gid=0)** - A spreadsheet that provides an overview of our github issues and Sierra search parameters, among other things.
* **[The FOLIO Schema Parser](https://docs.google.com/spreadsheets/d/1m_Cq_GmZX37gJPEjVWt9eOLXskUjSLUb-8KapWj0SIw/edit#gid=474441456)** - Provides a mapping between FOLIO modules, the LDP table name, and the properties available in that table. Crucially, it provides a description of each property.
* **[Metadb table names](https://docs.google.com/spreadsheets/d/19iP5hnUHqCuGMM5OQKdUWMNCT75ZK3EDa0Vx8LgUZ24/edit#gid=792519514)** - The LDP table name, mapped to Metadb table name. No description of each but see above for that.
* **[CU Holdings/item map](https://docs.google.com/spreadsheets/d/1x-yT87CUJpNErJvbZ0lWREl1CghvyFOfA7jRZzyzBOw/edit)** - From our Sierra to FOLIO data migration work. The mapping is of the source bib MARC field to the FOLIO field.
* **[General help on mapping MARC in FOLIO](https://wiki.folio.org/display/FOLIOtips/MARC+Mappings+Information)**
