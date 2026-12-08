# IKEA Customer Analytics & RFM Segmentation

An end-to-end data analytics project built with **SQL**, **Python (pandas)**, and **Power BI** to analyze over **1.03 million** retail transactions, segment **5,881** customers using RFM (Recency, Frequency, Monetary) scoring, and track churn trends across an interactive three-page BI dashboard.

> **Disclaimer:** This project uses an IKEA-inspired visual theme and business framing for educational and portfolio storytelling purposes. All metrics are derived from the public, anonymized **Online Retail II** dataset (UCI Machine Learning Repository) and do not represent actual IKEA financial or customer data.

---

## 📌 Business Problem & Objectives

Leadership lacked a structured framework to evaluate customer lifetime value or identify customers quietly slipping toward churn. Retention outreach was reactive rather than targeted.

**Key Business Questions Answered:**
1. Who are our highest-value customers, and how much revenue do they generate?
2. Which customer segments have gone quiet and face elevated churn risk?
3. How do revenue, active customer counts, and churn rates trend across months, quarters, and years?
4. How do customer engagement and average customer value vary across geographic markets?
5. What targeted retention or growth actions should be prioritized for each segment?

---

## 📊 Key Analytical Findings

* **Revenue Concentration (Pareto Effect):** **Champions** (~22% of the customer base) generate roughly **68% of total revenue ($17M overall)**, demonstrating a strong 80/20 value concentration.
* **High Churn Exposure:** Overall churn stands at **50.86%** (defined using a **90-day** inactivity threshold), highlighting retention as a major lever for revenue protection.
* **Segment Value Spread:** Average Customer Value sits at **$2,954** overall, ranging from a few hundred dollars among *Lost* buyers to several thousand dollars among *Champions*.
* **Seasonality:** Revenue exhibits pronounced **Q4 seasonal peaks**, aligning with year-end gifting and home decor purchasing cycles.

---

## 🛠️ Tech Stack & Architecture

| Layer | Tools Used | Role in Pipeline |
| :--- | :--- | :--- |
| **Data Engineering & Cleaning** | SQL Server / T-SQL | Schema standardization, mixed date parsing, deduplication (`1,067,371` raw → `1,033,036` clean rows) |
| **Feature Engineering & Modeling** | Python (`pandas`), Google Colab | Filtering valid purchases (`779,495` rows), RFM quintile scoring, 6-tier customer segmentation, 90-day churn flagging |
| **BI & Data Visualization** | Power BI Desktop, DAX | Star/flat-table reporting model, custom KPI measures, bookmark navigation, interactive slicers |

---

## 🔄 Step-by-Step Pipeline Execution

### 1. SQL Data Extraction, Type Standardization & Deduplication
Raw multi-year transaction sheets (`2009–2011`) were consolidated into a unified table (`RetailCleaned.csv` with `1,033,036` rows). Mixed date formats and alphanumeric invoice prefixes (`C` for cancellations) were standardized prior to export.

```sql
-- Standardize mixed date formats and numeric pricing during table consolidation
SELECT
    Invoice,
    StockCode,
    Description,
    Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10, 2), Price) AS Price,
    Customer_ID,
    Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

### 2. Python RFM Scoring & Churn Flagging
Using `pandas`, anonymous guest checkouts (`Customer_ID IS NULL`) and returns/cancellations (`Quantity <= 0`) were filtered out (`253,541` rows removed), leaving **779,495 valid purchase transactions** across **5,881 unique customers**.

* **Snapshot Date:** `2011-12-10`
* **Recency (`R`):** Days elapsed since the customer's most recent order (inverted quintiles: `5` = most recent, `1` = least recent).
* **Frequency (`F`):** Count of unique invoices (`nunique`), ranked with `method='first'` to resolve quintile ties.
* **Monetary (`M`):** Total customer spend (`Quantity * Price`).
* **Churn Flag (`IsChurned`):** `True` if `Recency > 90` days, else `False`.

```python
import pandas as pd

# 1. Load & standardize raw SQL extract
file_path = '/content/drive/MyDrive/RetailCleaned.csv'
df = pd.read_csv(file_path, header=None, low_memory=False)
df.columns = [
    'Invoice', 'StockCode', 'Description', 'Quantity',
    'InvoiceDate', 'Price', 'Customer_ID', 'Country', 'SourceSheet'
]
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])

# 2. Filter valid completed purchases & compute customer-level RFM metrics
rfm_data = df[(df['Customer_ID'].notna()) & (df['Quantity'] > 0)].copy()
rfm_data['LineRevenue'] = rfm_data['Quantity'] * rfm_data['Price']
snapshot_date = pd.to_datetime('2011-12-10')

rfm = rfm_data.groupby('Customer_ID').agg(
    Recency=('InvoiceDate', lambda x: (snapshot_date - x.max()).days),
    Frequency=('Invoice', 'nunique'),
    Monetary=('LineRevenue', 'sum')
).reset_index()

# 3. Assign 1-5 quintile scores
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)

# 4. Map scores to 6 actionable customer segments
def segment_customer(row):
    if row['R_Score'] >= 4 and row['F_Score'] >= 4 and row['M_Score'] >= 4:
        return 'Champions'
    elif row['R_Score'] >= 3 and row['F_Score'] >= 3:
        return 'Loyal'
    elif row['R_Score'] <= 2 and row['F_Score'] >= 3:
        return 'At Risk'
    elif row['R_Score'] >= 4 and row['F_Score'] <= 2:
        return 'New'
    elif row['R_Score'] == 3 and row['F_Score'] <= 2:
        return 'Needs Attention'
    else:
        return 'Lost'

rfm['Segment'] = rfm.apply(segment_customer, axis=1)
rfm['IsChurned'] = rfm['Recency'] > 90

