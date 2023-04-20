# Use Case Acceptance Criteria (Back End)

## Catalog Item Validation [backlog item #123](https://github.com/thinkingmachines/unicef-ai4d-research-bank/issues/123)
   - schema validation 
        - required fields 
            - [ ] fields: should have name,description,card-type,organization,date-added,links
            - [ ] links: should have at least 1 link
            - link: 
                - [ ] required fields: description, url, type
            - organization:
                - [ ] required fields: name, url
   	    - optional fields
            - [ ] fields: can have date-modified,tags,country-region,year-period,used-by,evaluation-metrics, data-columns, sample-data 
            - [ ] no other fields allowed (invalid field name)
 
   - field validations
        - acceptable field values
            - [ ] filename: lower-case + dash allowed characters (ensure uniqueness + nice looking url ids )
            - [ ] country-region: should exist in validation/regions.txt

        - links
            - [ ]url: should be a valid public link (tested via `requests.get` to return 200 response code)
            - [ ]type: valid values: dataset-raw-csv, code-notebook, research-paper, limitations, training-dataset-geojson, model-weights, dataset-raw-geojson, repository, training-dataset-csv

        - datasets
           - csv validations
               - [ ] check if actually a csv (w/o reading the whole file)
               - [ ] hxl tags: error message to point to hxlstandard
               - [ ] skip hxl tag validation: warning and reco to install hxl tags

           - geojson validations
               - [ ] check if valid geojson file (w/o reading the whole file)


       
## Catalog Item Processing/Generation [see backlog item #124](https://github.com/thinkingmachines/unicef-ai4d-research-bank/issues/124)
        
   - url conversions
       - github 
           - [ ] datasets: conversion of url to raw.githubsercontent.com
       - google drive
           - [ ] conversion to use googlestorageapis link
   - data preview extraction
       - data columns
           - [ ] csv: extract headers
           - [ ] geojson: extract properties from 1st feature item in feature collection + add geometry
       - sample data
           - [ ]csv: extract 10 rows (including hxl tags)
           - [ ] geojson: extract 10 feature items and convert properties into tabular form + add geometry
          
   - geojson dataset image generation
       - [ ] generate image based on geojson data to be used as detail image
       - [ ] use admin boundaries if geojson file size exceeds 50MB
       

* Additional scripts
   - hxl tag generation for csvs
   - image generation
       - pregenerated admin boundaries

* Documentation
   - Contribution guidelines

_Note: A check mark on the checkbox means an automated test has been implemented that checks if that functionality is working_