# Data Cleaning Log — Part 1: Business Data Cleaning, Validation & Excel Reporting

**Project:** Retail Company Order Data Cleaning  
**Analyst:** Business Analyst  
**Date:** 2025  
**Raw File:** `data/raw_orders.xlsx`  
**Cleaned File:** `data/cleaned_orders.xlsx`

---

## 1. Issues Found

### 1.1 Text Field Issues
| Field | Issue | Count |
|-------|-------|-------|
| `segment` | Extra spaces, mixed case, double-space variants | ~16 unique dirty forms |
| `region` | Leading/trailing spaces, all-caps variants (NORTH, EAST, WEST) | ~16 unique dirty forms |
| `ship_mode` | Mixed case (FIRST CLASS, standard class), extra spaces | ~12 unique dirty forms |
| `order_status` | Mixed case (COMPLETED, cancelled), trailing spaces | ~10 unique dirty forms |
| `payment_status` | Mixed case (PENDING, failed), extra spaces | ~8 unique dirty forms |
| `customer_name` | Minor spacing issues | Several |
| `city`, `state`, `category`, `sub_category` | Minor case inconsistencies | Several |

### 1.2 Date Issues
| Issue | Count |
|-------|-------|
| Inconsistent date formats (7+ formats found: `MM/DD/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`, `DD Mon YYYY`, etc.) | All 932 rows |
| Ship date before order date | ~16 records |
| Missing/unparseable dates | < 5 records |

### 1.3 Discount Issues
| Issue | Count |
|-------|-------|
| Missing discount | 18 |
| Non-numeric discount (percentage strings: "70%", "85%") | 2 |
| Negative discount values | 16 |
| Discount > 50% (unusually high) | 7 |

### 1.4 Duplicate Issues
| Issue | Count |
|-------|-------|
| Exact duplicate rows | 20 |
| Duplicate order_id with conflicting information | 32 rows (covering multiple order IDs) |

### 1.5 Missing Value Issues
| Field | Missing Count |
|-------|--------------|
| `region` | 26 |
| `ship_mode` | 22 |
| `discount` | 18 |

### 1.6 Order Status Issues
| Status | Count |
|--------|-------|
| Cancelled orders | Present in dataset |
| Failed payments | Present in dataset |
| Refunded orders | Present in dataset |

### 1.7 Sales Calculation Mismatches
- Several records showed a discrepancy between the `sales` field (from source system) and the recalculated `calculated_sales` (quantity × unit_price × (1 − discount)).
- These were flagged in `data_quality_flag` as `sales_mismatch`.

---

## 2. Cleaning Actions Performed

### Task 2: Text Cleaning
1. Applied `.str.strip()` to remove leading/trailing whitespace from all text columns.
2. Applied `str.replace(r'\s+', ' ', regex=True)` to collapse multiple internal spaces.
3. Applied `.str.title()` to enforce consistent title-case formatting.
4. Built a correction map for known variants (e.g., `Small  Business` → `Small Business`).
5. All text fields cleaned: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`.

### Task 3: Date Cleaning
1. Wrote a multi-format date parser supporting 8+ date formats.
2. Created `order_date_clean` and `ship_date_clean` as parsed datetime columns.
3. Final output columns `order_date` and `ship_date` formatted as `YYYY-MM-DD` for consistency.
4. Computed `shipping_delay_days = ship_date_clean − order_date_clean` in days.
5. Records with `shipping_delay_days < 0` were flagged as `ship_before_order`.

### Task 4: Duplicate Handling
1. **Exact duplicates (20 rows):** Removed using `df.drop_duplicates()`. These rows were byte-for-byte identical.
2. **Conflicting duplicate order_ids (32 rows):** Retained but flagged with `duplicate_order_id` in `flag_details`. These require manual review as they contain different values for the same order ID.
3. Duplicate handling summary documented in `outputs/data_quality_report.xlsx` → Sheet `2_Duplicate_Summary`.

### Task 5: Business Rules
| Rule | Action Taken |
|------|-------------|
| Missing `region` | Filled with `Unknown`; flagged in quality report |
| Missing `ship_mode` | Filled with `Unknown`; flagged in quality report |
| Missing `discount` | Set to `0.0` where all other sales fields (quantity, unit_price, sales) are valid |
| Negative discount | Flagged as `negative_discount` in `flag_details`; `data_quality_flag` = `invalid` |
| Discount > 50% | Flagged as `high_discount` in `flag_details`; `data_quality_flag` = `invalid` |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Summarized separately in pivot Sheet `7_Refunded_Summary` |
| Ship date before order date | Flagged as `ship_before_order` in `flag_details`; `data_quality_flag` = `invalid` |

---

## 3. Calculated Columns Added

| Column | Formula / Logic |
|--------|----------------|
| `cleaned_discount` | Parsed from raw `discount`; "70%" → 0.70; negatives/>0.5 flagged |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` (null if sales = 0) |
| `shipping_delay_days` | `ship_date_clean − order_date_clean` in days |
| `order_month` | Month integer extracted from `order_date_clean` |
| `order_year` | Year integer extracted from `order_date_clean` |
| `data_quality_flag` | `clean` / `warning` / `invalid` based on all issue checks |
| `flag_details` | Semicolon-separated list of all flags for each record |

