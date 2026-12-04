# U.S. Population Change Analysis

## Project Overview
This Python data analysis project examines county-level U.S. population data to compare population changes between 2021 and 2022. The analysis aggregates county data by state and identifies states with the largest population increase and decline.

## Data
County-level U.S. population data for 2021 and 2022, provided for a graduate course assignment at Anderson University. Columns used: state, year, county, and population. State-level results cover the 50 states and Washington, DC. The raw dataset is not included in this public repository.

## Key Findings
- Florida had the largest population increase from 2021 to 2022 at approximately 1.91%, followed by Idaho (1.82%), South Carolina (1.72%), Texas (1.59%), and South Dakota (1.52%).
- New York had the largest population decline at approximately -0.91%, followed by Illinois (-0.82%), Louisiana (-0.80%), West Virginia (-0.58%), and Hawaii (-0.48%).

## Visualizations

**Largest State Population Changes:** the five states with the biggest percentage gains and declines from 2021 to 2022.

![Largest State Population Changes](figures/state_population_changes.png)

**2021 vs. 2022 State Population:** each dot is a state. The dots fall almost along a straight diagonal because state populations changed very little in one year (38 of the 51 states changed by less than 1%).

![2021 vs. 2022 State Population](figures/population_2021_vs_2022.png)

## Analysis
The project includes:
- Dataset structure and missing-value checks
- Filtering population data for 2021 and 2022
- State-level population aggregation
- Average county population calculations
- Percentage population change calculations, which make large and small states comparable
- Identification of the largest population increases and declines
- Visualizations of state population changes created in Google Colab

## Business Value
Population trend analysis can help businesses and public-sector organizations understand geographic growth and decline. For example, a retailer choosing where to expand could favor states with strong growth such as Florida and Idaho, while a planner might look closely at states with declines such as New York and Illinois.

## Limitations
- The analysis compares only one year-over-year change, so it may not reflect a long-term trend.
- State totals can hide differences between counties.
- The data does not explain why populations changed.

## Tools Used
- Python
- pandas
- Google Colab

**Skills demonstrated:** data cleaning, data aggregation, percentage change analysis, data visualization

## Repository Files
- `population_analysis.py`: Python script containing the analysis
- `figures/state_population_changes.png`: chart of the largest state population changes
- `figures/population_2021_vs_2022.png`: scatter plot comparing 2021 and 2022 state populations
- `README.md`: project documentation
