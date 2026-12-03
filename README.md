# Retail Sales Analytics

An end-to-end retail data analytics portfolio project focused on understanding sales performance, product contribution, customer purchasing behavior, payment preferences, sales channels, and data quality.

The project uses **SQL Server, Python, and Power BI** to transform transaction-level retail data into business insights and an interactive dashboard.

> **Dataset scope:** 12,575 distinct transactions recorded between January 1, 2022 and January 18, 2025. The dataset contains 25 customers, 8 product categories, and 200 distinct item labels.

[SQL Server analysis](src/analysis/Retail_Sales_Analysis.sql) · [Management summary](reports/management_summary.md) · [Power BI project](powerbi/RetailSales.pbip) · [Portfolio walkthrough](reports/portfolio.md)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dataset Overview](#dataset-overview)
- [Data Dictionary](#data-dictionary)
- [Data Quality Assessment](#data-quality-assessment)
- [Key Performance Indicators](#key-performance-indicators)
- [Business Questions](#business-questions)
- [Key Findings](#key-findings)
- [Dashboard](#dashboard)
- [Tools and Technologies](#tools-and-technologies)
- [Project Workflow](#project-workflow)
- [Repository Structure](#repository-structure)
- [How to Run the Project](#how-to-run-the-project)
- [Limitations](#limitations)
- [Further Improvements](#further-improvements)

## Project Overview

Retail businesses generate transaction data that can reveal changes in revenue, product demand, customer behavior, and purchasing channels. However, raw transaction records do not automatically explain what is driving business performance.

This project analyzes retail transaction data to answer practical business questions, identify performance patterns, and communicate findings through an interactive Power BI report.

The analysis covers:

- Overall sales performance and monthly revenue trends.
- Revenue contribution and performance differences across product categories.
- Product-level sales and quantity rankings.
- Online versus in-store purchasing behavior.
- Customer revenue, purchase frequency, and average spending.
- Payment method distribution.
- Differences between transactions with and without recorded discount information.
- Data completeness and its impact on analytical conclusions.

The objective is not only to report what happened, but also to explain **which factors contributed to the observed changes and what the business could investigate or improve next**.

## Business Objectives

1. **Monitor sales performance:** Evaluate recorded revenue, transaction volume, and average order value over time.
2. **Understand product performance:** Identify leading and underperforming categories and items.
3. **Analyze customer behavior:** Compare customer value using revenue, purchase frequency, and average spending per transaction.
4. **Compare sales channels:** Examine differences between online and in-store transactions.
5. **Understand payment preferences:** Measure the distribution of cash, credit card, and digital wallet payments.
6. **Evaluate discount data:** Compare recorded discount statuses while identifying limitations in discount coverage.
7. **Improve decision-making:** Translate analytical results into actionable questions and recommendations for retail management.

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset file | `retail_store_sales.csv` |
| Number of records | 12,575 |
| Number of columns | 11 |
| Distinct transactions | 12,575 |
| Distinct customers | 25 |
| Distinct categories | 8 |
| Distinct item labels | 200 |
| Date range | 2022-01-01 to 2025-01-18 |
| Transaction channels | Online, In-store |
| Payment methods | Cash, Credit Card, Digital Wallet |
| Data granularity | One row per transaction |

### Product categories

The dataset contains the following eight categories:

- Butchers
- Beverages
- Computers and electric accessories
- Electric household essentials
- Food
- Furniture
- Milk Products
- Patisserie

### Payment methods

- Cash
- Credit Card
- Digital Wallet

### Sales channels

- Online
- In-store

## Data Dictionary

The dataset contains 11 columns. The following table describes their meaning and potential analytical use.

| Column | Description | Analytical use |
|---|---|---|
| `Transaction ID` | Unique identifier for a transaction | Transaction counting and record identification |
| `Customer ID` | Identifier assigned to a customer | Customer-level analysis and segmentation |
| `Category` | Product category associated with the transaction | Category performance and revenue contribution |
| `Item` | Item label associated with the transaction | Item-level ranking and product analysis |
| `Price Per Unit` | Recorded price for one unit | Unit price and pricing analysis |
| `Quantity` | Number of units purchased | Demand and sales volume analysis |
| `Total Spent` | Recorded transaction spending | Revenue analysis and average order value |
| `Payment Method` | Payment method used | Payment preference analysis |
| `Location` | Sales channel: Online or In-store | Channel performance comparison |
| `Transaction Date` | Date of the transaction | Daily, monthly, quarterly, and yearly trend analysis |
| `Discount Applied` | Recorded discount status (`True`, `False`, or missing) | Descriptive comparison by discount status |

## Data Quality Assessment

Data quality is important because missing values can affect KPI calculations and business conclusions.

The following figures were calculated directly from the supplied CSV file.

| Column | Missing records | Missing rate |
|---|---:|---:|
| `Item` | 1,213 | 9.65% |
| `Price Per Unit` | 609 | 4.84% |
| `Quantity` | 604 | 4.80% |
| `Total Spent` | 604 | 4.80% |
| `Discount Applied` | 4,199 | 33.39% |
| Other columns | 0 | 0.00% |

### Important data quality observations

**1. Missing discount information**

A total of 4,199 transactions (33.39%) have no recorded value in `Discount Applied`.

These records should be treated as **Unknown**, not automatically classified as transactions without discounts. This distinction is important when comparing discount-related performance.

**2. Missing sales amounts**

There are 604 transactions without a recorded `Total Spent` value. Revenue and AOV calculations should clearly define how these records are handled.

**3. Missing item information**

There are 1,213 transactions without an item label. This limits the completeness of item-level analysis, even though category-level information is available.

**4. Partial January 2025 data**

The dataset ends on January 18, 2025. January 2025 is therefore a partial month and should not be compared directly with complete months without adjusting the comparison period.

### Data handling principles

- Preserve missing values during the initial assessment rather than replacing them without justification.
- Distinguish missing discount information from an explicit `False` value.
- Exclude transactions with missing `Total Spent` from AOV calculations.
- Include recorded zero spending in AOV calculations if such values are present.
- Use consistent date boundaries when comparing different periods.
- Document any filtering, transformation, or imputation applied during analysis.

For more detail, see the [Data Quality Assessment](docs/data_quality.md).

## Key Performance Indicators

The project uses the following KPIs to evaluate sales performance.

| KPI | Definition | Purpose |
|---|---|---|
| Total Recorded Revenue | Sum of non-missing `Total Spent` values | Measure recorded sales value |
| Distinct Transactions | Count of distinct `Transaction ID` values | Measure transaction volume |
| Average Order Value (AOV) | Recorded revenue / transactions with recorded spending | Measure average spending per transaction |
| Total Units Sold | Sum of recorded `Quantity` values | Measure sales volume |
| Revenue Growth (%) | Percentage change in recorded revenue between comparable periods | Evaluate sales growth |
| Category Revenue Contribution (%) | Category revenue / total recorded revenue | Measure category importance |
| Customer Revenue | Recorded revenue grouped by customer | Identify high-value customers |
| Purchase Frequency | Number of distinct transactions per customer | Understand customer activity |
| Channel Revenue Share (%) | Channel revenue / total recorded revenue | Compare channel contribution |

### Baseline metrics

| Metric | Result |
|---|---:|
| Total recorded revenue | 1,552,071.00 |
| Distinct transactions | 12,575 |
| Transactions with recorded spending | 11,971 |
| Average order value | 129.65 |
| Customers | 25 |
| Product categories | 8 |
| Distinct item labels | 200 |

**Metric interpretation:** Total recorded revenue is calculated from non-missing `Total Spent` values. AOV is calculated using the 11,971 transactions with recorded spending. Missing spending is excluded from the AOV denominator; a recorded zero, if present, remains a valid recorded value. The source does not specify a currency or unit, so monetary figures are presented without a currency symbol.

See [KPI Definitions](docs/kpis.md) for the detailed calculation rules.

## Business Questions

The SQL analysis is organized around eight business questions.

| ID | Business question | Analytical approach |
|---|---|---|
| Q1 | Which months experienced the largest revenue movements, and how much did transaction frequency and AOV contribute? | Monthly trend analysis and revenue decomposition |
| Q2 | Which product categories contributed most to revenue changes? | Category contribution and period-over-period comparison |
| Q3 | Which items and channels drove performance within the leading category? | Item ranking, channel breakdown, and concentration analysis |
| Q4 | Were AOV changes associated with units per transaction or weighted unit price? | AOV decomposition using complete records |
| Q5 | How did online and in-store sales compare overall and across categories? | Channel-level revenue, transaction, and AOV comparison |
| Q6 | Which products ranked differently by units sold and revenue? | Item ranking by quantity and recorded revenue |
| Q7 | Which customers generated the most revenue, and was this driven by purchase frequency or spending per visit? | Customer ranking and customer-level decomposition |
| Q8 | How did quantity and AOV differ by recorded discount status within each category and channel? | Descriptive comparison by discount status |

The purpose of these questions is to move beyond high-level reporting and identify the underlying factors associated with business performance.

## Key Findings

The following findings are based on the current analytical results documented in the project.

**1. December 2024 recorded revenue increased compared with November.**

Recorded revenue increased by 4,390.50 (+9.96%) from November to December 2024. The transaction-count component contributed 3,356.49 of the increase. Milk Products recorded the largest category gain (+2,792.00).

See [Monthly and Category Analysis](reports/management_summary.md).

**2. The matched January period showed a decline.**

For January 1–18, 2025, recorded revenue decreased by 961.00 (−3.63%) compared with December 1–18, 2024. Transactions with recorded spending increased from 197 to 202, while AOV decreased from 134.57 to 126.48.

This illustrates why comparisons should use equivalent date windows when the latest month is incomplete.

See [Matched-period Evidence](analysis/results/analytical/q1.json).

**3. Purchase frequency was an important contributor for the highest-revenue customers.**

Customer `CUST_24` ranked first by recorded revenue, generating 68,452.00 across 543 transactions, of which 519 had recorded spending. The customer ranked ninth by AOV.

This indicates that high total customer revenue should not be interpreted as high average spending per transaction alone.

See [Customer Rankings and Decomposition](analysis/results/analytical/q7.json).

**4. Discount information has a substantial coverage gap.**

Discount status is Unknown for 4,199 transactions (33.39%). Comparisons of quantity and AOV by recorded discount status are descriptive. The available data does not establish discount assignment details or discount amounts, so it is not sufficient on its own to measure promotion effectiveness or causal impact.

See [Detailed Insights and Recommendations](reports/insights.md).

### Overall interpretation

The dataset supports analysis of recorded sales, category contribution, customer activity, and channel behavior. However, conclusions should account for missing spending, item, and discount information, as well as the partial final month.

## Dashboard

The Power BI report is organized into three pages to support different levels of business analysis.

![Power BI Sales Overview showing KPI cards, monthly revenue, and category contribution](assets/dashboard_previews/sales-overview.png)

| Dashboard page | Main contents |
|---|---|
| Sales Overview | Recorded revenue, distinct transactions, AOV, spend completeness, monthly trends, and category contributions |
| [Categories and Items](assets/dashboard_previews/categories-and-items.png) | Monthly drill-through, category movement rankings, and item-level revenue and quantity comparisons |
| [Sales Channels and Customers](assets/dashboard_previews/sales-channels-and-customers.png) | Channel comparison by revenue, transactions, and AOV; customer purchase frequency and AOV; discount-status distribution |

The dashboard is designed to let users move from an overall performance view to more detailed category, item, channel, and customer analysis.

## Tools and Technologies

| Tool | Role in the project |
|---|---|
| SQL Server / T-SQL | Querying transaction data, calculating KPIs, ranking performance, and answering business questions |
| Python | Data inspection, preparation, transformation, and validation |
| Power BI | Data modeling, DAX measures, interactive visualizations, and dashboard development |
| Power Query | Importing and transforming modeled data for the Power BI report |
| Git / GitHub | Version control and project documentation |

## Project Workflow

The project follows an end-to-end analytics workflow.

1. **Business understanding:** Define the retail business objectives and translate them into measurable analytical questions.
2. **Data inspection:** Review the dataset structure, data types, value distributions, date coverage, and missing values.
3. **Data preparation:** Prepare the transaction data and create the analytical tables required by the project.
4. **Data modeling:** Organize sales facts and supporting dimensions for analysis.
5. **SQL analysis:** Write and execute queries to calculate KPIs, compare periods, rank categories and customers, and investigate business drivers.
6. **Python validation:** Inspect prepared data and validate important calculations where applicable.
7. **Power BI development:** Build the semantic model, DAX measures, report pages, filters, and drill-through interactions.
8. **Insight communication:** Summarize findings, explain data limitations, and propose areas for further business investigation.

## Repository Structure

The following is the intended project organization. Some supporting files may be added as the project develops.

```text
Retail-Sales-Analytics/
│
├── data/
│   ├── raw/
│   │   └── retail_store_sales.csv
│   └── processed/
│
├── src/
│   ├── analysis/
│   │   └── Retail_Sales_Analysis.sql
│   └── modeling/
│       └── build_model.py
│
├── powerbi/
│   └── RetailSales.pbip
│
├── reports/
│   ├── management_summary.md
│   ├── insights.md
│   └── portfolio.md
│
├── docs/
│   ├── data_quality.md
│   ├── kpis.md
│   ├── model.md
│   ├── reproduction.md
│   └── deliverables.md
│
├── analysis/
│   └── results/
│
├── tests/
│
├── assets/
│   └── dashboard_previews/
│
├── .gitignore
└── README.md
```

## How to Run the Project

### 1. Prepare the environment

- Install Python 3.x if you plan to run the preparation scripts.
- Install SQL Server and SQL Server Management Studio (SSMS) for T-SQL analysis.
- Install Power BI Desktop to open and refresh the report.
- Clone or download this repository.

### 2. Prepare the dataset

Place an authorized copy of the source dataset in the expected project data directory.

If the repository includes the modeling script, run:

```bash
python -B src/modeling/build_model.py
```

The script is expected to generate the processed tables used by the SQL and Power BI components. Refer to the [Reproduction Guide](docs/reproduction.md) for the exact input requirements and configuration.

### 3. Run the SQL analysis

1. Open SQL Server Management Studio.
2. Connect to your SQL Server instance.
3. Import the required processed tables into the target database.
4. Open `src/analysis/Retail_Sales_Analysis.sql`.
5. Execute each complete question block separately.
6. Review the returned results and compare them with the documented findings.

### 4. Open the Power BI report

1. Open `powerbi/RetailSales.pbip` using Power BI Desktop.
2. Configure the data source path according to the [Reproduction Guide](docs/reproduction.md).
3. Apply the changes and refresh the model.
4. Review the report pages and interact with the available filters and drill-through features.

## Limitations

The dataset supports useful descriptive and comparative analysis, but several limitations should be considered:

- **Unspecified currency:** The source data does not identify the currency or monetary unit.
- **Missing discount status:** 33.39% of records have no recorded discount status.
- **Missing transaction spending:** 604 transactions have no `Total Spent` value.
- **Missing item labels:** 1,213 records do not have an item label.
- **Limited customer population:** The dataset contains 25 distinct customer IDs, which may limit generalization.
- **Partial final month:** January 2025 contains data only through January 18.
- **No discount amount or promotion details:** The dataset cannot independently establish the financial impact or causal effectiveness of discounts.
- **No cost information:** Profit, gross margin, and product profitability cannot be calculated reliably from the supplied columns alone.

These limitations should be made explicit when interpreting results or presenting recommendations.

## Further Improvements

Potential next steps include:

- Build customer segments using purchase frequency, recorded revenue, and AOV.
- Analyze customer retention and repeat-purchase behavior over time.
- Investigate seasonal patterns using comparable periods.
- Add product-level performance monitoring and category contribution tracking.
- Explore customer and channel combinations to identify purchasing patterns.
- Improve discount data completeness and capture discount amounts or promotion identifiers.
- Incorporate cost and inventory data to extend the project from sales analysis to profitability and operational analysis.
- Add automated data-quality checks and repeatable analytical tests.

---

## Project Deliverables

- [SQL Server analysis](src/analysis/Retail_Sales_Analysis.sql)
- [Management summary](reports/management_summary.md)
- [Detailed insights and recommendations](reports/insights.md)
- [Data quality assessment](docs/data_quality.md)
- [KPI definitions](docs/kpis.md)
- [Dimensional model](docs/model.md)
- [Reproduction guide](docs/reproduction.md)
- [Portfolio walkthrough](reports/portfolio.md)

---

*This project is intended for learning and portfolio demonstration. All findings should be interpreted within the scope and limitations of the available dataset.*
