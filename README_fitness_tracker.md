# Fitness Tracker Market Analysis

**Tools used:** Excel · SQL · Python · Tableau  
**Dataset:** Fitness Trackers Products Ecommerce (Kaggle) — 565 products, 11 attributes  
**Live Dashboard:** [View on Tableau Public](https://public.tableau.com/authoring/FitnessTrackerMarketAnalysis_17816503416720/Dashboard1)

---

## Project Overview

This project analyzes the fitness tracker market using product data scraped from Flipkart, an Indian e-commerce platform. The goal was to answer one central question:

> **Which fitness tracker offers the best value — and does a higher price actually mean a better rating?**

The analysis covers 565 products across 19 brands, comparing ratings, device types, and price points to surface actionable insights for consumers and retailers.

---

## Tools & Process

### Phase 1 — Data Exploration (Excel / Numbers)
- Opened the raw CSV and identified all 11 columns
- Flagged missing data: the Reviews column was mostly empty across the dataset
- Identified an outlier: one FitBit product listed at ₹8,807 with an original price of ₹38,500
- Noted prices are in Indian Rupees (Flipkart data)
- Brands identified: Apple, FitBit, Fossil, Samsung, Garmin, Xiaomi, Huawei, OnePlus, GOQii, and more

### Phase 2 — Querying & Cleaning (SQL via SQLite Online)
- Imported CSV into SQLite Online and ran exploratory queries
- Aggregated average rating and product count by brand
- Compared FitnessBands vs Smartwatches by average rating and volume
- Identified top 15 highest rated individual products

### Phase 3 — Analysis & Visualization (Python / Google Colab)
- Loaded data using pandas
- Visualized average rating by brand using matplotlib bar chart
- Created side-by-side comparison of FitnessBand vs Smartwatch: product count and average rating

### Phase 4 — Dashboard (Tableau Public)
- Built interactive dashboard with 3 views:
  - Average Rating by Brand (sorted)
  - Device Type Comparison (FitnessBand vs Smartwatch)
  - Top 10 Highest Rated Models

---

## Key Findings

**1. Apple leads in customer satisfaction**  
Apple has the highest average brand rating at 4.55, followed by OnePlus (4.3) and Fossil (4.24).

**2. Fossil dominates the product catalog**  
With 133 products, Fossil has the largest market presence — nearly 3x more than FitBit (51) and Apple (86).

**3. FitnessBands rate higher than Smartwatches**  
Despite Smartwatches dominating the market (490 products vs 75 FitnessBands), FitnessBands average a higher customer rating (4.1 vs 3.81). Customers appear more satisfied with simpler, purpose-built devices.

**4. The top-rated individual products are all Smartwatches**  
9 out of 10 perfect 5.0-rated products are Smartwatches — including Garmin vivoactive 4S, Apple Series 7, and Fossil Neutra Hybrid. The top-rated FitnessBand is the FitBit Lunar at 4.7.

**5. Higher price does not guarantee a higher rating**  
Several budget-tier products from brands like Fossil and Samsung outrate premium Apple models in certain categories, suggesting brand loyalty and product fit matter more than price.

---

## Dataset

- **Source:** [Fitness Trackers Products Ecommerce — Kaggle](https://www.kaggle.com/datasets/devsubhash/fitness-trackers-products-ecommerce)
- **Size:** 565 rows, 11 columns
- **Columns:** Brand Name, Device Type, Model Name, Color, Selling Price, Original Price, Display, Rating (Out of 5), Strap Material, Average Battery Life (in days), Reviews

---

## Files

| File | Description |
|------|-------------|
| `Fitness_trackers.csv` | Raw dataset |
| `analysis.ipynb` | Python analysis notebook (Google Colab) |
| `queries.sql` | SQL queries used in analysis |
| `README.md` | This file |

---

## About

This project was built as part of a data analyst portfolio alongside the Google Data Analytics Professional Certificate (Course 5). It demonstrates end-to-end data analysis skills from raw data exploration through SQL querying, Python visualization, and interactive dashboard creation.
