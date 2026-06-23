# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary

A retail company exported order-level sales data from multiple internal systems. The raw dataset contained several data quality issues including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, calculation mismatches, and order status inconsistencies. The goal was to clean and validate this dataset, apply business rules, create calculated columns, generate a data quality report, and produce pivot-based summary reports for business review.

---

## Dataset Description

| Attribute | Detail |
|-----------|--------|
| **File** | `data/raw_orders.xlsx` |
| **Sheet** | `raw_orders` |
| **Raw Records** | 932 rows |
| **Columns** | 21 |
| **Time Period** | 2024–2025 |
| **Regions** | North, South, East, West |
| **Categories** | Furniture, Office Supplies, Technology |

**Key columns:** `order_id`, `order_date`, `ship_date`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `product_name`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, `order_status`

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Python 3** | Scripting and automation |
| **pandas** | Data loading, transformation, cleaning |
| **numpy** | Numerical calculations |
| **openpyxl** | Excel file creation and formatting |
| **matplotlib** | Screenshot / chart generation |
| **LibreOffice (via recalc.py)** | Formula recalculation |

---

## Folder Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← Original untouched raw data
│   └── cleaned_orders.xlsx      ← Cleaned, validated, with calculated columns
├── outputs/
│   ├── data_quality_report.xlsx ← 7-sheet quality report
│   ├── pivot_summary.xlsx       ← 7-sheet pivot/summary report
│   └── cleaning_log.md          ← Full issue log and decisions
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

---

## Cleaning Steps Performed

### Step 1 — Preserve Raw Data
- Raw file kept untouched at `data/raw_orders.xlsx`
- All work done in `data/cleaned_orders.xlsx`

### Step 2 — Text Field Cleaning
- Stripped leading/trailing whitespace from all text columns
- Collapsed multiple internal spaces using regex (`\s+` → single space)
- Applied `title()` casing for consistency
- Corrected known variants (e.g., `Small  Business` → `Small Business`, `NORTH` → `North`)
- Columns cleaned: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`

### Step 3 — Date Cleaning & Validation
- Built a multi-format date parser supporting 8+ formats (`MM/DD/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`, `DD Mon YYYY`, etc.)
- Standardized all dates to `YYYY-MM-DD` format
- Computed `shipping_delay_days` = `ship_date − order_date`
- Flagged records where ship date is before order date

### Step 4 — Duplicate Handling
- Identified and removed 20 exact duplicate rows
- Identified 32 rows with duplicate `order_id` but conflicting data — flagged with `duplicate_order_id`, retained for human review

### Step 5 — Business Rule Application
See table in the next section.

### Step 6 — Calculated Columns
Created 8 new columns (see Calculated Columns section below).

---

## Business Rules Applied

| Rule Area | Required Action | Applied |
|-----------|----------------|---------|
| Missing `region` | Fill as `Unknown`, flag in quality report | ✅ |
| Missing `ship_mode` | Fill as `Unknown`, flag in quality report | ✅ |
| Missing `discount` | Treat as `0` if other sales fields valid | ✅ |
| Negative discount | Flag as invalid | ✅ |
| Discount > 50% | Flag as invalid | ✅ |
| Cancelled orders | Excluded from completed sales summaries | ✅ |
| Failed payments | Excluded from completed sales summaries | ✅ |
| Refunded orders | Separately summarized | ✅ |
| Ship date before order date | Flag as invalid shipping record | ✅ |

---

## Calculated Columns

| Column | Formula |
|--------|---------|
| `cleaned_discount` | Parsed and validated discount (percentage strings converted) |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` |
| `shipping_delay_days` | `ship_date − order_date` in days |
| `order_month` | Month number from `order_date` |
| `order_year` | Year from `order_date` |
| `data_quality_flag` | `clean` / `warning` / `invalid` |
| `flag_details` | Semicolon-separated list of all issues per record |

---

## Summary of Data Quality Issues Found

| Issue Category | Count |
|----------------|-------|
| Raw records | 932 |
| Exact duplicate rows removed | 20 |
| Records after deduplication | 912 |
| Missing `region` (filled as Unknown) | 26 |
| Missing `ship_mode` (filled as Unknown) | 22 |
| Missing `discount` (filled as 0) | 18 |
| Negative discounts | 16 |
| Discounts > 50% | 7 |
| Ship date before order date | ~16 |
| Conflicting duplicate order IDs | 32 |
| **Final: Clean records** | **644** |
| **Final: Warning records** | **238** |
| **Final: Invalid records** | **30** |

---

## Summary of Pivot Reports

| Sheet | Content |
|-------|---------|
| `1_Sales_By_Region` | Sales & profit by region, sorted by sales descending |
| `2_Sales_By_Category` | Sales & profit by category & sub-category |
| `3_Orders_By_ShipMode` | Order count and avg shipping delay by ship mode |
| `4_ProfitMargin_By_Segment` | Avg profit margin by customer segment, sorted |
| `5_Exceptions_By_Region` | Cancelled / failed / refunded orders by region |
| `6_Monthly_Sales_Trend` | Month-by-month sales, profit, and order count |
| `7_Refunded_Summary` | Refunded orders summarized by region |

---

## Key Business Insights

1. **South is the top-performing region** by total sales among completed, paid orders.
2. **Technology is the highest-revenue category**, followed by Office Supplies and Furniture.
3. **Average profit margin is ~27.35%** across valid completed orders — healthy but varies by segment.
4. **16 records had negative discounts** — likely data entry errors at source that need correction upstream.
5. **32 records share duplicate order IDs** with conflicting data — suggests a data integration issue between source systems that needs remediation.
6. **26 orders had no region assigned** — representing a gap in geographic tracking; all filled as `Unknown` for reporting.
7. **Ship date before order date in ~16 records** — possible system timestamp error or manual data entry issue.
8. **Refunded orders exist across all regions** — the refunded summary (pivot sheet 7) should be reviewed for return rate patterns.

---

## Assumptions and Limitations

### Assumptions
- Discount values > 1 with `%` sign (e.g., `70%`) are converted to 0.70 (decimal fraction)
- Maximum valid discount is 50% — anything above is flagged as invalid
- Only `order_status = Completed` AND `payment_status = Paid` records are counted in the completed sales summary
- Ambiguous date formats (day ≤ 12) default to MM/DD/YYYY interpretation
- Conflicting duplicate order IDs are retained for human review (not auto-resolved)

### Limitations
- Date ambiguity for dates where day ≤ 12 cannot be resolved with full certainty
- No product master or customer master was available for cross-validation
- Cost field accuracy could not be independently verified
- Conflicting duplicates require manual resolution by a business analyst

---

## Screenshots

| File | Description |
|------|-------------|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning — shows mixed formats, casing issues |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns highlighted; quality flags color-coded |
| `screenshots/pivot_summary_1.png` | Sales & profit by region with chart and table |
| `screenshots/pivot_summary_2.png` | Monthly trend, category analysis, and segment sales |
