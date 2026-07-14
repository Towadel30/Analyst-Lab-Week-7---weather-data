# Analyst-Lab-Week-7---weather-data
# Week 7: ETL Pipeline Using OpenWeather API

## Project Overview

This project demonstrates the implementation of an ETL (Extract, Transform, Load) pipeline using Python and the OpenWeather API. Real-time weather data was collected from selected Nigerian cities, transformed into a structured dataset, and stored for analysis.

The project showcases how APIs can be integrated into data pipelines to automate data collection and support data-driven insights.

---

## Data Source

- OpenWeather API

---

## Tools Used

- Python
- Pandas
- Requests
- Matplotlib
- Jupyter Notebook
- OpenWeather API

---

## Selected Cities

- Kano
- Jos
- Calabar
- Lagos
- Abuja
- Ibadan
- Enugu
- Benin City
- Port Harcourt
- Maiduguri

---

## ETL Process

### Extract

- Connected to the OpenWeather API.
- Retrieved real-time weather data for ten Nigerian cities.

### Transform

- Converted the API response into a Pandas DataFrame.
- Selected relevant weather attributes:
  - City Name
  - Temperature
  - Humidity
  - Weather Condition
  - Wind Speed
  - Date and Time

### Load

- Saved the processed data as:
  - CSV file
  - Excel file

---

## Data Analysis

The following analyses were performed:

- Compared temperatures across cities.
- Identified the city with the highest humidity.
- Compared weather conditions.
- Identified the city with the highest wind speed.

---

## Key Findings

- Kano recorded the highest temperature.
- Benin City recorded the highest humidity.
- Maiduguri recorded the highest wind speed.
- Overcast clouds were the most common weather condition across the selected cities.

---

## Visualisations

The project includes visualisations for:

- Temperature across cities.
- Humidity across cities.
- Wind speed across cities.

---

## What I Learned

Through this project, I learned how to:

- Work with APIs using Python.
- Build an ETL pipeline.
- Transform and clean API data.
- Store processed datasets for analysis.
- Perform basic data analysis and visualisation.
- Automate real-time data collection.
