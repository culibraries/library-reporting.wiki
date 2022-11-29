This is the central repository for CU Boulder's FOLIO reporting queries that run on the Library Data Platform (LDP).  Reports are database queries written in SQL that can be used to extract data from MetaDB.

The FOLIO LDP community has a similar repository at [FOLIO Analytics](https://github.com/folio-org/folio-analytics).  FOLIO Analytics may be used as a starting point for CU Boulder's own Report queries.


# File Organization
![File Structure image](https://github.com/culibraries/library-reporting/blob/main/images/fileStructure.png)

The top folder containing all the MetaDB report queries is [metadb/report_queries/](https://github.com/culibraries/library-reporting/blob/main/metadb/report_queries/). 

Within the top folder ***metadb/report_queries/***, reports are divided into tracks (ie: acquisitions, patron_services, etc).  Each track holds a number of reports named after the track abbreviation and a number.  For example *PS100* for the report query numbered 100 in the Patron Services track.

Each report has two files:
* An sql file containing the report's SQL query.
* A README file containing information about the report.

Templates for these two files can be found in the [example-report folder](https://github.com/culibraries/library-reporting/tree/main/example-report).

A Table of Contents linking to each report is provided in [metadb/report_queries/README.md](https://github.com/culibraries/library-reporting/blob/main/metadb/report_queries/README.md).


# Git Branching Policy
The Git branching policy for this repo will use two primary branches: *develop* and *main*
* *develop* branch contains currently worked on new features or defect fixes slated for the next release.
* *main* branch contains the last released reports.  Only Pull-Requests from develop with a review should be allowed on the *main* branch.

Developers will wish to create *feature* branches off of the *develop* branch to work on features before merging their changes into the develop branch, possibly as a squash-merge.


# Project Page
This repo makes good use of the GitHub Project page.  As reports are being developed, report development information grouped [By Track](https://github.com/orgs/culibraries/projects/22/views/4) has useful information on each report being developed.