# 5. Enrich transaction table & export for Power BI
df_clean = rfm_data.copy()
df_clean['InvoiceMonth'] = df_clean['InvoiceDate'].dt.to_period('M').dt.to_timestamp()
df_clean['Revenue'] = df_clean['LineRevenue']

df_final = df_clean.merge(
    rfm[['Customer_ID', 'Recency', 'Frequency', 'Monetary', 'R_Score', 'F_Score', 'M_Score', 'Segment', 'IsChurned']],
    on='Customer_ID',
    how='left'
)

df_final.to_csv('/content/drive/MyDrive/EcommerceDashboardData.csv', index=False)
df_final.to_excel('/content/drive/MyDrive/EcommerceDashboardData.xlsx', index=False)
```

---

## 📈 Power BI Dashboard & DAX Measures

The final dataset (`EcommerceDashboardData.xlsx`) powers a 3-page interactive report styled in an IKEA-inspired palette (`#0058A3` Blue, `#FFDB00` Yellow, `#252423` Charcoal, `#FFFFFF` White).

### Core & Advanced DAX Measures

```dax
// --- Core KPIs ---
Total Customers = DISTINCTCOUNT('Sheet1'[Customer_ID])

Total Revenue = SUM('Sheet1'[Revenue])

Avg Customer Value = DIVIDE([Total Revenue], [Total Customers])

Churned % = 
DIVIDE(
    CALCULATE(DISTINCTCOUNT('Sheet1'[Customer_ID]), 'Sheet1'[IsChurned] = TRUE()),
    DISTINCTCOUNT('Sheet1'[Customer_ID])
)

// --- Advanced Analytical Measures (Granularity & Share Analysis) ---
Active Customers = 
CALCULATE(
    DISTINCTCOUNT('Sheet1'[Customer_ID]),
    'Sheet1'[IsChurned] = FALSE()
)

Revenue Share % = 
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL('Sheet1'[Segment]))
)

// Evaluates RFM score per unique customer rather than per transaction line item
Avg R Score (Unique Customer) = 
AVERAGEX(
    VALUES('Sheet1'[Customer_ID]),
    CALCULATE(AVERAGE('Sheet1'[R_Score]))
)
```

### Dashboard Pages & Interactive Features
1. **Page 1 — Landing & Metric Glossary:** Executive entry screen with page navigation buttons and clear definitions for Recency, Frequency, Monetary, and Churn %.
2. **Page 2 — Business Overview:**
   * Headline KPI cards: **5,881 Total Customers**, **$17M Total Revenue**, **50.9% Churned %**, and **$2,954 Avg Customer Value**.
   * **Bookmark View Switcher:** Toggles seamlessly between *Customer Count* and *Revenue* visual layers using Selection groups and display-only bookmarks.
   * Persistent cross-page filter bar (*Month, Quarter, Year, Country, Segment, IsChurned*) with a one-click **Clear All Slicers** reset button.
3. **Page 3 — RFM & Churn Deep Dive:**
   * **Segment Performance Table:** Sorted by Total Revenue (`Champions → Loyal → At Risk → Lost → New → Needs Attention`) with average R, F, and M scores.
   * **Country Performance & Top-5 Value Toggle:** Conditional color gradient formatting on R and F scores plus a bookmark toggle switching between *Segment* and *Top 5 Countries* by Avg Customer Value.
   * **Churn Trend Visuals:** Monthly and quarterly tracking of `Churned %` over time.

---

## 💡 Recommended Business Actions by Segment

| Segment | Customer Profile | Recommended Action |
| :--- | :--- | :--- |
| **Champions** | High R, F, M (`R ≥ 4, F ≥ 4, M ≥ 4`) | Enroll in VIP early-access previews, tiered loyalty perks, and referral incentives. |
| **Loyal** | Consistent repeat buyers (`R ≥ 3, F ≥ 3`) | Cross-sell complementary home & gifting categories to increase Average Order Value. |
| **At Risk** | Formerly frequent buyers going quiet (`R ≤ 2, F ≥ 3`) | Trigger automated win-back campaigns with personalized restock reminders or time-bound offers before 90-day churn hits. |
| **New** | Recent first-time/low-frequency buyers (`R ≥ 4, F ≤ 2`) | Launch a 30-day post-purchase onboarding sequence focused on driving a second order. |
| **Needs Attention** | Moderate recency, low frequency (`R = 3, F ≤ 2`) | Send seasonal Q4 gift guides and curated product bundles to re-ignite engagement. |
| **Lost** | Long inactive, low frequency (`R ≤ 2, F ≤ 2`) | Suppress from high-cost paid retargeting; include only in low-cost seasonal clearance blasts. |

---

## 📁 Suggested Repository Structure

```text
├── 01_sql/
│   └── data_cleaning_and_consolidation.sql
├── 02_python/
│   └── IKEA_RFM_Segmentation.ipynb
├── 03_powerbi/
│   └── IKEA_Customer_RFM_Dashboard.pbix
├── assets/
│   ├── dashboard_home.png
│   ├── dashboard_overview.png
│   └── dashboard_rfm.png
└── README.md
```

## 🚀 How to Reproduce

1. Download the **Online Retail II** dataset from the UCI Machine Learning Repository.
2. Execute the cleaning script in `01_sql/` to consolidate sheets, parse mixed dates, and export `RetailCleaned.csv`.
3. Run `02_python/IKEA_RFM_Segmentation.ipynb` to filter valid transactions, calculate RFM scores, and generate `EcommerceDashboardData.xlsx`.
4. Open `03_powerbi/IKEA_Customer_RFM_Dashboard.pbix` in Power BI Desktop, update the data source path to your local `EcommerceDashboardData.xlsx`, and click **Refresh**.