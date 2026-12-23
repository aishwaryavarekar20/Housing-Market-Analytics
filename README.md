# Housing Market Analytics 

## Project Title

Housing Market Analytics 

## Description

An interactive dashboard suite for exploring housing sales performance across regions, sales types, and house types. It tracks sales volume, price trends, offer vs. purchase prices, price per square metre, and the economic indicators (inflation, interest rate, yield) that affect housing.

## Motivation

Housing decisions depend on many factors at once: where a property is, how it sold, what type it is, and the wider economy. This project brings these together in one place so buyers, sellers, analysts, and researchers can compare regions and house types and spot trends without working through raw data.

## Overview

The project has three dashboards:

1. **Housing Data Overview:** Regional price change, units sold, offer vs. purchase prices, and year-over-year growth by sales type.
2. **Sales Performance:** Sales by region, buyer age and price influence, sales by type, year-to-date sales, and price per square metre by region.
3. **Market Breakdown by House Type:** Filterable view of inflation, interest, yield, prices, and area by house type.

## Data Collection

- **Source:** Add the data source here (e.g. public land registry, housing agency, or internal records)
- **Collection method:** Add how the data was gathered (e.g. exported from the registry, downloaded as CSV)
- **Time coverage:** Add the years and quarters covered
- **Update frequency:** Add how often the data is refreshed

## Schema Notes

- Dates are split into year, quarter, month, and day for drill-down in the dashboards.
- Price and area fields are used to calculate price per SQM and offer vs. purchase comparisons.
- Economic fields (inflation, interest, yield) are averaged by house type.
- Add data types, primary keys, and any relationships between tables here.

DASHBOARD 1 
<img width="1279" height="716" alt="Hosing Dashboard 1" src="https://github.com/user-attachments/assets/0354911e-326f-4ed7-a7ea-cfb1eb3808c0" />

DASHBOARD 2
<img width="1276" height="707" alt="Hosing Dashboard 2" src="https://github.com/user-attachments/assets/5181f417-ec78-4d48-bdc0-5c9d40d0c536" />

DASHBOARD 3 
<img width="1280" height="706" alt="Hosuing Dashboard 3" src="https://github.com/user-attachments/assets/f41a50d3-73e3-41c8-a2eb-d6afd71bb7ea" />


## Tools Used

| Tool | Purpose |
|---|---|
| Google BigQuery | Stores and queries the housing sales data |
| SQL | Extracts and summarises the data |
| Power Query Editor | Cleans, shapes, and prepares the data |
| DAX | Creates measures such as YoY growth and price per SQM |
| Power BI Desktop | Builds the dashboards, visuals, and slicers |

## Features

- Interactive slicers to filter by area, city, sales type, and region
- Range sliders to narrow the offer vs. purchase price scatter plot
- Key influencers analysis to identify factors that drive purchase price
- Year-to-date sales table with drill-down by date
- Comparison of sales type, region, and house type performance
- Combined view of price, area, and economic indicators by house type



