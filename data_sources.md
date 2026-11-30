
# Data Sources

This project uses publicly available crime statistics from the Crime Statistics Agency (CSA) Victoria and geographic boundary data from the Australian Bureau of Statistics (ABS).

The datasets were used to analyse recorded crime trends, geographic differences and alleged offender patterns across Victoria, Australia.

## 1. Recorded Offences by Local Government Area

**Source:** Crime Statistics Agency Victoria (CSA)

**Dataset:** Recorded Offences – Year Ending June 2026

**File used:** `recorded_offences_lga.csv`

**Download:** [CSA Recorded Offences Dataset](https://discover.data.vic.gov.au/dataset/data-tables-recorded-offences)

### Purpose

This dataset was used to analyse:

- Statewide recorded offence trends from 2017 to 2026.
- Changes in recorded offences across Victorian Local Government Areas (LGAs).
- Differences between offence divisions.
- Geographic variations in recorded crime.

## 2. Alleged Offender Incidents

**Source:** Crime Statistics Agency Victoria (CSA)

**Dataset:** Alleged Offender Incidents – Year Ending June 2026

**File used:** `alleged_offenders.xlsx`

**Download:** [CSA Alleged Offender Incidents Dataset](https://discover.data.vic.gov.au/dataset/data-tables-alleged-offender-incidents)

### Purpose

This dataset was used to investigate alleged offender incident trends among younger age groups:

- 12–14 years
- 15–17 years
- 18–19 years
- 20–24 years

The analysis uses data from worksheets `Table 02` and `Table 04`.

Rates should be interpreted according to the population denominators specified in the original dataset.

## 3. Local Government Area Boundaries

**Source:** Australian Bureau of Statistics (ABS)

**Dataset:** Local Government Areas (LGA), 2025, GDA2020

**File used:** `LGA_2025_AUST_GDA2020.shp`

**Download:** [ABS Digital Boundary Files](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-3-july-2021-june-2026/access-and-downloads/digital-boundary-files)

### Purpose

This dataset provides geographic boundaries for Australian Local Government Areas.

It was used to support geographic visualisation of crime patterns across Victoria.

The shapefile requires its associated files, typically including:

- `.shp` – Geographic shapes
- `.shx` – Shape index
- `.dbf` – Attribute data
- `.prj` – Coordinate reference system

These files should be kept together.

## Reproducing the Analysis

To reproduce the analysis:

1. Download the three datasets from their respective sources.
2. Extract the geographic boundary files.
3. Ensure the required input files have the names listed above.
4. Place the input files in the same working directory as `victorian-crime-statistics.Rmd`.
5. Install the required R packages:

   - tidyverse
   - readxl
   - plotly
   - scales
   - leaflet
   - sf

6. Open the R Markdown document in RStudio.
7. Knit the document to HTML.

The code uses relative file paths, so the input files must be accessible from the working directory used when rendering the document.

**Note:** Dataset providers may update their downloadable files. Reproducing the original results requires the Year Ending June 2026 releases and the specified 2025 LGA boundaries.

## Data Attribution

The original datasets belong to their respective providers:

- Crime Statistics Agency Victoria
- Australian Bureau of Statistics

Please consult the original sources for dataset documentation, licensing and usage conditions.

## Published Visualisation

The completed interactive analysis is available on RPubs:

[Is Victoria's Crime Wave Everyone's Crime Wave?](https://rpubs.com/laineoli/1470892)
