# UK Train Rides Data Analysis and Forecasting

## Project Overview
A data analysis and visualization project for UK Train Rides using SQL, Python, Excel, Power BI, and Tableau. The railway dataset consists of **31,653 rows and 18 columns** (29,999 unique transactions), capturing comprehensive records of ticket purchases, journey details, and operational performance. It details transaction attributes such as purchase channels, payment methods, ticket classes, and prices, alongside travel logistics like departure and arrival stations, delay reasons, and refund requests, enabling detailed analysis of passenger behavior and rail network punctuality.

---

## Team Members
* **Shaimaa Mousa Sayed Rashed** (Team Leader)
* **Ahmed Kamal Ezzat Mostafa**
* **Jana Mohamed Fathy Saber**
* **Mennatullah Riad Mohamed Riad**
* **Nahed Hamdy Youssef**
* **Youssef Ahmed Khamis Ali**

## Instructor
* **Eng. Fatma Farouk**

---

## Project Resources
* **Google Drive Folder (Datasets, Dashboards & Documentation):** [Access Project Files on Google Drive](https://drive.google.com/drive/folders/17F-C4iJhxwRcGabDf0WDzpJoC8UiWtDy?usp=drive_link)

---

## Work Plan
1. **Data Cleaning & Preprocessing:** Handling missing values, standardizing data types and station names, creating calculated columns, and removing duplicates using Python and Power Query.
2. **Data Modeling:** Designing and building a 7-table Star Schema (`FactRailway` and 6 dimension tables) to structure relationships for analytical querying.
3. **Database & SQL Exploratory Analysis:** Importing the structured schema into SQL Server (`UK_Train_Rides`) and executing analytical queries to extract revenue, delay, and operational insights.
4. **Data Analysis & Visualization:** Building interactive dashboards and reports across Power BI, Tableau, and Microsoft Excel.
5. **Documentation & Final Presentation:** Compiling the technical data preparation guide, final project report, and executive presentation slides.

---

## Roles & Responsibilities
* **Shaimaa Mousa Sayed Rashed (Team Leader):**
  * Data Cleaning & Preprocessing ( Power Query)
  * SQL Server Database Architecture & Exploratory SQL Analysis
  * Power BI Interactive Dashboard & DAX Measures
  * Project Documentation & Final Presentation
* **Ahmed Kamal Ezzat Mostafa:**
  * DAX Calculations & Measures
  * Microsoft Excel Analysis & Reporting
* **Jana Mohamed Fathy Saber:**
  * Data Cleaning & Preprocessing
* **Nahed Hamdy Youssef:**
  * Data Modeling (Star Schema Design)
* **Youssef Ahmed Khamis Ali:**
  * Data Modeling (Star Schema Design)
  * Tableau Interactive Dashboard

---

## Key Performance Indicators (KPIs)
* **Total Journeys:** 29,999 unique transactions (from 31,653 raw records)
* **Total Revenue:** £711,137 (~£711.1K)
* **Average Ticket Price:** £24.60
* **On-Time Performance Rate:** 86.8%
* **Delayed Journeys:** 7.24% (2,292 trips) with an average delay of **42.21 minutes**
* **Cancelled Journeys:** 5.94% (1,880 trips)
* **Lost Revenue (Delays & Cancellations):** £45.46K (peaking at £14.2K in January)
* **Refund Rate:** 3.53% (~1,000 refunded tickets)
