# 🏡 House Sales Analytics Dashboard

An interactive Power BI dashboard designed to explore residential property sales, compare average prices, and understand how property features relate to sale prices. 

Built with a **purple-themed glassmorphism aesthetic**, this report combines high-level KPI cards, comparative charts, geographic mapping, and interactive range slicers to deliver actionable real estate insights.

---

## 🎯 Project Objective

The goal of this project is to present house sales data in an intuitive, visually engaging format. It enables users to easily explore property locations, compare average market prices, and analyze how specific property characteristics—such as bedrooms, bathrooms, square footage, and waterfront access—impact overall sale values.

---

## 📷 Dashboard Preview

<img width="1141" height="640" alt="Screenshot 2026-11-27 132947" src="https://github.com/user-attachments/assets/9173c79f-8ac5-4f2f-a878-9018c8a23f0c" />


---

## 📊 Dashboard Overview

### Key Performance Indicators (KPIs)
* **Average Sale Price:** Displays the average selling price across the selected properties.
* **Total Properties Sold:** Shows the total volume of property sales represented in the report.
* **Total Sales:** Displays the cumulative monetary value of all property sales.

### Core Visualizations
* **Property Sales by Location:** An interactive geographic map illustrating property distributions and regional sales performance.
* **Average Price by Bedrooms:** A comparative chart analyzing how average sale prices scale across different bedroom counts.
* **Average Price by Bathrooms:** A comparative chart evaluating the relationship between bathroom counts and average property value.
* **Waterfront vs. Non-Waterfront:** A donut chart breaking down total sales value by waterfront access.

### Interactive Slicers & Filters
* **Bedrooms:** A range slider allowing users to filter properties by bedroom count.
* **Minimum Square Footage (`sqft_living`):** A range slider to segment properties based on interior living area.

*All visuals dynamically cross-filter and respond to slicer selections, allowing users to drill down into specific segments of the housing market.*

---

## 💡 Key Analytical Takeaways

* **Waterfront Premium:** Waterfront properties command a significantly higher average sale price compared to non-waterfront homes, despite representing a smaller fraction of total sales volume.
* **Living Area Impact:** Square footage (`sqft_living`) shows a strong positive correlation with sale price, particularly when paired with higher bathroom counts.
* **Location Clustering:** High-value property sales cluster densely around specific coastal and urban zip codes, visible through the geographic distribution map.

---

## 🎨 Design & UI/UX Highlights

* **Glassmorphism Layout:** Layered, translucent glass-like panels created using custom Power BI shapes and subtle borders.
* **Color Palette:** A cohesive purple-themed background paired with coordinated lavender and violet chart accents.
* **Readability:** High-contrast typography on KPI cards and data labels to ensure clarity against dark/colored backgrounds.
* **Visual Hierarchy:** Consistent spacing, alignment, and logical grouping of KPIs, filters, and analytical visuals.

---

## 🛠️ Tech Stack & Tools

* **Microsoft Power BI Desktop:** Core reporting, data modeling, and visualization.
* **Power Query (M):** Data cleaning, transformation, and preparation.
* **DAX (Data Analysis Expressions):** Custom measures and dynamic KPI calculations.
* **Native Visuals:** Map, Card, Bar/Column Charts, Donut Chart, and Numeric Range Slicers.

---

## 📁 Repository Structure

```text
├── assets/
│   └── dashboard-preview.png      # High-resolution screenshot of the report
├── data/
│   └── house_sales.csv            # Cleaned dataset used for analysis
├── House_Sales_Dashboard.pbix     # Main Power BI project file
└── README.md                      # Project documentation
```

---

## 🚀 How to Use

1. Clone this repository or download the `.pbix` file directly:
   ```bash
   git clone https://github.com
   ```
2. Open `House_Sales_Dashboard.pbix` using **Microsoft Power BI Desktop**.
3. Use the **Bedrooms** and **Minimum Square Footage** sliders on the dashboard to filter the dataset and explore market trends.

---
