# Geo Census Data Analysis
## Description
This project analyses census population data across Nigerian states using Microsoft Power BI. The analysis explores population distribution and compares population figures recorded in 2006 and 2019 to understand population growth patterns across states.

## Objective
The objective of this project is to examine population distribution across Nigerian states and evaluate population changes between 2006 and 2019.

## Business Questions
The analysis was guided by the following questions:
1. How many states are represented in the dataset
2. What is the total population recorded in 2006
3. What is the total population recorded in 2019
4. What is the population growth margin between the two census years
5. Which states record the highest population levels

## Dataset Overview
**Total Rows:** 35  
**Total Columns:** 5  

### Key Fields
State, Latitude, Longitude, Population (2006), Population (2019)
A calculated field was created to determine the **population margin** between the two census years.

## Tools Used
Microsoft Power BI
- Power Query (Data Transformation)
- Data Modelling
- Interactive dashboard design  

## Data Preparation
The dataset was prepared in Power BI to ensure accurate analysis and visualization.
The preparation process included the following steps:
- Column data types were reviewed and corrected to ensure population fields were stored as numeric values.
- Geographical fields such as latitude and longitude were validated to support map based visualizations.
- A calculated field was created to determine the population margin between 2006 and 2019.
- The dataset was then structured to support clear visualization of population distribution and growth patterns.

## Dashboard
A Power BI dashboard was developed to present key population insights including:
- Total number of states represented in the dataset
- Total population recorded in 2006
- Total population recorded in 2019
- Population growth margin between the two census years
- Population distribution across states
<img width="1107" height="632" alt="image" src="https://github.com/user-attachments/assets/8079c80b-0f38-4fa8-8fc8-4e9f56b644d7" />

## Key Insights
- The analysis shows that the population across the represented states increased significantly between 2006 and 2019.
- The total population grew from **137M** in 2006 to **196M** in 2019, representing a growth margin of **59M** people.
- Population distribution across states is uneven, with some states recording significantly larger populations than others.
- States such as Kano **14M** in 2019, **9M** in 2006 and Lagos **13M** in 2019 and **9M** in 2006 appear among the most populated states within the dataset.

## Recommendation
- Conduct state-level analysis to better understand population growth differences across locations. 
- Monitor population growth trends over time to support future planning activities. 
- Compare population changes with economic and infrastructure indicators for deeper insight. 
- Investigate states with the highest population growth margins to understand underlying growth patterns. 
- Expand the analysis with additional census years where available to improve trend evaluation. 

## Conclusion
The analysis demonstrates how Power BI can be used to analyse and visualise census population data effectively. The results highlight significant population growth between 2006 and 2019 and reveal differences in population distribution across Nigerian states. These insights can support planning and decision making in areas such as infrastructure development, resource allocation, and policy planning.
