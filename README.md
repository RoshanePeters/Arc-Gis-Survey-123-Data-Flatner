# Survey123 Data Flattener

An R script that turns Survey123 WQM Sonde Maintenance Form exports into one clean, readable spreadsheet. Field maintenance records can then be reviewed without digging through multiple linked tables.
## Before and After


**Before: raw Survey123 export**
<img width="1561" height="1093" alt="image" src="https://github.com/user-attachments/assets/686301ac-b24d-42b5-a516-b45d57905b6f" />

**After: flattened report**

<img width="2520" height="1174" alt="{142A3C3F-71A9-4261-9997-5ECB9672E4D8}" src="https://github.com/user-attachments/assets/4b1de91d-9ff1-4173-9ea3-199566423014" />

## Purpose

Survey123 exports split form responses across several linked tables. That makes the data hard to read, filter or share with coworkers who just need to see what was done to each sonde.

This script joins those pieces into a single flat table, with one row per maintenance record. It's ready to open in Excel and easy to review by sonde, station or date.

## What It Does

1. **Prompts you to pick the Survey123 export file** through a file selection window, so no file paths need editing
2. **Reads the linked tables** in the export
3. **Joins them into one flat table** using the survey's record IDs
4. **Cleans up the output:** readable column names, consistent dates, and the Pass/Fail check fields kept front and center
5. **Writes one Excel sheet** that coworkers can open, sort and filter

## How to Use

1. Export the WQM Sonde Maintenance survey data from Survey123
2. Open the script in RStudio and click **Source**
3. Select the export file when the file window pops up
4. Open the flattened Excel file from the output location

## Requirements

- R and RStudio
- R packages: [list the packages your script loads, e.g., readxl, dplyr, openxlsx]
- On restricted networks, packages can be installed with a `smart_install()` helper instead of `install.packages()`

## Future Plans

- Pull data directly from the organization's ArcGIS portal, so no manual export is needed
- Build a live ArcGIS dashboard of sonde maintenance results, filterable by Sonde ID, station and date

## Tools

- R / RStudio
- ArcGIS Survey123
- Excel (output)
