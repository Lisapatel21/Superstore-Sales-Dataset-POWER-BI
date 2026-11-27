# Superstore Sales Dashboard — Step-by-Step Submission Guide

Power BI Practical Report 1 · Build guide, verification checklist, and troubleshooting

---

## Contents

0. [Audit of your current `.pbix`](#part-0--audit-of-your-current-pbix-fix-these-first)
1. [Setup & load data](#part-1--setup--load-data)
2. [Power Query cleaning & transformation](#part-2--power-query-cleaning--transformation)
3. [KPI cards & bar charts](#part-3--kpi-cards--bar-charts)
4. [Formatting & page layout](#part-4--formatting--page-layout)
5. [Slicers & filters](#part-5--slicers--filters)
6. [Edit interactions](#part-6--edit-interactions)
7. [Page 2 — order table](#part-7--page-2-order-table)
8. [Submission checklist & screenshot table](#part-8--submission-checklist--screenshot-table)
9. [Troubleshooting](#part-9--troubleshooting)

---

## Part 0 — Audit of your current `.pbix`

I inspected the report definition inside `Superstore_sales_Dashboard.pbix`. Most of the formatting is in place, but several items would cost marks or show wrong numbers. Fix these first.

### What is already correct

| Item | Status |
|---|---|
| Page 1 canvas 1280 × 720 | ✅ |
| 4 KPI cards, 28 pt bold `#4A4A4A` | ✅ |
| Total Customers = distinct count of `Customer ID` | ✅ |
| Average Order Sales = average of `Sales` | ✅ |
| Category chart: sorted descending, labels 10 pt, vertical gridlines off, `#CC0000` | ✅ |
| Category chart subtitle *Consumer & Corporate Segments* | ✅ |
| Page-level `Ship Mode` filter = Standard Class + Second Class | ✅ |
| Region slicer horizontal, Category slicer list | ✅ |
| Page 2 contains a Table visual | ✅ |
| Theme applied (Fluent 2 base + CopilotDefault custom) | ✅ |

### What needs fixing

| # | Finding | Why it matters | Fix |
|---|---|---|---|
| 1 | **Total Orders card is a Minimum of `Order Region Code`**, not a Distinct Count of `Order ID`. | Shows a text code (for example `CA`) instead of an order count. | Add `Order ID` to the card and choose **Count (Distinct)**. If `Order ID` no longer exists, see finding 2. |
| 2 | **The original `Order ID` appears to have been replaced by the split** (the table uses `Order ID.1`). | A split replaces the source column, so you cannot count distinct orders. | In Power Query, **Duplicate Column** first, then split the copy (Part 2, steps 5–6). |
| 3 | **Slicers have saved selections**: Category = Furniture only; Region excludes Central and South. | Every visual is silently filtered, so totals will be wrong for a reviewer. | Click each slicer and **clear selection** (eraser icon, or Ctrl+click the selected item). Save. |
| 4 | **Average Order Sales card sits off-canvas** (x ≈ 1419 on a 1280-wide page). | It is invisible in the page view. | Re-position all cards (layout table in Part 4). |
| 5 | **No Top N filter exists** and no visual shows `Sub Category`. | Requirement not met. | Add a third bar chart (Part 3.6) and apply Top N (Part 5.3). |
| 6 | **Only one interaction is edited** (Category chart → Region chart = None). | Requirement is at least three source visuals. | Configure as in Part 6. |
| 7 | **Page background is white** (theme colour, 0% transparency). | Requirement is `#F5F5F5`. | Part 4.2. |
| 8 | **Page 2 is 1920 × 1080**, Page 1 is 1280 × 720. | Inconsistent canvas. | Set both to Custom 1280 × 720. |
| 9 | Total Sales card has no label; Region chart has no subtitle; Page 2 table has no title. | Requirement: meaningful titles and subtitles. | Parts 4.4 and 7. |
| 10 | Region chart also uses `#CC0000`. | Brief calls for red as primary and `#4A4A4A` for secondary bars. | Make Sales by Region `#4A4A4A` (Part 3.5). |
| 11 | **Filters pane is saved as collapsed.** | You will think the filter UI is missing. | **View → Filters** (see Part 9). |
| 12 | Table shows `Order Date` as a Year/Quarter/Month/Day hierarchy and `Order ID.1`. | Four extra columns and wrong field. | Use the plain `Order Date` field and the full `Order ID` (Part 7). |

> The `.pbix` also does not store the **Gridlines / Snap to grid** toggles, because they are application settings. Re-enable them and take a screenshot as evidence.

---

## Part 1 — Setup & Load Data

1. Open **Power BI Desktop**.
2. **Home → Get data → Text/CSV** (or **Excel workbook**).
3. Select the Superstore file and click **Open**.
4. In the preview dialog click **Transform Data**. Do **not** click Load yet.

---

## Part 2 — Power Query Cleaning & Transformation

### 2.1 Explore the Power Query Editor (for screenshots)

| Area | Where | What to show |
|---|---|---|
| Queries pane | Left side | Query name `Superstore_sales_Dataset` (rename via right-click → Rename) |
| Data preview | Centre | Column headers and data |
| Applied Steps | Right → **Query Settings** | The ordered step list |
| Formula bar | Below ribbon (**View → Formula Bar**) | The M expression of the selected step |
| Column quality / distribution / profile | **View → Data Preview** group | Tick **Column quality**, **Column distribution**, **Column profile** |
| Advanced Editor | **Home → Advanced Editor** | Complete M-code |

> Tip: tick **Column profiling based on entire data set** in the status bar (bottom left), otherwise profiling uses only the first 1,000 rows.

### 2.2 Transformation steps

| Step | Menu path | Notes |
|---|---|---|
| 1. Rename column | Right-click `Sub-Category` → **Rename** → `Sub Category` | Or double-click the header |
| 2. Date types | Select `Order Date` (and `Ship Date`) → **Transform → Data Type → Date** | Choose **Replace current** |
| 3. Sales type | Select `Sales` → **Data Type → Decimal Number** | Icon shows `1.2` |
| 4. Quantity type | `Data Type → Whole Number` | **Only if the column exists.** It does not in your dataset version, so state this in the report |
| 5. Duplicate Order ID | Select `Order ID` → **Add Column → Duplicate Column** | Creates `Order ID - Copy` |
| 6. Split copy | Select `Order ID - Copy` → **Transform → Split Column → By Delimiter** → *Custom* `-` → **Left-most delimiter** | Produces two columns |
| 7. Rename split result | Rename first piece to `Order Region Code`; delete the second piece (or rename it `Order Suffix`) | |
| 8. Remove nulls | **Home → Remove Rows → Remove Blank Rows** | Also use the column filter on `Sales` to uncheck `null` |
| 9. Filter Segment | `Segment` dropdown → uncheck **Home Office** | Leaves Consumer and Corporate |
| 10. Remove columns | Select `Row ID`, `Country`, `Postal Code` → right-click → **Remove Columns** | Skip any that are not present |
| 11. Apply | **Home → Close & Apply** | Wait for load to finish |

### 2.3 Complete M-code (paste into Advanced Editor and adjust the path)

```powerquery
let
    Source = Csv.Document(
        File.Contents("C:\Data\Sample - Superstore.csv"),
        [Delimiter = ",", Encoding = 1252, QuoteStyle = QuoteStyle.Csv]
    ),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),

    // 1. Rename
    RenamedColumns = Table.RenameColumns(
        PromotedHeaders,
        {{"Sub-Category", "Sub Category"}},
        MissingField.Ignore
    ),

    // 2-3. Data types (add {"Quantity", Int64.Type} only if the column exists)
    ChangedTypes = Table.TransformColumnTypes(
        RenamedColumns,
        {
            {"Order Date", type date},
            {"Ship Date",  type date},
            {"Sales",      type number}
        },
        "en-US"
    ),

    // 4. Remove blank rows and rows with no Sales
    RemovedBlankRows = Table.SelectRows(
        ChangedTypes,
        each not List.IsEmpty(List.RemoveMatchingItems(Record.FieldValues(_), {"", null}))
    ),
    RemovedNullSales = Table.SelectRows(RemovedBlankRows, each [Sales] <> null),

    // 5. Keep Consumer and Corporate
    FilteredSegment = Table.SelectRows(
        RemovedNullSales,
        each [Segment] = "Consumer" or [Segment] = "Corporate"
    ),

    // 6. Duplicate Order ID, then split the copy at the left-most "-"
    DuplicatedOrderID = Table.DuplicateColumn(FilteredSegment, "Order ID", "Order ID - Copy"),
    SplitOrderID = Table.SplitColumn(
        DuplicatedOrderID,
        "Order ID - Copy",
        Splitter.SplitTextByEachDelimiter({"-"}, QuoteStyle.Csv, false),
        {"Order Region Code", "Order Suffix"}
    ),
    DroppedSuffix = Table.RemoveColumns(SplitOrderID, {"Order Suffix"}),

    // 7. Remove unnecessary columns
    RemovedColumns = Table.RemoveColumns(
        DroppedSuffix,
        {"Row ID", "Country", "Postal Code"},
        MissingField.Ignore
    )
in
    RemovedColumns
```

> **Why duplicate first?** Splitting in place replaces `Order ID`, which makes **Total Orders (distinct count)** impossible. Duplicating keeps the full ID.
>
> **Recovery if you already split in place:** select the split columns (`Order ID.1`, `Order ID.2`), **Transform → Merge Columns**, separator *Custom* `-`, name it `Order ID`, then re-do the split on a duplicate.

---

## Part 3 — KPI Cards & Bar Charts

Work on **Page 1**. Rename the page: double-click the tab → `Sales Overview`.

### 3.1 KPI cards

Add four **Card** (or **Card (new)**) visuals: **Visualizations pane → Card**.

| Card | Field | Aggregation (field well dropdown) | Display name |
|---|---|---|---|
| 1 | `Sales` | **Sum** | Total Sales |
| 2 | `Order ID` | **Count (Distinct)** | Total Orders |
| 3 | `Customer ID` | **Count (Distinct)** | Total Customers |
| 4 | `Sales` | **Average** | Average Order Sales |

Rename: in the field well, double-click the field name (or right-click → **Rename for this visual**).

Format each card: **Format visual → Visual → Callout value** (or **Values** in new card): Font size `28`, **Bold** on, colour `#4A4A4A`. **Label / Category label** on, showing the display name.

Optional measures (**Home → New measure**) if you prefer explicit DAX:

```dax
Total Sales        = SUM ( Superstore_sales_Dataset[Sales] )
Total Orders       = DISTINCTCOUNT ( Superstore_sales_Dataset[Order ID] )
Total Customers    = DISTINCTCOUNT ( Superstore_sales_Dataset[Customer ID] )
Average Order Sales = AVERAGE ( Superstore_sales_Dataset[Sales] )
Avg Order Value    = DIVIDE ( [Total Sales], [Total Orders] )   -- true AOV, optional
```

### 3.2 Chart 1 — Sales by Category

1. **Visualizations → Clustered bar chart**.
2. **Y-axis**: `Category`. **X-axis**: `Sales` (Sum).
3. Sort: **… (More options) → Sort axis → Sum of Sales → Sort descending**.
4. **Format visual → Visual → Data labels**: On, size `10`.
5. **X-axis / Value axis → Gridlines**: Off.
6. **Colors → Default colour**: `#CC0000`.

### 3.3 Chart 2 — Sales by Region

Same steps with `Region`. Sort descending, labels `10`, gridlines off.

### 3.4 Chart 3 — Top 5 Sub Categories by Sales

Same steps with `Sub Category`. Filter is added in Part 5.3.

### 3.5 Colour rule

| Visual | Bar colour |
|---|---|
| Sales by Category | `#CC0000` (primary) |
| Top 5 Sub Categories | `#CC0000` (primary) |
| Sales by Region | `#4A4A4A` (secondary) |

### 3.6 Confirm sort

Open **… → Sort axis** and verify a tick beside **Sum of Sales** and **Sort descending**.

---

## Part 4 — Formatting & Page Layout

### 4.1 Canvas size (16:9)

Click blank canvas → **Format pane → Page → Canvas settings** → **Type: Custom**, **Width 1280**, **Height 720**. Repeat for Page 2.

### 4.2 Background

**Format pane → Page → Canvas background** → **Color `#F5F5F5`** → **Transparency 0%**.
Also set **Wallpaper** to the same colour if a different margin shows.

### 4.3 Gridlines and Snap to grid

**View ribbon → Page options → tick Gridlines and Snap to grid.** (Some versions: **View → Show gridlines / Snap objects to grid**.)

### 4.4 Titles and subtitles

For each visual: **Format visual → General → Title** (On) and **Subtitle** (On).

| Visual | Title | Subtitle |
|---|---|---|
| Page title (text box, **Insert → Text box**) | Superstore Sales Dashboard | Consumer & Corporate Segments |
| Chart 1 | Sales by Category | Consumer & Corporate Segments |
| Chart 2 | Sales by Region | Consumer & Corporate Segments |
| Chart 3 | Top 5 Sub Categories by Sales | Consumer & Corporate Segments |
| Page 2 table | Order Details | Standard & Second Class shipments |

### 4.5 Theme

**View → Themes → choose a clean built-in theme** (for example *Executive* or *City Park*), or import your own JSON with **Browse for themes**. Apply the theme **before** manual formatting so your overrides sit on top.

### 4.6 Recommended layout (1280 × 720)

Set exact values in **Format visual → General → Properties → Size / Position**.

| Element | X | Y | Width | Height |
|---|---|---|---|---|
| Page title text box | 16 | 8 | 1248 | 40 |
| KPI 1 — Total Sales | 16 | 56 | 297 | 100 |
| KPI 2 — Total Orders | 333 | 56 | 297 | 100 |
| KPI 3 — Total Customers | 650 | 56 | 297 | 100 |
| KPI 4 — Average Order Sales | 967 | 56 | 297 | 100 |
| Region slicer (horizontal) | 16 | 168 | 820 | 56 |
| Category slicer (dropdown) | 852 | 168 | 412 | 56 |
| Chart 1 — Sales by Category | 16 | 240 | 405 | 464 |
| Chart 2 — Sales by Region | 437 | 240 | 405 | 464 |
| Chart 3 — Top 5 Sub Categories | 858 | 240 | 406 | 464 |

No element should exceed x = 1280 or y = 720.

---

## Part 5 — Slicers & Filters

### 5.1 Region slicer (horizontal tiles)

1. **Visualizations → Slicer**, field `Region`.
2. **Format visual → Slicer settings → Options → Style: Tile** (or **Horizontal** list), **Orientation: Horizontal**.
3. Make sure **no region is selected** before saving.

### 5.2 Category slicer (dropdown or list)

1. Slicer with field `Category`.
2. **Slicer settings → Options → Style: Dropdown**.
3. Clear any selection.

### 5.3 Visual-level Top N filter

1. Click **Chart 3**.
2. Open the **Filters pane** (**View → Filters** if hidden).
3. Under **Filters on this visual**, expand **Sub Category**.
4. **Filter type → Top N**.
5. **Show items: Top**, value `5`.
6. **By value:** drag `Sales` from the Data pane (it shows as *Sum of Sales*).
7. Click **Apply filter**.

### 5.4 Page-level filter

1. Click blank canvas.
2. In the Filters pane, drag `Ship Mode` to **Filters on this page**.
3. Filter type **Basic filtering**; tick **Standard Class** and **Second Class**.

> Lock the filter (padlock icon) if you do not want viewers to change it.

---

## Part 6 — Edit Interactions

1. Select a **source visual**.
2. **Format ribbon → Edit interactions** (turn on).
3. On each target visual, click the icon at its top-right: **Filter** (funnel), **Highlight** (chart), or **None** (⊘).
4. Turn **Edit interactions** off when done.

Configure at least three sources, for example:

| Source visual | Target visual | Setting | Reason |
|---|---|---|---|
| Category slicer | Chart 3 (Top 5 Sub Categories) | **Filter** | Slicer narrows sub-categories |
| Chart 1 — Sales by Category | Chart 2 — Sales by Region | **Highlight** | Shows category share within each region |
| Chart 2 — Sales by Region | Chart 3 — Top 5 Sub Categories | **Filter** | Region drills the Top 5 list |
| Region slicer | KPI Card 4 (Average Order Sales) | **None** | Demonstrates exclusion |

Your file currently has only *Chart 1 → Chart 2 = None*. Add the rest, then take a screenshot of each source with Edit interactions on.

> Top N + Highlight: a Top N filter is evaluated within the current filter context, so the five sub-categories can change when a region is selected. That is expected behaviour.

---

## Part 7 — Page 2 (Order Table)

1. **+** (new page) → rename `Order Details`. Canvas Custom `1280 × 720`, background `#F5F5F5`.
2. **Visualizations → Table**.
3. Add columns in this order: `Order ID`, `Order Date`, `Customer Name`, `Segment`, `Category`, `Sub Category`, `Product Name`, `Region`, `Sales`.
4. In the **Columns** well, click the dropdown on `Order Date` → choose **Order Date** (not *Date Hierarchy*) to avoid Year/Quarter/Month/Day columns.
5. **Format visual → Grid / Column headers**: header fill `#4A4A4A`, white bold text; Values font 11 pt; **Totals** On for `Sales`.
6. Title *Order Details*, subtitle *Standard & Second Class shipments*.
7. Size: X 16, Y 56, Width 1248, Height 648.

---

## Part 8 — Submission Checklist & Screenshot Table

### 8.1 Requirement checklist

| ☐ | Requirement | Where to verify |
|---|---|---|
| ☐ | `Sub-Category` renamed to `Sub Category` | Applied Steps |
| ☐ | `Order Date` Date, `Sales` Decimal | Column header icons |
| ☐ | Null rows removed | Column quality shows 0% empty |
| ☐ | Segment = Consumer, Corporate only | Segment column distribution |
| ☐ | `Order Region Code` from left-most `-` | Data preview |
| ☐ | `Row ID`, `Country`, `Postal Code` removed | Column list |
| ☐ | Close & Apply executed | Fields pane shows the table |
| ☐ | 4 KPI cards, correct aggregations | Field well |
| ☐ | Bar charts descending, labels 10 pt | Format pane |
| ☐ | Vertical gridlines off | Format pane |
| ☐ | Palette `#CC0000` / `#4A4A4A` | Format pane |
| ☐ | Canvas 1280 × 720, background `#F5F5F5` | Page format |
| ☐ | Gridlines + Snap to grid on | View ribbon |
| ☐ | Theme applied | View → Themes |
| ☐ | Region and Category slicers, **cleared** | Canvas |
| ☐ | Page filter Ship Mode (2 values) | Filters pane |
| ☐ | Top 5 Sub Categories filter | Filters pane |
| ☐ | ≥ 3 interaction sources edited | Edit interactions |
| ☐ | Page 2 table | Page tab |

### 8.2 Screenshot plan

| # | Screenshot | Filename |
|---|---|---|
| 1 | Power Query: Queries pane, preview, Applied Steps, formula bar | `01_power_query_applied_steps.png` |
| 2 | Column quality / distribution / profile | `02_column_quality_distribution_profile.png` |
| 3 | Advanced Editor with M-code | `03_m_code.png` |
| 4 | Page 1 full dashboard, all slicers cleared | `04_page1_dashboard.png` |
| 5 | Page 2 table | `05_page2_table.png` |
| 6 | Filters pane (page filter + Top N) | `06_filters_pane_topn.png` |
| 7 | Edit interactions (one per source visual) | `07_edit_interactions_*.png` |
| 8 | View ribbon with Gridlines and Snap to grid ticked | `08_gridlines_snap.png` |

### 8.3 Final steps

1. Clear every slicer and visual highlight.
2. **File → Save** (Ctrl+S).
3. Optionally **File → Export → PDF**.
4. Package: `.pbix`, `README.md`, `SUBMISSION_GUIDE.md`, and the `screenshots/` folder.

---

## Part 9 — Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Profit`, `Quantity`, `Discount` missing | Not in this dataset version | Use Sum / Distinct Count / Average of available fields; note it in the README. Do not fabricate columns |
| Error *"column 'Quantity' not found"* in Applied Steps | The type-change step lists a missing column | Open the step's gear icon or edit M-code and remove `Quantity` |
| `Sub-Category` renamed but visuals break | Old field name in a visual | Remove the field from the well and add `Sub Category` again |
| Cannot count distinct orders | `Order ID` was split in place | Duplicate first (Part 2.3), or merge back |
| `Order ID.1` / `Order ID.2` appear | Default names after split | Rename to `Order Region Code`; delete the unused piece |
| Total Orders shows text (e.g. `CA`) | Aggregation is Min/Max on a text column | Field well dropdown → **Count (Distinct)** on `Order ID` |
| Numbers look too small or filtered | A slicer has a saved selection | Clear slicers (eraser icon) and check **Filters pane** for visual/page filters |
| **Filters pane is collapsed or missing** | Pane closed or collapsed | **View → Filters** (tick), then click the `‹` arrow at the right edge to expand. Also try **Reset to default** under View → Reset |
| Filter drag-and-drop does nothing | No visual selected | Click the visual (not just the canvas) first; the pane shows *Filters on this visual* only when selected |
| **Theme overrides** your colours | A visual-level setting beats the theme; or a theme was applied *after* formatting | Apply the theme first; for stubborn visuals use **Format visual → Reset to default** on that card, then re-apply colours. A custom colour set with *fx* conditional formatting also overrides theme |
| Bars revert to theme colours | `Vary colours by category` is On | **Colors → Vary colors by category: Off**, then set Default colour |
| Gridlines still visible | Horizontal vs vertical confusion | In a bar chart the **value (X) axis** draws vertical gridlines: **X-axis → Gridlines → Off** |
| Sort order will not stay | Sorted by category instead of value | **… → Sort axis → Sum of Sales**, then **Sort descending** |
| Top N shows more than 5 | Filter not applied | Click **Apply filter** after setting the value and *By value* |
| Top N changes when slicers move | Expected: Top N respects other filters | Document it; it is not a bug |
| **Cannot select an overlapping visual** | Visuals stacked or a background shape on top | **View → Selection** pane to pick by name; or **Format → Arrange → Send to back** |
| Click selects the wrong element | Clicking inside the chart selects the data point, not the container | Click the visual's border or the empty space inside it, or use the Selection pane |
| Visual vanished | Positioned off-canvas | Select it in the Selection pane and set X/Y in **General → Properties → Size / Position** |
| Snap to grid not working | Setting off or shift-drag in use | **View → Snap to grid** ✔; do not hold Alt while dragging |
| Edit interactions icons not visible | Source visual not selected | Select the source first, then enable **Edit interactions** |
| Slicer will not filter a visual | Interaction set to **None** | Check Edit interactions for that slicer |
| Page 2 table shows Year/Quarter/Month/Day | `Order Date` used as hierarchy | Field well dropdown → select **Order Date** instead of *Date Hierarchy* |
| Load fails / path error | CSV moved | **Home → Transform data → Data source settings → Change Source** |
| Text looks wrong on another PC | Font missing | Use Segoe UI or Arial |

---

*Prepared for Power BI Practical Report 1. Author details (Lisa Patel, GR No 13988, 27/11/2026) are filled in `README.md`.*
