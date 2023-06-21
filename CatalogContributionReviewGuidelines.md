# Catalog Contribution Review Guidelines

## Introduction

This document presents our recommendations for the maintainers reviewing the Pull Requests made by 
potential catalog dataset/model contributors. It also delves into the automated scripts (Github Actions) that are automatically triggered during the creation of a Pull Request (PR) as well as the approval and merging of those PRs
which result in their deployment and inclusion in the list of datasets/models available in the research bank site.

## Objectives

- The primary objective of the review process is to ensure the quality of the datasets/models being added or updated in the catalog entries made by external contributors.

- The current validation process helps towards these goals by providing automated checks, but not all of the guidelines can be automated and it falls to the maintainers of the site to ensure that additional checks, some of them manual, administrative processes are completed before the maintainers approve the PR. 

## Automated Checks

The following automated checks are performed on _new_ or _updated_ catalog entries (Previously validated entries
are not revalidated in order to speed up processing time)

- Any URLs provided in the organization, links and alternate format (`alt_format`) and evaluation metric links are all validated if they are publically accessible.
- The contents of `csv` datasets are checked if contain `hxl` tags unless the `skip-hxl-tag-validation` flag is set to `true`
- There is no other validation of the contents of the datasets themselves, so it is assumed that the contributor has checked on the integrity of the provided datasets.
- It is recommended that the maintainers ensure that the contents of the links being contributed have been checked and verified.

## Processing

Once the catalog items have been validated, some of the processing for the datasets include fetching the first few lines from the datasets themselves in order to provide a preview. 

For the first available geojson dataset (assuming the file is less 150MB), a image is generated using the geojson file which provides map preview of the datasets geographical coverage. The processing can fail if the geojson dataset provided are not valid.

## Checking the Organization 

The contributor of the catalog item should be a valid and authorized representative of the organization contributing the dataset/model to the research bank, however, the verification of the identity can only
be done manually by the maintainers (e.g. email address and other relevant information provided by the contributor) 


