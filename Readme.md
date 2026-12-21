# Nigerian Graduate Employment & Salary Analysis

## Overview

This project analyses a dataset of Nigerian graduates to explore patterns
between demographic, academic, economic, and employment factors.

The dataset contains information about graduates including:

- Age
- Gender
- State of Origin
- Region
- Urban/Rural background
- Field of Study
- University Type
- GPA/Class of Degree
- Postgraduate status
- Years Since Graduation
- Employment Status
- Salary Level
- Net Monthly Salary

## Objectives

The main objectives of this project are to:

- Explore the characteristics of the graduates in the dataset
- Analyse employment outcomes
- Investigate salary distributions
- Explore relationships between education and employment outcomes
- Examine relationships between years since graduation and salary
- Identify interesting patterns in the data

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook



## Dataset

The dataset was obtained from Kaggle and contains information on 3,000 Nigerian graduates across 15 variables.

Each row represents an individual graduate, with information covering demographic characteristics, educational background, household income, employment status, and salary.

The dataset was used to investigate patterns and relationships between these factors and graduate employment outcomes.

!!! The analysis is based on the available dataset and should not automatically be interpreted as representative of all Nigerian graduates.

size - (3000,15)

## Analysis

The analysis investigates the following research questions:

1. What proportion of each gender is represented within each field of study?

2. Which university type has the highest proportion of graduates
   with a First Class?

3. What proportion of each gender has a postgraduate degree?

4. Is there a relationship between GPA/class of degree and net monthly salary?

5. How does net monthly salary differ between graduates with and
   without postgraduate degrees?

6. How does household income bracket vary across university types?

7. Which regions have the highest employment rates?

8. How does employment rate vary across fields of study?

9. How does net salary vary with years since graduation?


# Key Findings
- Females have a higher percentage than males in every field of study, although the difference is not substantial.
- The Education field has the highest female representation approximately 50.5%
- other genders have the highest representation in the health sciences field(2.7%)
- state universitys has the highest percentage of first class students but only by a very small margin.
- second class lower is the most dominant class of degree among each university types
- third class is the lesser of the classes of degree among each university types.
- "other" genders have the lowest porportion of students with post grauate degrees.
- male and females have negligible differences in their porportions of students with or without postgraduate degrees.
- For all groups, the median net salary hovers closely around 120,000 to 130,000.
- people with a postgraduate degree have a higher net monthly income on average,but this difference is negligible.
- All university types harbor mostly studdents with the medium household income bracket
- The southern region has the highest employment rate of 74%.
- The east region has the highest unemployment rate of roughly 32%.
- The regression line suggests little linear association between years since graduation and net salary in this dataset.


# Conclusion

This project explored the salary and employment rate across 3000 nigerian graduates,taking into account multible variables including age,gender,demographic and university types etc..,

The analysis revealed several ineresting patterns.

Being either female or male doesnt seem to have a noticable pattern when it comes to the likelihhod of getting a postgraduate degree,the data set does show that people who classify as "other" gender have a lower percentage of students with a postgraduate degree,whilst the dataset show that people with a post grad. degree have a higher net salary on average, This diffence is quite negligible,The data analysis doesnt support the reasoning that having a post grad degree is heavily beneficial in terms of future earnings.

The analysis reveals that employmet rate is highest in health sciences,and Lowest in Engineering.it also shows that the southerners we have taken interest in has a higher rate of employment,with the eaterners having the lowest.

This dataset shouldnt be taken as a general analysis of all nigerian graduates,it only identifies patterns of 3000 observations collected from real nigerian graduates.

overall this project shows how data analysis can be used to explore observations and discover patterns of data acquired from nigerian graduates.




## Project Structure

```text
nigerian-graduate-analysis/
│
├── data/
│   └── Nigerian_Graduate_Survey_with_Salary.csv
│
├── notebooks/
│   └── Nigerian_Graduate_Analysis.ipynb
│
├── README.md
└── requirements.txt