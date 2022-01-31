Report needs to export a list of materials on course reserves, organized by Course Name and Section. 

This information can be viewed within the Courses App, but data cannot be exported. 

There are currently no FOLIO Analytics reports or derived tables that we can fall back on. Custom query will have to be built from scratch. 

Stakeholders:
- Reserves Pod (Amber Thompson (Norlin), Katerina Allmendinger (Music), Chris Lovejoy (Business), Theresa Ortega (Engineering) and David Carr (Earth Sciences)

Requirements
 - FILTER by Location, Course, Instructor, Start/End Dates

MetaDB: 
The Courses App currently deposits information into the following MetaDB schema: folio_courses. There are separate tables for
- courses
- copyright statements (coursereserves_copyrightstates(_; _t; _t_): List of copyright statements that can be applied to a reserve
- course listings
- course names
- course types
- departments
- instructors
- processing states
- reserves
- terms
- rmb internal, index, job tables