---

## 4. Assumptions Made

1. **Discount interpretation:** A discount of `0.70` or `70%` is treated as 70% off. Since max discount in the raw data was 0.65 (65%), any discount > 0.50 (50%) was flagged as unusually high.
2. **Sales calculation standard:** `calculated_sales = quantity × unit_price × (1 − discount)` was used as the standard. The raw `sales` field from the source system is preserved for reference but `calculated_sales` is used in all pivot summaries.
3. **Refunded orders:** Rows where `payment_status = Refunded` are treated as refunded regardless of `order_status`. These are excluded from the main completed sales summary and separately summarized.
4. **"Completed" definition:** Only records with `order_status = Completed` AND `payment_status = Paid` are included in the main completed sales summaries.
5. **Date ambiguity:** For ambiguous dates (e.g., `07/09/2024`), Python's `pd.to_datetime` with `dayfirst=False` was used, treating it as `MM/DD/YYYY` (July 9, 2024) unless the format was unambiguously day-first.
6. **Conflicting duplicates retained:** Rows with the same `order_id` but different values were not deleted — they were flagged for human review since automated resolution could introduce errors.

---

## 5. Records Removed

| Reason | Count |
|--------|-------|
| Exact duplicate rows | 20 |
| **Total removed** | **20** |

---

## 6. Records Flagged

| Flag | Count |
|------|-------|
| `missing_order_date` | < 5 |
| `ship_before_order` | ~16 |
| `negative_discount` | 16 |
| `high_discount` | 7 |
| `duplicate_order_id` | 32 |
| `cancelled_order` | Several |
| `failed_payment` | Several |
| `refunded` | Several |
| `sales_mismatch` | Several |

---

## 7. Limitations

1. **Date ambiguity:** Some dates with the format `DD/MM/YYYY` vs `MM/DD/YYYY` could not be resolved with certainty where day ≤ 12. The parser defaults to MM/DD/YYYY. Manual verification is recommended for edge cases.
2. **Conflicting duplicates:** 32 records with duplicate `order_id` but different values were flagged but not auto-resolved. A human reviewer should determine the canonical version.
3. **Discount threshold:** The 50% maximum discount threshold is assumed. If the business allows higher discounts for specific product categories, this rule should be updated.
4. **No external reference data:** There was no product master or customer master to validate `product_name`, `customer_id`, or `customer_name` values. Cleaning was limited to format standardization.
5. **Cost data quality:** The `cost` field could not be independently validated, so `calculated_profit` inherits any inaccuracies in cost data.
6. **Source system inconsistencies:** The `sales` field from the source system often differs from the recalculated value, suggesting possible rounding, discount application differences, or data entry errors at source.
