# Use Case Acceptance Criteria (Back End)

* Catalog Item Validation
   - schema validation 
        - required fields 
            - fields: should have name,description,card-type,organization,date-added,links
            - links: should have at least 1 link
            - link: 
                - required fields: description, url, type
            - organization:
                - required fields: name, url
   	    - optional fields
            - fields: can have date-modified,tags,country-region,year-period,used-by,evaluation-metrics, data-columns, sample-data 
            - no other fields allowed (invalid field name)
 
   - field validations
        - acceptable field values
            - filename: lower-case + dash allowed characters (ensure uniqueness + nice looking url ids )
            - country-region: should exist in validation/regions.txt
        - links
            - url: should be a valid public link (tested via `requests.get` to return 200 response code)

        - datasets
           - csv validations
               - hxl tags: error message to point to hxlstandard
               - skip hxl tag validation: warning and reco to install hxl tags

           - geojson validations

       
* Catalog Item Processing/Generation
        
   - url conversions
       - github 
           - datasets: conversion to rawgithubsercontent
       - google drive
           - conversion to use googlestorageapis link
   - data preview extraction
       - data columns
           - csvs: extract headers
       - sample data
           - csvs: extract 10 rows (including hxl tags)
   - geojson dataset image generation
       

* Additional scripts
   - hxl tag generation for csvs
   - image generation
       - pregenerated admin boundaries

* Documentation
   - Contribution guidelines