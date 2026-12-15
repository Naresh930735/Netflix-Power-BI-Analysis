# Netflix Movies & TV Shows Analysis | Power BI

## Project Overview
An end-to-end data analytics project exploring Netflix catalogue composition, IMDb ratings, voting activity, runtime trends and age certifications using Excel, Power Query, DAX and Power BI.

The full dashboard covers 1953–2022 (5,283 titles). The focused 50-year analysis below uses the 1972–2022 selection (5,264 titles).

## Business Objectives
- Identify leading movies and shows using a custom popularity score.
- Examine content distribution and recent-release representation.
- Analyze IMDb rating and voting trends by release year.
- Compare movie and show runtimes over time.
- Compare average IMDb ratings across age certifications.

## Tools and Skills
- Microsoft Excel: source dataset
- Power Query: extraction, cleaning, transformation and feature engineering
- DAX: KPI measures and aggregations
- Power BI: interactive visualization, slicers and dashboard navigation

## Dashboard Preview

### Movies Analysis
![Movies dashboard](Screenshots/Movies.png)

### TV Shows Analysis
![TV shows dashboard](Screenshots/Shows.png)

### Key Analytical Insights
![Insights dashboard](Screenshots/Insights.png)

## Key Performance Indicators (1972–2022)

| Metric | Movies | TV Shows |
|---|---:|---:|
| Total titles | 3,389 | 1,875 |
| Catalogue share | 64.4% | 35.6% |
| Average runtime (minutes) | 101.39 | 39.01 |
| Average IMDb rating | 6.26 | 7.02 |
| Average IMDb votes | 26.56K | 17.46K |

## Data Cleaning and Transformation
- Promoted headers and corrected data types.
- Replaced missing age certifications with Unknown.
- Reconstructed the index column.
- Replaced zero runtimes with the average runtime.
- Replaced missing IMDb votes with zero.
- Created a custom popularity score: IMDb score × IMDb votes.
- Loaded the transformed dataset into Power BI.

## Key Findings
1. Inception (19.96M) and Breaking Bad (16.41M) lead their respective categories by custom popularity score.
2. Movies represent 64.4% of the selected catalogue, with substantial representation of recent releases, particularly after 2015.
3. TV shows have an average IMDb rating 0.76 points higher than movies. Annual average ratings generally decline in recent release cohorts.
4. PG-13 movies and TV-14 shows have the highest average IMDb ratings within their respective categories in the filtered dashboard views.
5. Movie runtimes generally decrease over time, while show runtimes generally increase in more recent cohorts.
6. Movies receive approximately 52.1% more IMDb votes per title than shows on average.

## Interactive Dashboard Features
- Movie and TV show filters
- Release-year range slicer
- Age certification dropdown
- Nine KPI cards and six analytical visuals
- Show/hide insights toggle and reset filters button

## Repository Contents
- [Dataset](Dataset/Netflix.xlsx)
- [Power BI dashboard](Dashboard/Netflix_Dashboard.pbix)
- [Dashboard PDF](Dashboard/Netflix_Dashboard.pdf)
- [Business problems](Documentation/Business_Problem.txt)
- [ETL process](Documentation/ETL_Process.txt)
- [DAX formulas](Documentation/DAX_Formulas.txt)
- [Detailed insights](Documentation/Netflix_Insights.txt)

## How to Use
1. Download the PBIX file and open it in Power BI Desktop.
2. If refreshing data, update the Excel source path in Power Query to your local dataset file.
3. Use the slicers to explore content types, release years and certifications.
4. Use Show Insights to view the summary findings and Reset Filters to restore the saved filter state.

## Business Recommendations and Limitations
- Evaluate ratings together with voting volume and cohort size.
- Investigate highly rated shows and highly voted movies for potential content opportunities.
- IMDb votes are not Netflix views; release-year voting totals do not indicate when votes were cast.
- The custom popularity score is not an official IMDb metric.
- Missing-value imputation may affect averages; certification differences do not establish causation.
- Actual viewing hours and subscriber data would be needed for content investment decisions.

## Conclusion
This project demonstrates a complete analytical workflow from raw data preparation to KPI development, interactive reporting and interpretation of business insights.
