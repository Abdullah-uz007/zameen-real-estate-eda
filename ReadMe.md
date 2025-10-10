##  Real Estate Market Insights: EDA on Zameen.com Listings

###  Project Objective

The purpose of this project is to uncover **actionable insights** from property listings available on **Zameen.com**, Pakistan’s largest real estate platform.
By examining **price trends**, **neighborhood patterns**, and **listing quality**, this analysis aims to help **investors and analysts make informed real estate decisions**.

---

###  Problem Statement

**What factors influence property prices in Pakistan?**
This project investigates the **key variables driving property values** using Zameen.com data.
By studying how property features—such as type, size, and location—relate to price, we can better understand what contributes to a property’s worth in Pakistan’s housing market.

---

###  Dataset Overview

The dataset includes property listings scraped from Zameen.com and contains the following key attributes:

* Title and URL
* City and precise Location
* Property Type and Purpose
* Area and Price
* Bedrooms and Bathrooms
* Description and other listing details

---

###  Analysis Workflow

1. **Data Loading & Inspection** – Imported the dataset, checked its structure, and identified missing or duplicate values.
2. **Data Cleaning** – Removed irrelevant columns, dropped duplicates, and handled missing data using mode, median, and forward-fill methods.
3. **Data Transformation** – Cleaned and converted `Price` and `Area` columns into numeric values.
4. **Outlier Handling** – Detected and capped extreme values in `Price`, `Area`, `Bedrooms`, and `Bathrooms` using the IQR technique.
5. **Feature Engineering** – Created new variables like `Price_Numeric`, `Price_per_sqft`, and `Total_Rooms` to enhance the analysis.
6. **Exploratory Analysis** –

   * **Univariate:** Used histograms and boxplots to study distributions.
   * **Bivariate:** Examined relationships between price and other factors (e.g., city, property type) through correlation maps and comparative plots.

---

###  Key Insights

* **Price and area distributions** are highly skewed with notable outliers.
* **Bedrooms and bathrooms** show a stronger relationship with price than overall area.
* **Price per square foot** emerges as a reliable measure for cross-property comparisons.
* **City and property type** play major roles in determining price differences.

---

###  Recommendations for Investors

* Focus on **bedroom and bathroom counts** as core value drivers.
* Use **price per square foot** to compare properties across cities and sizes.
* Perform **city-specific market analysis** for better regional insights.
* Evaluate **property types** to target the most profitable segments.
* Explore **premium listings** to understand luxury market dynamics.
* Include **detailed location attributes** (e.g., neighborhood, proximity to amenities) for deeper insights.
* Integrate **additional data** like property age, facilities, and market trends to strengthen analysis.

---

###  Next Steps

Future work can expand this analysis by:

* Extracting more detailed, **location-based features**.
* Building **predictive models** to estimate property prices.
* Studying the **influence of property age, amenities, and trends** on price fluctuations.

