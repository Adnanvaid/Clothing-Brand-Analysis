# Insigh BI – Men's T-Shirt Brand Analysis

## Dashboard Link

> https://app.powerbi.com/links/8zsH0RA2Di?ctid=fc8870ce-0297-42fb-a2bd-ac36667afce8&pbi_source=linkShare

## Problem Statement

This Power BI dashboard analyzes a men's T-shirt product dataset to understand **brand-level pricing, discounts, product variety, sales prices, and profitability**.

The objective is to help identify brands offering the highest discounts, brands with the widest product variety, brands with the highest average sale prices, and brands with stronger profit percentages. These insights can support pricing, assortment, and promotional decisions.

The dashboard contains two report pages:

- **Brands** – brand-level overview
- **Details** – detailed visual analysis of pricing, discount, variety, sales price, and profit percentage

## Dataset

The dataset is provided as a CSV file named `Men+Tshirt.csv`.

It contains **1,444 product records** with the following source columns:

- `Brand`
- `Title`
- `Original Price`
- `Sale Price`

The Power BI model also contains derived pricing fields used for analysis, including:

- `Marked_Price`
- `Cost Price`
- `Discount Percentage`
- `Profit Percentage`
- `Sale_Price`

## Steps Followed

### Step 1: Load the Dataset

The CSV dataset was imported into **Power BI Desktop**.

### Step 2: Data Cleaning

The dataset was inspected and prepared before building the dashboard.

Missing values in the supplied CSV were found as follows:

| Column | Missing Values |
|---|---:|
| Brand | 15 |
| Title | 16 |
| Original Price | 150 |
| Sale Price | 16 |

Price fields were converted from currency-formatted text into numeric values so that calculations such as average price and discount percentage could be performed.

### Step 3: Calculated Pricing Fields

The Power BI model uses derived fields for pricing analysis, including discount and profit percentages.

These fields are used to compare brands across:

- Discount percentage
- Sale price
- Profit percentage
- Product variety

### Step 4: Dashboard Design

The report was designed in Power BI Desktop using multiple visualizations to provide a brand-level overview.

The dashboard includes:

- Bar chart for **Top 5 Brands by Average Discount %**
- Donut chart for **Top 5 Brands by Highest Varieties**
- Ribbon chart for **Top 5 Brands by Highest Average Sales Price**
- Area chart for **Top 5 Brands by Highest Average Profit Percentage**
- Pie chart for **Bottom 5 Brands by Average Profit Percentage**
- Brand-level details/table view
- Custom visual elements for dashboard presentation

### Step 5: Top 5 Brands by Average Discount %

The analysis identifies the brands with the highest average discount percentage.

The top five brands in the supplied dataset are:

| Rank | Brand | Average Discount |
|---:|---|---:|
| 1 | iVOC | 89.00% |
| 2 | WUXI | 85.12% |
| 3 | MISCHIEF MONKEY | 84.74% |
| 4 | Voroxy X AG | 84.56% |
| 5 | RED TAPE | 82.90% |

### Step 6: Top 5 Brands by Product Variety

Product variety was analyzed using the number of distinct product titles associated with each brand.

| Rank | Brand | Product Varieties |
|---:|---|---:|
| 1 | The Indian Garage Co | 51 |
| 2 | U.S. Polo Assn. | 44 |
| 3 | NETPLAY | 38 |
| 4 | SNITCH | 36 |
| 5 | THE BEAR HOUSE | 27 |

### Step 7: Top 5 Brands by Average Sale Price

Average sale price was calculated at brand level.

| Rank | Brand | Average Sale Price |
|---:|---|---:|
| 1 | ARMANI EXCHANGE | ₹6,085.57 |
| 2 | BROOKS BROTHERS | ₹5,108.57 |
| 3 | Terra Luna | ₹4,999.00 |
| 4 | SCOTCH & SODA | ₹4,500.00 |
| 5 | kingdom of white | ₹3,599.00 |

### Step 8: Profitability Analysis

Profit percentage was used to compare brand-level profitability.

The dashboard contains:

- **Top 5 Brands by Highest Average Profit Percentage**
- **Bottom 5 Brands by Average Profit Percentage**

This allows the user to quickly identify brands performing better or worse from a profitability perspective.

## Key Insights

### 1. Discounting

**iVOC** has the highest average discount percentage in the supplied dataset at approximately **89%**, followed by WUXI and MISCHIEF MONKEY.

This highlights substantial variation in discounting strategies across brands.

### 2. Product Variety

**The Indian Garage Co** has the highest number of distinct product varieties, followed by **U.S. Polo Assn.**, **NETPLAY**, **SNITCH**, and **THE BEAR HOUSE**.

### 3. Average Sale Price

**ARMANI EXCHANGE** has the highest average sale price at approximately **₹6,085.57**, followed by **BROOKS BROTHERS** at approximately **₹5,108.57**.

### 4. Profitability

The dashboard compares the highest and lowest average profit percentages by brand, making it easier to identify brands that may require pricing or cost optimization.

## Tools & Technologies

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **CSV**
- Data Visualization
- Exploratory Data Analysis


## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Analysis
- Power Query
- DAX
- Data Visualization
- Business Intelligence
- Dashboard Development
- KPI Analysis
- Pricing Analysis
- Brand Performance Analysis

