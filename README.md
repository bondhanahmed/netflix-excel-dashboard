# Netflix Excel Dashboard
Interactive excel dashboard using data from a synthetic Netflix users database.

## Dasboard Preview

![Netflix Excel Dashboard](dashboard-image.jpg)

## Project Overview

Netflix is a subscription streaming service that offers movies, TV shows, documentaries, games, and live programming on internet-connected devices.

The dashboard was created using data from a synthetic Kaggle dataset to analyse user demographic, engagement and behaviour across the service.

## From Data to Dashboard

The project started with a structured dataset containing: user ID, name, age, country, subscription type, watch time hours, favourite genre, and last login.

A few additional columns were calculated with the following formulae:
- Age group : `=IF(C<18,"Teen",IF(C<30,"Young Adult",IF(C<45,"Adult",IF(C<65,"Middle Aged","Senior"))))`
- Watch category : `=IF(F>657,"Heavy",IF(F>334,"Medium","Light"))`
- Engagement : `=IF(AND(E="Premium",F>500),"Power User","Casual User")`
- Churn risk : `=IF(H<DATE(2024,9,1),"High Risk",IF(H<DATE(2024,12,1),"Moderate Risk","Retained"))`
- Value Segment : `=IF(AND(E="Premium",J="Heavy"),"Prime",IF(OR(E="Premium",J="Heavy"),"Growing","Standard"))`
- Region : `=VLOOKUP(D,$X$5:$Y$14,2,0)`

It was decided to use basic percentiles to categorise user watch times into three different categories: Light, Medium, Heavy. 

A 'Light' watch time would be anything under the 33rd percentile of all user watch time hours (334.2369 hrs), a 'Heavy' watch time would be anything over the 66th percentile of all user watch time hours (657.2076 hrs), and a 'Medium' watch time would be anything between the 33rd and 66th percentile.

This was followed by analysis of the data, dashboard planning, and then final visualisation in Excel.

## Source Data

![Source Data](data.jpg)

## Dashboard Features
- Engagement by country
- Watch category by genre
- Churn risk by country
- Users by favourite genre
- Global watch hours over time
- Slicers
- Interactive pivot tables

## Files Included

|      File                 |       Description     |
|---------------------------|-----------------------|
|  `excel-dashboard.xlsx`   | Excel dashboard       |
|  `dashboard-image.jpg`    | Dashboard preview     |
|  `data.jpg`               | Source data preview   |
|  `README.md`              | Project information   |
|  `netflix_users.csv`      | Original source data  |

## How to Download and Use
1. Download `excel-dashboard.xlsx`
2. Open it using Microsoft Excel
3. Navigate to the Dashboard worksheet
4. Use the slicers to explore insights and results

[Download the Excel dashboard here](excel-dashboard.xlsx)

## Tools and Skills
- Microsoft Excel
- PivotTables
- PivotCharts
- Slicers
- Excel Formulas and use of VLOOKUP
- Dashboard design

### Update:
The original synthetic dataset at 

https://www.kaggle.com/datasets/arnavsmayan/netflix-userbase-dataset?select=Netflix+Userbase.csv 

is, for an unknown reason, no longer accessible via the given link so it may have migrated under another name, user, or may have been removed from Kaggle.

If curious, feel free to download the original synthetic dataset at [`netflix_users.csv`](netflix_users.csv).

Thank you to the following YouTube creator for guidance on README format:
https://www.youtube.com/watch?v=1zNpXUyIwVo&list=LL&index=1 

