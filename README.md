# Superstore Sales Performance Analysis

An end-to-end Power BI analysis of a retail store's sales from **2014 to 2017**. The project cleans a raw sales file, builds a set of DAX measures, and turns them into a three-page dashboard that shows where the business makes money, where it loses money, and what it should do about it.

---

## Business Questions

1. How have sales and profit changed from 2014 to 2017?
2. Which categories and sub-categories make money, and which lose it?
3. How much profit is associated with heavy discounting?
4. Which regions perform best and worst?
5. What should the business do next?

---

## From Raw Data to Dashboard

### Overview Page
![Overview Dashboard](superstore-sales-performance-analysis/images/dashboard-overview.png)

### Products Page
![Products Dashboard](superstore-sales-performance-analysis/images/dashboard-products.png)

*Filtering by Category (Furniture shown) exposes the sub-categories that drag profit down:*

![Products filtered to Furniture](superstore-sales-performance-analysis/images/products-furniture-filter.png)

### Discounts & Regions Page
![Discounts and Regions Dashboard](superstore-sales-performance-analysis/images/dashboard-discounts-regions.png)

*The same page filtered to 2017, the year with the largest discount losses:*

![Discounts and Regions in 2017](superstore-sales-performance-analysis/images/discounts-2017-filter.png)

---

## Overview

The project is built in three layers:

1. **`superstore.csv`** — the raw data layer. 9,994 order lines covering Jan 2014 to Dec 2017, kept untouched in `data/raw/`.
2. **Power Query** — the cleaning layer. Fixes the file encoding, date formats and postal codes, and checks column types, missing values and duplicates (see *How It Works* below).
3. **`superstore-sales-dashboard.pbix`** — the visualization layer. A Power BI report with three pages (Overview, Products, Discounts & Regions), a dark theme, year and category slicers, and conditional colors that mark losses in red.

At a glance, the data shows **$2.30M in sales, $286K in profit (a 12.47% margin) and 5,009 orders**.

---

## How It Works

**Data cleaning (Power Query):**

| Issue | Fix |
|---|---|
| File is not UTF-8 | Loaded with Windows-1252 encoding |
| Dates stored as M/D/YYYY text | Converted Order Date and Ship Date with the English (United States) locale |
| New England ZIP codes lost their leading zero | Converted Postal Code to text and padded it to 5 digits |
| Column types | Checked Sales, Quantity, Discount and Profit for the correct number types |
| Missing values and duplicates | Checked all columns (none found) |

**Measures (DAX):**

| Measure | Purpose |
|---|---|
| `Total Sales` | Sum of sales |
| `Total Profit` | Sum of profit |
| `Profit Margin %` | Profit divided by sales |
| `Total Orders` | Distinct count of Order ID (the file has one row per order line) |
| `Profit on 30%+ Discounts` | Net profit on order lines with a discount of 30% or more |

```dax
Total Sales = SUM(superstore[Sales])
Total Profit = SUM(superstore[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Total Orders = DISTINCTCOUNT(superstore[Order ID])
Profit on 30%+ Discounts = CALCULATE([Total Profit], superstore[Discount] >= 0.3)
```

**Dashboard pages:**

| Page | Question it answers | Main visuals |
|---|---|---|
| Overview | Is the business growing? | KPI cards, monthly sales and profit line chart, Year slicer |
| Products | Which products make or lose money? | Profit by sub-category (losses in red), Category slicer |
| Discounts & Regions | Why is profit low, and where? | Profit by discount level, profit by region, Year slicer, 30%+ discount card |

**Dashboard design:**
The report uses a dark theme with blue for profit and red for losses on every page. Sales and profit are shown as separate colored lines so they are easy to tell apart, and discount levels are sorted from 0% to 80% so the drop into losses is visible at a glance.

---

## Key Findings

**1. Profit grew every year, but sales dipped once and margins stayed modest.**
Sales were $484K in 2014, $471K in 2015, $609K in 2016 and $733K in 2017. Profit rose each year, from $49.5K to $93.4K, and the margin stayed between about 10% and 13%.

