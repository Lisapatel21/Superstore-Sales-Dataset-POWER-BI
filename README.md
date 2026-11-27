[README (1).md](https://github.com/user-attachments/files/35512255/README.1.md)
# Power BI Practical Report 1 — Superstore Sales Dashboard

> An interactive two-page Power BI report that cleans the Sample Superstore dataset in Power Query and presents Consumer & Corporate sales performance through KPI cards, ranked bar charts, slicers, and a detailed order table.

| | |
|---|---|
| **Course / Practical** | Power BI Practical Report 1 |
| **Author** | Lisa Patel · GR No: 13988 |
| **Tool** | Power BI Desktop (PBIR report format) |
| **Report file** | `Superstore_sales_Dashboard.pbix` |
| **Source data** | Sample Superstore Sales Dataset (CSV/Excel, ~9,994 rows) |
| **Date** | 27/11/2026 |
| **Project Video** | [Watch the project walkthrough](https://drive.google.com/file/d/1yi0pkhf9bgD5IdbH7F-_3qXZlDSlxXh3/view?usp=drive_link) |

---

## 1. Objectives

1. Clean and transform raw data with **Power Query** (renaming, typing, filtering, splitting, column removal).
2. Summarise performance with four **KPI cards** and ranked **clustered bar charts**.
3. Apply a consistent **brand palette, theme, and 16:9 canvas** so the report reads as one product.
4. Add **interactivity**: slicers, page-level and visual-level filters, and edited cross-filter interactions.
5. Provide a **detail page** with an order-level table.

---

## 2. Dataset

| Item | Detail |
|---|---|
| Rows | ~9,994 order lines |
| Grain | One row per product line on an order |
| Columns used | Order ID, Order Date, Ship Date, Ship Mode, Segment, Customer ID, Customer Name, Category, Sub Category, Product Name, Region, State, City, Postal Code, Row ID, Sales |
| Not available | `Profit`, `Quantity`, `Discount` (absent from this dataset version) |

> **Adaptation note:** because `Profit`, `Quantity`, and `Discount` are not present, the KPIs rely on **Sum**, **Distinct Count**, and **Average** of `Sales`, `Order ID`, and `Customer ID`.

---

## 3. Data Preparation (Power Query)

| # | Transformation | Result |
|---|---|---|
| 1 | Rename `Sub-Category` → `Sub Category` | Clean, consistent field name |
| 2 | Set data types: `Order Date` → Date, `Ship Date` → Date, `Sales` → Decimal Number (`Quantity` → Whole Number only if present) | Correct sorting, hierarchies, aggregation |
| 3 | Remove rows where all fields (or `Sales`) are null | No empty records |
| 4 | Filter `Segment` to **Consumer** and **Corporate** | Home Office excluded |
| 5 | Duplicate `Order ID`, then split the copy at the left-most `-` → `Order Region Code` | Original `Order ID` preserved for distinct counts |
| 6 | Remove `Row ID`, `Country`, `Postal Code` | Narrower, lighter model |
| 7 | **Home → Close & Apply** | Model loaded as `Superstore_sales_Dataset` |

Full M-code is in [`SUBMISSION_GUIDE.md`](SUBMISSION_GUIDE.md#part-2--power-query-cleaning--transformation).

---

## 4. Report Design

### Page 1 — Sales Overview (1280 × 720)

| Area | Visual | Configuration |
|---|---|---|
| Top row | 4 KPI cards | **Total Sales** (Sum of Sales) · **Total Orders** (Distinct Count of Order ID) · **Total Customers** (Distinct Count of Customer ID) · **Average Order Sales** (Average of Sales); 28 pt bold `#4A4A4A` |
| Slicer row | `Region` (horizontal tile) and `Category` (dropdown / list) | Drive every visual on the page |
| Chart row | Clustered bar — **Sales by Category** | Subtitle *Consumer & Corporate Segments*, sorted descending, labels 10 pt, `#CC0000` |
| | Clustered bar — **Sales by Region** | Sorted descending, labels 10 pt, no vertical gridlines |
| | Clustered bar — **Top 5 Sub Categories by Sales** | Visual-level Top N filter |

### Page 2 — Order Details

A `Table` visual listing Order ID, Order Date, Customer Name, Product Name, and Sum of Sales for drill-through style review.

### Design system

| Element | Value |
|---|---|
| Primary colour (main bars) | `#CC0000` red |
| Secondary colour (secondary bars, KPI values) | `#4A4A4A` charcoal |
| Page background | `#F5F5F5` light grey |
| KPI callout | 28 pt, bold |
| Data labels | 10 pt |
| Gridlines | Vertical gridlines removed |
| Canvas | 16:9, 1280 × 720 |
| Layout aids | Gridlines and Snap to grid enabled |

---

## 5. Interactivity & Filtering

| Level | Setting |
|---|---|
| Page-level filter | `Ship Mode` = **Standard Class**, **Second Class** |
| Visual-level filter | `Sub Category` → **Top N = 5** by `Sum of Sales` |
| Slicers | `Region` (horizontal), `Category` (dropdown/list) |
| Edit interactions | Configured from at least three source visuals (see guide, Part 6) |

---

## 6. Project Video

▶ **Video link:** [https://drive.google.com/file/d/1yi0pkhf9bgD5IdbH7F-_3qXZlDSlxXh3/view?usp=drive_link](https://drive.google.com/file/d/1yi0pkhf9bgD5IdbH7F-_3qXZlDSlxXh3/view?usp=drive_link)

The video walks through the Power Query cleaning steps, both report pages, the filters, and the edited interactions.

---

## 7. How to Open This Project

1. Install the latest **Power BI Desktop** (Windows).
2. Open `Superstore_sales_Dashboard.pbix`.
3. If prompted for the data source, choose **Home → Transform data → Data source settings** and point to your local copy of the Superstore CSV/Excel.
4. Click **Refresh**.
5. Use **View → Filters** if the Filters pane is collapsed.

---

## 8. Repository Structure

```text
.
├── Superstore_sales_Dashboard.pbix   # Power BI report
├── README.md                         # This file
├── SUBMISSION_GUIDE.md               # Step-by-step build + troubleshooting guide
└── screenshots/                      # Evidence images for submission
    ├── 01_power_query_applied_steps.png
    ├── 02_column_quality_distribution_profile.png
    ├── 03_page1_dashboard.png
    ├── 04_page2_table.png
    ├── 05_filters_pane_topn.png
    └── 06_edit_interactions.png
```

---

## 9. Key Skills Demonstrated

- Power Query: Applied Steps, column profiling, M-code, split-by-delimiter, type enforcement
- Aggregation choices: Sum, Distinct Count, Average
- Visual design: palette discipline, hierarchy, labels, gridline control
- Filter scopes: slicer, visual-level, page-level
- Interaction design: Edit interactions (Filter / Highlight / None)

---

## 10. Known Limitations

- No `Profit`, `Quantity`, or `Discount`, so margin and unit analysis are out of scope.
- `Average Order Sales` is the average of **line-level** `Sales`. For true average order value, use `Total Sales ÷ Total Orders` (optional measure in the guide).
- `Order Region Code` is the left-most token of `Order ID` (for example `CA` in `CA-2017-152156`) and reflects the ID's prefix, not necessarily the `Region` column.

---

## 11. Acknowledgements

Dataset: Sample Superstore (publicly available teaching dataset). Built in Microsoft Power BI Desktop.
