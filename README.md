# 🧾 Simple Sales Dashboard (Task 8)

## 🎯 Objective
Create a basic interactive dashboard that shows **sales performance by product category, region, and month**.  
The dashboard helps visualize overall trends and identify top-performing regions and categories.

---

## 🛠️ Tools Used
- **Power BI Desktop** (for dashboard design and visualization)  
- **Python (Pandas)** (for data cleaning and preprocessing)  
- **VS Code** (for running Python scripts)

---

## 📂 Dataset
**File:** `Superstore_Sales.csv`  
**Columns:**
- `Order Date` — Date of order  
- `Region` — Sales region (East, West, South, Central)  
- `Category` — Product category (Furniture, Technology, Office Supplies)  
- `Sales` — Sales amount  
- `Profit` — Profit amount  

A sample dataset (Superstore_Sales.csv) is included in this repository.

---

## 🧹 Data Cleaning Process (Python)
**File:** `clean_sales.py`

Steps performed:
1. Loaded raw data using `pandas`.
2. Removed duplicates and converted numeric columns.
3. Created new columns:
   - `Month-Year` (for time-series charts)
   - `Month-Year-Str` (formatted month-year for display)
4. Saved cleaned and aggregated CSVs for analysis:
   - `Superstore_Sales_cleaned.csv`
   - `sales_by_month.csv`
   - `sales_by_region.csv`
   - `sales_by_category.csv`

### ▶️ To Run:
```bash
python -m venv .venv
.venv\Scripts\activate     # (Windows)
# or source .venv/bin/activate for mac/linux
pip install pandas
python clean_sales.py
