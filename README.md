# Netflix Content Analytics

## Project Overview

An interactive data analytics project focused on analyzing the Netflix content catalogue, including movies, TV shows, genres, geographical distribution, content addition trends and maturity ratings.

The project uses Python for data cleaning and transformation, and Power BI for data modelling, visualization and business intelligence.

## Business Objectives

- Analyze the distribution of movies and TV shows.
- Identify the most represented content genres.
- Explore geographical content distribution.
- Analyze yearly content addition trends.
- Understand content maturity rating distribution.
- Develop interactive content analytics dashboards.

## Tools and Technologies

- Python
- Pandas
- Microsoft Power BI
- DAX
- Data Modelling
- Data Visualization
- Business Intelligence

## Dataset

The Netflix Movies and TV Shows dataset contains 8,807 titles with attributes including:

- Show ID
- Title
- Content Type
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

Dataset source: [Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## Project Workflow

1. Load the raw Netflix dataset.
2. Handle missing values and inconsistent records.
3. Convert date and duration columns.
4. Remove duplicate records.
5. Transform multi-valued genre and country columns.
6. Create separate analytical tables.
7. Establish Power BI data relationships.
8. Calculate KPIs using DAX.
9. Develop interactive dashboards.

## Data Model

The project uses three main CSV tables.

| Table | Description | Records |
|---|---|---:|
| Titles | Unique content information | 8,807 |
| Genre | Title-to-genre mappings | 19,323 |
| Country | Title-to-country mappings | 10,845 |

The tables share the `show_id` column, enabling one-to-many relationships for genre and country analysis.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Titles | 8,807 |
| Total Movies | 6,131 |
| Total TV Shows | 2,676 |
| Movie Percentage | 69.61% |
| TV Show Percentage | 30.39% |
| Unique Genres | 42 |

## Dashboard Pages

### Overview

Displays overall content distribution, movies, TV shows and key catalogue metrics.

### Genre Analysis

Analyzes the distribution of content across different genres.

### Country Analysis

Explores geographical content representation and country-wise title distribution.

### Time Analysis

Analyzes yearly content additions and growth trends.

### Rating Analysis

Examines content maturity classifications across movies and TV shows.

## Key Insights

- Movies represent approximately 70% of the content catalogue.
- The United States has the highest number of country mappings, followed by India and the United Kingdom.
- International Movies, Dramas and Comedies are among the most represented genres.
- Separate genre and country tables support more detailed analysis of multi-category titles.
- Content addition trends provide insights into historical catalogue expansion.

## Business Applications

- Content portfolio analysis
- Geographical content distribution analysis
- Genre-based content planning
- Historical catalogue growth analysis
- Content maturity classification analysis

## Repository Structure

```text
Netflix-Content-Analytics/
├── Titles.csv
├── Genre.csv
├── Country.csv
├── process_netflix_data.py
├── generate_netflix_bg.py
├── Netflix_Background.png
├── Netflix_Theme.json
├── netflix_3d_cinema.png
├── netflix_3d_logo.png
├── Netflix Content Analytics Dashboard.pbix
└── README.md
```

## How to Run

1. Clone the repository.
2. Install Pandas using `pip install pandas`.
3. Download the original Netflix dataset from Kaggle.
4. Place the raw dataset in the project folder.
5. Run `python process_netflix_data.py`.
6. Open the PBIX file in Power BI Desktop.
7. Configure the CSV data sources.
8. Refresh and explore the dashboards.

## Limitations

The dataset represents historical catalogue information. It does not contain viewing hours, subscriber behavior, revenue or audience popularity metrics.

## Learning Outcomes

- Data cleaning and transformation
- Missing value handling
- Multi-valued column transformation
- Relational data modelling
- Power BI relationships
- DAX calculations
- Time-based analysis
- Business intelligence and data storytelling

## Acknowledgements

Original project credit: [Parag Varshney](https://github.com/VarshneyParag).

This reference project is studied for educational purposes, data analytics skill development and interview preparation.
