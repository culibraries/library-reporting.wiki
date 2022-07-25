## Name
Circulation Activity Report

## Description
We should be able to pull the number of checkouts, recalls, holds, and renewals by location, patron type, and classification. 

## Fields
The circulation data can be found in the Circulation Log. When you complete a search in the Circulation Log, you will see the following fields: 

* User Bardcode
* Item Barcode
* Object
* Circ Action
* Date
* Service Point
* Source
* Description

You can click on the Action Icons to see Loan Details or User Details. This information is found in the Users App. The fields we need from here include: 

* Patron Group (from Users)
* Patron Department (if we capture this in Users)
* Effective Call Number String (from Loan Details)
* Loan Policy (from Loan Details)
* Location (from Loan Details)
* Item Status (from Loan Details)

## Data source name
* FOLIO Analytics - Cornell University [may have a report](https://github.com/cul-it/cul-folio-analytics/blob/main/canned_reports/CR108/CR108_README) that already meets most of our needs. 
* There is derived table called [loans_items](https://github.com/folio-org/folio-analytics/blob/main/sql/derived_tables/loans_items.sql) that should also meet most of our needs. 

## History
Historically, usage information was pulled in Sierra using Create Lists, or through the Web Management Reports. Copies of web Management Circulation Reports can be found here: 
See Sierra Web Management Reports: Q:\Circulation\Sierra Web Management Reports 

## How To Run
Requires tweaking of a custom query. The query should allow the user to filter by location and date range. 
