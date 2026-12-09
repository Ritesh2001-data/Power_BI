# 📊 Sales & Profitability Dashboard (Power BI)

An interactive, single-page dashboard that tracks sales, costs, profit, shipments and box volume, with breakdowns by month and salesperson.

> **Note:** I built this as a **guided project** to practise dashboard design and business performance reporting.

## 🖼️ Dashboard Preview

![Sales and Profitability Dashboard](dashboard.png.png)

## 🎯 Objective

To present key business metrics in one view so users can:

- Monitor overall sales, cost and profit performance
- Compare the latest month using month-over-month (MoM) indicators
- Track monthly trends in profitability
- Review performance by salesperson
- Understand how shipments are distributed by box volume

## 📌 Key Metrics

Values reflect the dashboard state shown in the preview.

| Metric | Total | This Month | MoM % |
|---|---|---|---|
| Sales | $34M | 2.53M | -10.8% |
| Boxes | 2M | 142.80K | -17.5% |
| Shipments | 6K | 449 | -10.6% |
| Costs | 13.52M | 926.63K | -19.3% |
| Profit | 20.52M | 1.60M | -4.9% |

The headline gauge shows **60.3%**, which matches total profit as a share of total sales.

## 🧩 Dashboard Components

### 1. KPI Cards
Five cards covering Sales, Boxes, Shipments, Costs and Profit, each showing the total, the current month's value and the MoM change.

### 2. Metric Selector and Monthly Trend
- Buttons for **Boxes, Costs, Profit, Sales, Shipments and Profit %**
- A monthly line chart, shown here with **Profit %** selected
- A dashed reference line to compare monthly values against

### 3. Salesperson Performance Table
- Columns for Person, Sales, Profit, Profit % and LBS %
- Profile images for each salesperson
- Data bars for Profit %
- Colour-coded status icons (red, amber and green)
- Sorted by Sales in ascending order in the preview

### 4. Shipment Distribution
A histogram of **Total Shipments by Box bins** (axis range 0–1,000) with a range slider.

### 5. Gauges
- An overall gauge showing **60.3%**
- A secondary gauge near the shipment chart showing **10.2%**

### 6. Filters
- **Product category:** Bars, Bites, Other
- **Country:** Australia, Canada, India, New Zealand, UK, USA

## 🔍 Key Observations

- **Profitability:** Total profit of 20.52M on $34M in sales reflects a margin of about 60%.
- **Monthly range:** In the period charted, Profit % moves between **57.0%** (November 2023) and **63.3%** (latest month).
- **Latest month:** All five KPIs declined MoM, with Costs showing the steepest drop (-19.3%) and Profit the smallest (-4.9%). Costs fell more sharply than Sales (-10.8%), which is consistent with the higher Profit %.
- **Shipment pattern:** The distribution is right-skewed. Shipments are concentrated in the lower box ranges and become less frequent as box volume increases.
- **Salesperson comparison:** The visible rows show that similar sales values can have noticeably different Profit %.

## 🛠️ Tool Used

- **Power BI**

## 💡 What This Project Demonstrates

- KPI reporting with month-over-month comparison
- Trend and distribution visualisation
- Table formatting with data bars and status icons
- Interactive dashboard layout with filters and a metric selector

## 👤 Author

**Ritesh**
