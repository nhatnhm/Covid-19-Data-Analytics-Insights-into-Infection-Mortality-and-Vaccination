# Background And Overview
The COVID-19 pandemic is a serious global health crisis with unprecedented worldwide spread. As the first pandemic of its kind in modern history, there was initially no vaccine or standardized treatment regimen available.

This project analyzes the COVID-19 pandemic to assess its severity based on the number of confirmed cases and deaths globally, and how they changed each month. Additionally, it describes how many people were vaccinated. It does not measure how effective the vaccines were.

The chart provides insights into the COVID-19 pandemic from January 1, 2020, to April 30, 2021, highlighting trends in mortality rates, global infection numbers, and the distribution of vaccines across countries.

An interactive PowerBI dashboard can be downloaded [here](https://github.com/nhatnhm/Covid-19-Data-Analytics-Insights-into-Infection-Mortality-and-Vaccination/tree/main/Data_Visualization)

The SQL queries used to clean, organize, and prepare the data for the dashboard can be found [here](https://github.com/nhatnhm/Covid-19-Data-Analytics-Insights-into-Infection-Mortality-and-Vaccination/blob/main/Data_Cleaning%26Data_Prepareration/Data_Cleaning%26Data_Preparation_for_Visualization.sql)

Explore SQL queries for COVID-19 data insights [here](https://github.com/nhatnhm/Covid-19-Data-Analytics-Insights-into-Infection-Mortality-and-Vaccination/blob/main/Data_Analysis_SQL/Data%20Analysis.sql)
# Data Structure & Initial Checks
The Covid database structure, as shown below, consists of two tables: **CovidDeaths** and **CovidVaccinations**, with **85,171** rows in each table (one row per location and day). 

After preparing the data in SQL, three views were created: **VaccinationByLocation**, **LocationPopulation**, and **InfectionAndDeathsByLocation**. Additionally, a **Date** table was added to filter all charts by the same dates, along with a **BaseMeasure** table to support the creation of analytical measures in Power BI. The complete structure is illustrated in the following **Data Model**

![Data Model](Data/Data_Model.png)
# Insight
## Deaths
- As of **April 30, 2021**, the world had recorded **3.18 million deaths**, with a global mortality rate of **2.11%** (reported deaths divided by confirmed cases)
- Europe reported the highest number of deaths, exceeding **1 million**, followed by North America with approximately **850 thousand**, South America with **672 thousand**, and Asia with **520 thousand deaths**. Africa and Oceania recorded significantly lower numbers, with **122 thousand** and **1 thousand deaths**, respectively
- On every continent except Oceania, the monthly mortality rate was highest in March or April 2020. The global monthly rate peaked at **8.02%** in **April 2020** (5.26% in March and 4.73% in May). From **July 2020** it stayed **below 3%**
- **Oceania** exhibited a different trend because it had few cases in some months, so its monthly rate changes a lot. For example, its peak of **16%** in September 2020 comes from only 236 deaths and 1,452 confirmed cases
![Deaths](Data_Visualization/Data_Visualization_Deaths.png)
## Infection&Vaccinated
- As of **April 30, 2021**, the total number of confirmed cases worldwide reached approximately **151 million**, equal to **1.94% of the global population**

- The infections were widespread globally, and a map visualization clearly highlights that the **United States**, **India**, and **Brazil** had significantly higher numbers of confirmed cases compared to other countries, as indicated by the intensity of the colors. These are total numbers, not cases per person

- The number of new cases per month generally increased over time, reaching about **19 million** in both **December 2020** and **January 2021**. It fell to **11 million** in February, then rose again from March to a new peak of **22.5 million** in **April 2021**, the last month in the data. The peak month differs by continent: Oceania in July 2020, Europe in November 2020, North America in December 2020, Africa in January 2021, and South America and Asia in April 2021. In **Asia**, new cases fell from **3.1 million** in December 2020 to **1.9 million** in February 2021, then **surged** to **11 million** in April. **India** had **63%** of Asia's cases in that month
- The **United States** and **India** have the largest number of vaccinated individuals. They account for about **45% of the people vaccinated in the countries that report this number** (China does not report it). Per 100 people, **North America** (29.5) and **Europe** (21.3) have the highest vaccination rates
![Cases](Data_Visualization/Data_Visualization_Case.png)
