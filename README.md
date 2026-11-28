# 🚗 Indian Road Accident Analysis & Road Safety Insights

## 📌 Project Overview

The **Indian Road Accident Analysis & Road Safety Insights** project is an exploratory data analysis project developed using Python.

The main objective is to analyze road accident data across different Indian cities and states, understand accident patterns, investigate major causes, analyze accident severity, and identify potential road safety risk factors.

This project uses Python libraries for data cleaning, statistical analysis, data visualization, and geographical analysis to transform raw accident data into meaningful insights.

## 🎯 Project Objectives

- Analyze road accidents across different Indian cities and states.
- Identify accident-prone hours, days, and months.
- Investigate the major causes of road accidents.
- Analyze accident severity (Minor, Major, and Fatal).
- Understand the relationship between weather and accident severity.
- Investigate the impact of visibility and traffic density.
- Analyze casualties and vehicles involved in accidents.
- Identify potential high-risk accident locations using geographical coordinates.
- Generate data-driven recommendations for improving road safety.

## 📂 Dataset Information

The project uses an Indian road accident dataset containing 20,000 records and 24 columns.

| Dataset Information | Details |
|---|---|
| Total Records | 20,000 |
| Total Columns | 24 |
| Cities | 8 |
| States | 7 |
| Date Coverage | January 2022 – April 2025 |
| File Format | CSV |
| File Name | indian_roads_dataset.csv |

### Dataset Features

| Category | Columns |
|---|---|
| Location | city, state, latitude, longitude |
| Date & Time | date, time, hour, day_of_week |
| Road Information | road_type, lanes, traffic_signal |
| Weather Conditions | weather, visibility, temperature |
| Traffic Information | traffic_density, is_peak_hour |
| Accident Information | cause, accident_severity |
| Accident Impact | vehicles_involved, casualties |
| Risk Information | risk_score, festival |

## 🛠️ Technologies & Libraries Used

The project is developed using the following Python technologies:

| Technology | Application |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive charts and maps |
| SciPy | Statistical hypothesis testing |

## 🔍 Project Workflow

### 1. Data Loading
- Import the required Python libraries.
- Load the CSV dataset using Pandas.
- Understand the dataset structure and dimensions.

### 2. Data Cleaning & Preprocessing
- Identify missing values.
- Check duplicate records.
- Convert date columns into datetime format.
- Extract month and year from accident dates.
- Handle missing festival information.
- Prepare data for further analysis.

### 3. Exploratory Data Analysis (EDA)

Perform exploratory analysis to understand accident patterns, distributions, and trends.

### 4. Statistical Analysis
- Correlation analysis.
- Chi-square hypothesis testing.
- Accident severity comparison.
- Risk category classification.

### 5. Data Visualization
Create charts using Matplotlib, Seaborn, and Plotly to present analytical findings.

### 6. Geographical Analysis
Use latitude and longitude to visualize accident locations and investigate potential high-risk areas.

## 📊 Key Analytical Questions

The project investigates the following 15 analytical questions:

1. Which city has the highest number of road accidents?
2. Which state has the highest accident count?
3. During which hours do most accidents occur?
4. Which day of the week has the highest number of accidents?
5. Which month records the highest number of accidents?
6. What are the most common causes of road accidents?
7. Which accident causes have the highest fatal accident counts?
8. How are weather conditions associated with accident severity?
9. Does low visibility have an association with fatal accidents?
10. Which road type has the highest fatal accident rate?
11. How does traffic density relate to accident severity?
12. Which city has the highest number of casualties?
13. What is the relationship between vehicles involved and casualties?
14. What relationships exist between numerical variables?
15. Where are potential high-risk accident locations geographically distributed?

## 📈 Key Performance Indicators (KPIs)

The following KPIs were calculated from the dataset:

| KPI | Value |
|---|---:|
| Total Accidents | 20,000 |
| Total Casualties | 34,529 |
| Fatal Accidents | 2,987 |
| Major Accidents | 5,988 |
| Minor Accidents | 11,025 |
| Fatal Accident Percentage | 14.94% |
| Average Risk Score | 0.438 |

## 💡 Initial Data Insights

The initial analysis revealed the following observations:

- Minor accidents account for approximately 55.13% of the records.
- Fatal accidents account for approximately 14.94% of the records.
- Maharashtra has the highest number of accident records among the states in this dataset.
- Chandigarh has the highest accident record count among the eight cities.
- Distraction is the most frequently recorded accident cause.
- Poor road conditions have the highest fatal accident count among the listed causes.
- The dataset contains 34,529 total casualties.

These are descriptive findings from the supplied dataset and should not be interpreted as official Indian road accident statistics.

## 📁 Project Structure

```text
Indian-Road-Accident-Analysis/
│
├── indian_roads_dataset.csv
│
├── road_accident_analysis.ipynb
│
├── images/
│   ├── city_analysis.png
│   ├── severity_analysis.png
│   └── accident_causes.png
│
├── README.md
│
└── requirements.txt
```

## 📦 Requirements

The following libraries are required:

```text
pandas
numpy
matplotlib
seaborn
plotly
scipy
jupyter
```

**Thank you for visiting my project!**
