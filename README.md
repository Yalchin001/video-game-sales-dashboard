# Video Game Sales Dashboard

I completed this project as the Power BI final task of my Data Analytics training at InStudy Academy. The original task required me to clean a video game sales dataset, create the main calculations, and design a dashboard using Azerbaijani names for the tables, columns, measures, visuals, and report pages.

After completing the required sections, I extended the report with four regional analysis pages and six custom tooltip pages.

## Dataset note

This project uses a training dataset provided for the final task. It is not presented as an official or up-to-date source of video game market data. The sales values are analyzed according to the structure and scale supplied in the file and are used only to demonstrate data cleaning, DAX calculations, analysis, and dashboard design.

## How I prepared the data

I used Power Query to review and prepare the dataset before building the report.

* Assigned suitable data types to all columns
* Identified 271 incomplete rows where the row number and most other fields were empty
* Kept a duplicate copy of these records before removing them from the main analysis table
* Checked the final table for empty values and errors using column profiling
* Standardized inconsistent genre names
* Replaced missing publisher values with `Unknown`
* Kept the original game names after checking their spelling

The final analysis table contains 16,598 video game records.

## Calculations

I created the following calculations for the report:

* `Total Sales` using `SUMX`
* Regional sales measures for North America, Europe, Japan, and other regions
* `Game Count`
* `Average Sales` using `DIVIDE`
* A calculated column that classifies total sales above 50 as `High` and the remaining values as `Low`

I also created filtered calculations for specific questions, including sales by genre, year, and region, as well as the difference between North American and European sales.

## Report structure

### Page 1 — General overview

The first page presents:

* Total sales, average sales, and game count
* Regional sales KPI cards
* Sales by year, genre, platform, and sales category
* A detailed game table
* Date, platform, and genre slicers

### Page 2 — Publisher and filtered analysis

The second page includes:

* Sales for selected genre, year, and regional conditions
* The difference between North American and European sales
* A Top 10 publisher comparison
* Publisher and game-title slicers

### Pages 3–6 — Regional analysis

I added separate pages for:

* North America
* Europe
* Japan
* Other regions

Each regional page compares total and average sales by genre, publisher, and year. I also created six tooltip pages to provide additional information when hovering over selected visuals.

## Findings within this dataset

* North America had the highest total sales among the analyzed regions
* Action games recorded the highest sales by genre
* Nintendo had the highest total sales among publishers
* Video game sales increased strongly during the 2000s and reached their highest level around 2008–2009

## Project files

* [Power BI dashboard](./Video_Game_Sales_Dashboard.pbix)
* [Excel source and task file](./Data/Video_Game_Sales_Data.xlsx)

## Dashboard screenshots

### General overview

![Dashboard overview](./Screenshots/01-dashboard-overview.png)

### Publisher analysis

![Publisher analysis](./Screenshots/02-publisher-analysis.png)

### Regional analysis

![Regional analysis](./Screenshots/03-regional-analysis.png)


## Tools used

* Power BI Desktop
* Power Query
* DAX
* Excel

---

This project gave me practical experience in cleaning and validating training data, creating DAX calculations, designing interactive report pages, and analyzing video game sales from different regional perspectives.

**Yalchin Hasanov**
