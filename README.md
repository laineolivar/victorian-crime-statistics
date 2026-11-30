
# Victorian Crime Data Visualisation

An interactive data visualisation project exploring crime trends, geographic patterns, and youth offending across Victoria, Australia, using R.

🌐 **[View the Interactive Visualisation on RPubs](https://rpubs.com/laineoli/1479627)**

## 📌 Project Overview

This project analyses Victorian crime statistics to identify and communicate trends in recorded offences across different geographic areas, offence categories, and age groups.

Using publicly available crime data, the project presents four interactive visualisations that explore changes in crime over time, differences between Local Government Areas (LGAs), and patterns in youth offending.

The aim is to transform complex datasets into accessible, informative visualisations that support data-driven insights.

## 🛠️ Technologies Used

- **R** – Data processing, analysis, and visualisation
- **dplyr** – Data manipulation and transformation
- **tidyr** – Data cleaning and reshaping
- **readxl** – Importing Excel datasets
- **ggplot2** – Statistical data visualisation
- **plotly** – Interactive charts and tooltips
- **R Markdown** – Reporting and documentation
- **RPubs** – Publishing the interactive visualisations

## 📊 Visualisations


## Data Visualisations

### 1. Statewide Crime Trends

Examines recorded offences across six offence divisions in Victoria
between 2017 and 2026, highlighting differences in crime trends.

![Statewide Crime Trends](images/statewide-trends.png)

### 2. Geographic Crime Patterns

An interactive choropleth map comparing changes in recorded offence
rates across Victoria's 79 local government areas.

![Geographic Crime Patterns](images/geographic-patterns.png)

### 3. Local Crime Patterns

A heatmap comparing percentage changes across six offence divisions
in 12 selected Victorian LGAs between 2022 and 2026.

![Local Crime Patterns](images/localcrime-patterns.png)

### 4. Youth Offending Trends

An interactive line chart exploring alleged offender incident rates
across four age groups from 2017 to 2026.

![Youth Offending Trends](images/youth-trends.png)

### 5. Offence Types by Age Group

A 100% stacked bar chart comparing the composition of alleged
offender incidents across four age groups in 2026.

![Offence Types by Age Group](images/offence-types.png)

## 🗂️ Data Sources

The analysis uses publicly available datasets, including:

- **Crime Statistics Agency Victoria (CSA)** – Recorded offences and alleged offender statistics
- **Australian Bureau of Statistics (ABS)** – Geographic boundary data for Australian Local Government Areas

Data preparation involved cleaning and restructuring datasets, handling missing values where appropriate, and transforming data into formats suitable for visualisation.

## 🔍 Methodology

The project followed these main stages:

1. **Data Collection:** Obtained publicly available crime datasets and geographic information.
2. **Data Cleaning:** Prepared and standardised data using R.
3. **Data Transformation:** Reshaped datasets and calculated relevant comparisons.
4. **Exploratory Analysis:** Investigated crime trends across time, locations, and age groups.
5. **Data Visualisation:** Developed interactive charts using ggplot2 and Plotly.
6. **Interpretation:** Presented findings with explanatory captions and contextual information.

## 💡 Key Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Data transformation and manipulation
- Interactive data visualisation
- Statistical interpretation
- Communicating insights through data storytelling
- R programming

## 🚀 View the Project

The complete interactive visualisation is available on RPubs:

**[Victorian Crime Data Visualisation — RPubs](https://rpubs.com/laineoli/1470892)**

## 🔮 Future Improvements

Potential improvements include:

- Incorporating additional years of crime data.
- Developing an interactive dashboard with filters for LGAs and offence categories.
- Exploring relationships between demographic characteristics and recorded crime trends.
- Automating data updates as new statistics become available.

## 👩‍💻 Author

**Ghislaine Olivar**

Master of Data Science  
RMIT University

## 📄 Acknowledgements

This project was developed as part of the Master of Data Science program at RMIT University.

Crime statistics are sourced from the Crime Statistics Agency Victoria, with geographic data sourced from the Australian Bureau of Statistics.

All original data remains the property of its respective providers.