**2. Heavy discounts are associated with losses.**
Line items with a discount of 30% or more (1,393 of them, about 16% of sales) lost a combined $135K, and 97% of them were unprofitable. Every discount level from 30% up is loss-making, and 70% and 80% discounts are the worst. Lines with discounts under 30% earned about $422K in profit.

**3. The discount losses got larger over time.**
Profit on 30%+ discounts was about -$28K in 2014 and 2015, -$31K in 2016, and -$48K in 2017.

**4. Three sub-categories lose money.**
Tables (about -$17.7K), Bookcases (about -$3.5K) and Supplies (about -$1.2K) are the only sub-categories with negative profit. Furniture brought in $742K in sales but only $18K in profit, while Technology and Office Supplies earned $145K and $122K.

**5. Copiers, Phones and Accessories are the most profitable.**
Copiers lead with about $55.6K in profit, followed by Phones and Accessories at about $44.5K and $41.9K.

**6. Regions differ, but the ranking changes by year.**
Overall, West ($108K) and East ($92K) earn the most, and Central is the lowest ($40K). The ranking is not stable: South was the weakest region in 2015 and 2016, so Central's weakness is worth investigating, not assuming.

---

## Recommendations

1. **Put an approval rule on discounts of 30% or more.** These orders lost $135K, and the loss grew in 2017. Test whether smaller discounts (10–20%) still sell, since those levels were profitable.
2. **Review Tables, Bookcases and Supplies.** Check their pricing, costs and discount levels. Furniture has high sales but very little profit, and Tables alone lose about $17.7K.
3. **Focus on what already works.** Put stock and promotion behind Copiers, Phones and Accessories.
4. **Look into the Central region.** It has the lowest total profit, so check whether discounting or product mix is the cause.

**Next steps:**
- Check whether the Table and Bookcase losses come mainly from heavy discounts or from cost and pricing.
- Compare discount levels by sub-category to see where the 30%+ discounts are concentrated.

---

## Files in This Repository

| File | Description |
|------|-------------|
| `data/raw/superstore.csv` | Original dataset, untouched |
| `powerbi/superstore-sales-dashboard.pbix` | Power BI dashboard — open with Power BI Desktop (free) |
| `images/dashboard-overview.png` | Screenshot — Overview page |
| `images/dashboard-products.png` | Screenshot — Products page |
| `images/dashboard-discounts-regions.png` | Screenshot — Discounts & Regions page |
| `images/products-furniture-filter.png` | Screenshot — Products page filtered to Furniture |
| `images/discounts-2017-filter.png` | Screenshot — Discounts & Regions page filtered to 2017 |

---

## Example — Year by Year

| Year | Sales | Profit | Margin | Orders | Profit on 30%+ Discounts |
|------|-------|--------|--------|--------|--------------------------|
| 2014 | $484.25K | $49.54K | 10.23% | 969 | -$28.04K |
| 2015 | $470.53K | $61.62K | 13.10% | 1,038 | -$28.41K |
| 2016 | $609.21K | $81.80K | 13.43% | 1,315 | -$31.36K |
| 2017 | $733.22K | $93.44K | 12.74% | 1,687 | -$47.57K |

---

## A Note on the Data

The dataset is a widely used practice dataset covering 2014–2017, so it is useful for building and showing analysis skills but does not reflect today's market. Source: https://www.kaggle.com/datasets/arpitagupta11/superstore-csv.

A few things to keep in mind when reading the results:
- The file has no cost, budget or target columns, so the analysis cannot compare results against targets.
- The findings show that heavy discounts go together with losses. They do not prove that discounts alone caused the losses, because product costs and product mix also matter.
- Some Product IDs map to more than one product name, so Product ID was not used as a unique product key.
- The Order ID column repeats across rows because the file is one row per order line, so order counts use a distinct count.

---

## Tools Used

- **Microsoft Power BI** — Power Query data cleaning, DAX measures, dashboard design with conditional formatting, slicers and a custom dark theme
- **GitHub** — version control and project hosting

---

## About

Built by **John Martin S. Villena**, BS Information Technology graduate (Business Analytics) from Bulacan State University.

🔗 [LinkedIn](https://www.linkedin.com/in/jhnmrtnvlln/)
💻 [GitHub](https://github.com/jhnmrtnvlln)
