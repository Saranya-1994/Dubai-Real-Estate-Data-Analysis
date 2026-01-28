# 🏙️ Dubai-Real-Estate-Data-Analysis
Data analysis and dashboard for Dubai real estate market using Excel

## 📌 Project Overview
This project analyzes Dubai real estate data using **Microsoft Excel** to uncover trends in pricing, property size, quality, and amenities.

🔹 Step 1: Remove Duplicates

Selected the entire dataset

Used Data → Remove Duplicates

Removed duplicate property records based on id
✅ Result: Clean and reliable data for analysis

🔹 Step 2: Handle Missing Values

Checked missing values using Filter

Actions taken:

Removed rows with missing price or size_in_sqft

Filled categorical fields (quality, neighborhood) where possible

Excluded incomplete records from pivot analysis
✅ Result: Each row represents a unique property

🔹 Step 3: Correct Data Types

Ensured correct formats:

price → Number

price_per_sqft → Number

size_in_sqft → Number

no_of_bedrooms, no_of_bathrooms → Number

quality, neighborhood, private_pool → Text

✅ Prevented calculation and pivot errors

## Pivot Table Creation & Analysis

Used multiple Pivot Tables to summarize and analyze the cleaned real estate data:

1. Price Analysis:

Analyzed average property price by neighborhood.

Compared price trends across different property qualities (Low, Medium, High, Ultra).

2. Size & Bedroom Analysis:

Examined the relationship between property size and number of bedrooms.

Identified how average size increases with bedroom count.

3. Amenity Impact Analysis:

Compared price per square foot for properties with and without private pools.

Identified the impact of amenities on property valuation.

4. Property Distribution Analysis:

Analyzed number of properties by bedrooms and bathrooms.

Identified the most common property configurations in the market.

## 📊 Dashboard Features
- Average price by neighborhood
- Price per square foot analysis
- Property size vs bedrooms
- Quality-based price comparison
- Pool impact on pricing
- Bedroom vs bathroom distribution

## 🛠 Tools Used
- Microsoft Excel
- Power query
- Pivot Tables
- Pivot Charts
- Slicers


## 🖼 Dashboard Preview
<img width="1869" height="689" alt="Screenshot 2026-01-28 131747" src="https://github.com/user-attachments/assets/317adbc2-e005-46cf-b953-672c65f31d5e" />

3️⃣ Key Business Insights
📈 Insight Summary

📍 Neighborhood is the strongest price determinant

🏊 Private pools increase price per sqft significantly

🏠 Larger properties command higher total prices

⭐ Quality directly impacts property valuation

🛏️ 2-bedroom properties are the most common


## 📌 Conclusion
This Excel dashboard provides actionable insights for real estate investors, buyers, and analysts.

---


