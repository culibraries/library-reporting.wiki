This is the central repository for CU Boulder's FOLIO reporting queries that run on the Library Data Platform (LDP).  Reports are database queries written in SQL that can be used to extract data from MetaDB.

# File Organization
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
