# Reporting Tracks
1. [Acquisitions](#Acquisitions)
2. [Collection Development](#Collection-Development)
3. [Electronic Resources](#Electronic-Resources)
4. [Holdings Management](#Holdings-Management)
5. [Materials Management](#Materials-Management)
6. [Patron Services](#Patron-Services)
7. [Resource Sharing](#Resource-Sharing)

# Acquisitions
| Name | Description | Priority | Status | Data Source |
| --------- | ----------- | --- | --- | --- |
| [Fund Balance Report](./Fund-Balance-Report) | Review Remaining Fund Balances | P1 | TODO | Custom Report |
| [ILL Print Purchase on Demand](./ILL-Print-Purchase-on-Demand) | Purchases through the ILL Print Purchase on Demand Program | P1 | TODO | Custom Report|
| [Open Orders Report](./Open-Orders-Report) | Search open orders | P1 | TODO | In App Report |
| [Paid Orders](./Paid-Orders) | Review all orders paid in a given time period | P1 | TODO | In App Report | 
| [Unpaid Serials Report](./Unpaid-Serials-Report) | Review unpaid serials | P1 | TODO | Custom Report |

# Collection Development
| Name | Description | Priority | Status | Data Source |
| --------- | ----------- | --- | --- | --- |
| [Circulation Activity Report](./Circulation-Activity-Report) | View Circulation Activity by Location | P1 | TODO | Custom Report |
| [Item Statistics Report]() | Volume count of all items by material type | P1 | TODO | Custom Report |
# Electronic Resources
| Name | Description | Priority | Status | Data Source |
| --------- | ----------- | --- | --- | --- |
| [E-Resources Covered By Agreement](./E-Resources-Covered-By-An-Agreement-Report) | Electronic resources that are covered by an agreement. | P1 | In Progress | TODO |
| [Incorrect Text in URL Field](./Incorrect-Text-in-URL-Field-Report)| Report to check for incorrect metadata in URL field.| P1 | In Progress| TODO |
|Collection Level Links|Report to view all records for a specific publisher/collection| P2 | In Progress | In App (Query search in Inventory app)?|
|Film Expiration Search| How to search 001 and 506 MARC Fields to identify films with expiration dates| P1| In Progress| The 001 field is the HRID in the Instance Record. You can use truncation to search 001 prefixes. We are still exploring how the 506 field can be searched within the same query.| 
|Google Analytics 856 Records Viewed|Monthly. Check links that people are viewing for 404s to delete broken links, investigate odd links.| P3| In Progress |In App (Query search in Inventory app)|
|Incorrect text in URL field.|Query to monitor errors in link metadata|P3|In Progress| In App (Query search in Inventory app)?|
|Serials Solutions print holdings| Query run on a quarterly basis to send print serial holdings to Serials Solutions.|P3|In Progress|Unknown on whether this report will be needed, given compatibility of FOLIO/EBSCO.|

# Holdings Management
| Identifier | Name | Description | Priority | Status | Data Source |
| --------- | --------- | ----------- | --- | --- | --- |
| | Holdings to OCLC|Gathers any records cataloged within a week period that were not part of a dataload.|P1|In Progress| In App (Query search in Inventory app) or just exporting full Inventory records?)|

# Materials Management
| Identifier | Name | Description | Priority | Status | Data Source |
| --------- | --------- | ----------- | --- | --- | --- |
| MM 001 | [Missing Books Report](./Missing-Books-Report) | This reports produces a list of items in a specific location that have an item status of "missing." | P1 | TODO | Cornell Query | 


# Patron Services
| Name | Description | Priority | Status | Data Source |
| --------- | ----------- | --- | --- | --- |
| [Course Reserves](./Open-Reserves-Titles-List-Report) | A list of course reserves by title. | P1 | In Progress | TODO |
| [Items to Charge Late Fees](./Items-to-Charge-Late-Fees) | Final check of items before charging late fees | P1 | TODO | Custom Query|
| [Patrons That Have Items](./Patrons-That-Have-Items-Report) | A list of patrons and the items they have. | P1 | TODO | Custom Query |
| [Overdue Items](./Overdue-items) | Create a list of overdue items | P1 | TODO | Custom Query | 

# Resource Sharing
| Name | Description | Priority | Status | Data Source |
| --------- | ----------- | --- | --- | --- |
