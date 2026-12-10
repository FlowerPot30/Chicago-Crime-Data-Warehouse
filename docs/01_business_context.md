# 📋 Business Context

## 🎯 Business Problem

Law enforcement and city planning teams lack a consistently updated, analysis-ready view of crime incidents across Chicago. Two specific gaps this project addresses:

1. **Inefficient resource allocation** - There is no reliable way to see which areas, times, and crime types require more attention, making it hard to plan patrol and resource deployment effectively.
2. **No visibility into arrest status changes over time** - a case initially marked "no arrest" may later result in an arrest, but this progression is not tracked, so arrest-rate trends and investigation lag cannot be measured accurately. The Gold layer keeps this history (`dim_arrest_status`, SCD Type 2), but the dashboard does not show it (see [Scope of the Dashboard](#-scope-of-the-dashboard)).

## ❓Business Questions

The dashboard answers five questions. Every one of them compares **Year A with Year B**, two years the viewer chooses.

**Page 1 - What and where**
- **Q1.** How much did the total number of crimes and the share of domestic cases change between the two years?
- **Q2.** Which crime types changed the most?
- **Q3.** Which community areas changed the most?

**Page 2 - When**
- **Q4.** Which months differ between the two years?
- **Q5.** Which weekdays and which hours of the day differ between the two years?

These questions support the first gap above: they show where, when and for which crime types the volume moved, which is the starting point for planning patrol and resource deployment.

## 🚫 Scope of the Dashboard

These questions were considered at the start of the project and are **not** on the dashboard:

- **Arrest tracking:** how the arrest rate changes over time, what percentage of initially unarrested cases later result in an arrest and how long it takes, and which crime types have the most delayed arrests. Most of the arrest data is back-filled, so the arrest history is not reliable enough to chart. The data model still supports these questions.
- **Beats and wards with a steady increase over the last N months, and the hour-of-day pattern of each district compared with the whole city.** These are not comparisons of two years, so they were left out to keep the dashboard small.

> Time-to-arrest is only reliable for status changes detected after pipeline go-live; earlier changes are not observable from the source API.

## 🔑 Key Metrics

- Crime Count (by year, crime type, community area, month, weekday and hour)
- Change in Crime Count between Year A and Year B (in cases and in %)
- Domestic share of crimes, and its change between the two years

## ⚠️ Data Coverage

The Bronze notebook pulls rows by `updated_on`. The first run reads every record whose `updated_on` is after 2015-01-01; later runs read only what changed since the last run.

The dashboard reads a snapshot of the Gold layer that was exported by hand (Tableau Public cannot connect to Databricks), so it can be older than the Gold tables.
