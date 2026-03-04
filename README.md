# Superstore Sales & Profitability Analysis

**Tools:** Tableau Desktop  
**Program:** Master in Data Analytics – ProfessionAI

---

## What's this about

This project uses the Superstore dataset — a widely used sample dataset in data visualization practice — to build an exploratory analysis focused on profitability, sales trends, and shipping performance across products, categories, and geographies.

Built as part of my Data Analytics Master at ProfessionAI.

---

## What's inside

The workbook has two main dashboards and a guided story:

**Dashboard 1 – Sales & Profit Overview**
- Sales trend over time (bar chart)
- Sales/Profit trend combined (area chart)
- Sales breakdown by category
- Profit vs Sales scatter by segment

**Dashboard Extra – Geography & Shipping**
- Profit by city (circle map)
- Profit by country (filled map)
- Quantity delivered by shipping mode (pie)
- Shipping costs analysis (heatmap)

**Superstore Analysis Story** – a guided narrative walk-through with 4 story points:
1. Profit per category, colored by profit margin
2. Most profitable products by margin
3. Least profitable products by margin
4. Sales/profit trend overview and conclusions

---

## Calculated fields I created

- **Profit Margin** — `SUM(Profit) / SUM(Sales)` — to compare profitability across products and categories beyond just absolute numbers
- **Total Costs** — `SUM(Sales) - SUM(Profit)` — to understand the cost structure behind each sale

---

## A few things that stood out

- Some products have consistently negative profit margins despite decent sales volume — these show up in the "Products to eliminate" view
- Shipping mode has a visible impact on both cost and quantity delivered
- Profit and sales don't always move together — some high-revenue categories have thin or negative margins

---

## Files

- `progetto.twbx` — packaged Tableau workbook (includes embedded data, opens with Tableau Desktop or Tableau Public)

---

*Part of my ongoing Data Analytics portfolio. More projects coming.*
