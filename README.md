# Order Forecaster | Restaurant Analytics Dashboard

An interactive Power BI project exploring restaurant delivery patterns, customer satisfaction, weather conditions, seasonality and geographical trends.

## Project Overview

Order Forecaster is a business intelligence and data analytics project developed using Microsoft Power BI.

The project focuses on analysing historical restaurant delivery data to identify patterns, investigate relationships between different variables and gain insights into factors that influence restaurant orders and delivery performance.

By combining restaurant, order, weather and calendar data, the dashboard provides an interactive environment for exploring business performance from multiple perspectives.

The dashboard consists of 10 report pages, each focusing on a different analytical topic.

## Project Objectives

The main objectives of this project are:

- Analyse historical restaurant delivery patterns and order volumes.
- Identify seasonal and monthly variations in ordering behaviour.
- Investigate relationships between weather conditions and delivery demand.
- Explore the influence of weekends, national holidays and school vacations.
- Examine the relationship between delivery duration and customer ratings.
- Investigate geographical differences in restaurant delivery volumes.
- Develop an interactive dashboard that translates data into meaningful business insights.

## Dashboard Overview

The dashboard contains ten pages, covering different aspects of restaurant delivery analytics.

| Page | Description |
|---|---|
| **Interactief** | Interactive homepage providing navigation to the different analytical sections of the dashboard. |
| **Bezorgtijden** | Investigates the relationship between delivery duration and customer ratings. |
| **Seizoensvariatie** | Explores variations in restaurant order volumes across different periods. |
| **Seizoenen** | Analyses and compares ordering patterns across the four seasons. |
| **Maandanalyse** | Interactive drill-through analysis focusing on a selected month and its preceding and following months. |
| **Bezorgingen en weer** | Investigates relationships between weather conditions and restaurant delivery volumes. |
| **Bezorgingen en vrije dagen** | Explores delivery patterns around weekends, national holidays and school vacations. |
| **Zoom in: Bezorgingen per postcode** | Provides a geographical analysis of delivery volumes across different postal codes. |
| **Zoom in: Bezorgingen op feestdagen** | Focuses on delivery activity during national holidays. |
| **Comments** | Contains supplementary information and additional observations related to the project. |

## Data Model

The project uses a dimensional data model to organise information from different business domains.

The main data domains include:

- **Orders:** Daily restaurant order information.
- **Restaurants:** Restaurant characteristics and performance information.
- **Weather:** Historical weather observations.
- **Calendar:** Date attributes, seasons, weekdays and holidays.
- **Reviews:** Customer ratings and restaurant feedback.
- **Vacations:** National holidays and school vacation information.

The relationships between these entities enable cross-domain analysis and interactive filtering throughout the dashboard.

## Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| DAX | Measures, calculations and analytical logic |
| Power Query | Data transformation and preparation |
| SQL | Data preparation, aggregation and validation |
| Dimensional Modelling | Data model design and relationships |

## Repository Structure

The repository is organised to separate the Power BI report, supporting documentation and visual materials.

```text
order_forecaster/
│
├── order_forecaster.Report/
│
├── order_forecaster.SemanticModel/
│
├── screenshots/
│
├── documentation/
│
├── .gitignore
│
├── order_forecaster.pbip
│
└── README.md
```

## Data Availability

The underlying dataset is not included in this repository.

The repository is intended to showcase the dashboard, analytical approach, report design and data modelling work without distributing the original dataset.

## Project Status

**Dashboard development:** Completed

**Report pages:** 10

**GitHub portfolio preparation:** In progress

---

*Developed as a Power BI analytics project exploring restaurant delivery performance and demand patterns.*
