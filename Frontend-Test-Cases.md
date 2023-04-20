# Frontend Test Cases

## Introduction

This document lists the test cases for each feature under a user story. All features included are frontend-related.

As a data scientist / data analyst / programme specialist, I want to see a list of all models / results in the catalogue #1

1. Landing page

Test 1: The correct elements are visible in the landing page.

Steps:
1. Visit the link
2. Check the elements in the landing page.

Expected output:
The user should see the ff elements in the landing page:
- header
- hero
- browse by tags
- browse by country/region

Test 2: Auto-populate filter

Steps:
1. Go to the landing page
2. Click on a tag
3. Verify if the tag is auto-populated in the filters

Expected output:
The tag should be auto-populate in the filters and the search results should be updated.

Test 3: Clicking on the tag in the landing page should reset the filters

Steps:
1. Go to the catalogue page
2. Select any filters
3. Go to the landing page
4. Click on the tag

Expected output:
Once redirected to the catalogue page, all the other filters should be reset and the only filter populated is the selected tag

Test 4: Auto-populate search term

Steps:
1. Go to the landing page
2. Type the search term "pov" on the search box
3. Click on the search icon

Expected output:
Once redirected to the catalogue page, the search bar should be auto-populated with the search term and search results should be updated.

Test 5: Searching from the landing page should reset the filters

Steps:
1. Go to the catalogue page
2. Select any filters
3. Type the search term "pov" on the search box
4. Click on the search icon

Expected output:
Once redirected to the catalogue page, all the other filters should be reset and the search box should be auto-populated with the search term.

---------------------------------------------------------------------------------------------------------

2. List of dataset and models

Test 1: Correct elements should be displayed.

Steps:
1. Visit the link
2. Click on the catalogue page button in the header

Expected behavior:
In the catalogue page, the ff elements should be present:
- filters section
- search box
- number of results
- list of search results

Test 2: By default, all models and datasets should be displayed.

Steps:
1. Visit the link
2. Click on the catalogue page button in the header

Expected behavior:
In the catalogue page, the # of results available should be equal to the total number of catalogue items.

Test 3: Clicking on a search result should redirect the user to the selected catalogue item page.

Steps:
1. Visit the link
2. Click on the catalogue page button in the header
3. Click the first search result

Expected behavior:
The user should be navigated to the catalogue item page with the same id as the search result they selected

---------------------------------------------------------------------------------------------------------

3. Searchbox

Test 1: 