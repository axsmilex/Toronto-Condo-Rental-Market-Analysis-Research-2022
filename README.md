# Toronto Condo Rental Market Analysis

## 📌 Project Overview
This project was developed as part of my Research Assistantship focusing on **Toronto’s rental control policy** and its impacts on the housing market. The goal is to build a **comprehensive dataset** from publicly available rental listings and apply **data analysis + visualization** techniques to evaluate rental affordability, pricing dynamics, and neighborhood-level variations.

The data collected comes directly from **online rental platforms** and is enriched with demographic, housing, and pricing statistics. This repository contains both the **scraping pipeline** and **sample outputs** for transparency and reproducibility.

---

## Data Collection
- **Source:** Public real estate/rental listing websites (Toronto GTA area)  
- **Scraping Method:** Python-based web scraper with request scheduling and JSON export  
- **Output Samples:**
  - **Demographic snapshot** of neighborhoods (age, household income, immigrant share, rental share, education levels, etc.)
  - **Individual rental listings**, including:
    - Location (address, postal code, neighborhood, latitude/longitude)
    - Unit type (condo, townhouse, detached)
    - Bedrooms, bathrooms, parking availability
    - Rental price, previous sold price history, broker details
  - **Historical sold price statistics (2018–2023)** for condos and other dwelling types

---

## Research Objectives
1. **Evaluate rental affordability trends**: Compare rental price trajectories against household income data and neighborhood demographics.  
2. **Study rent control implications**: Identify whether price stabilization occurs in rent-controlled areas versus non-controlled areas.  
3. **Neighborhood-level analysis**:
   - High-immigrant vs. low-immigrant concentration areas  
   - Condo-heavy vs. detached-home neighborhoods  
   - Impact of school quality and amenities on rental pricing  
4. **Longitudinal insights**: Track how condo sold prices evolved pre- and post-policy changes, and how that affects current rental listing behavior.  

---

## Tech Stack
- **Python** – Data scraping (Requests / BeautifulSoup / Playwright / Selenium depending on site)  
- **Pandas / NumPy** – Data wrangling and cleaning  
- **Matplotlib / Seaborn / Plotly** – Visualization of rental distributions and trends  
- **GeoPandas** – Mapping rental patterns by neighborhood and postal code  
- **Jupyter Notebooks** – Exploratory Data Analysis (EDA) and preliminary policy evaluation  

---

## 📂 Repository Structure
