# Finance Dashboard — Power BI Financial Performance Analytics

> Interactive Power BI dashboard for financial performance monitoring, budget tracking, and KPI reporting. Designed to give finance teams and business leadership a single source of truth for revenue, cost, and profitability metrics.

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](#)
[![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#)

---

## Overview

This dashboard delivers end-to-end financial visibility across revenue streams, cost centres, and profitability metrics — replacing fragmented spreadsheet reporting with a governed, self-service analytics solution.

Built for finance teams, budget owners, and business leadership who need accurate, timely financial data without technical intervention.

---

## Business Problem

Finance and operations teams were working from disconnected Excel reports, making it difficult to:
- Track revenue and cost performance against budget targets in real time
- Identify where financial exposure is concentrated across cost centres
- Produce consistent, audit-ready financial summaries for leadership

This dashboard consolidates those data sources into a single governed model with one version of the truth.

---

## Dashboard Pages

### Page 1 — Executive Financial Summary
High-level KPIs for immediate leadership orientation:
- **Total Revenue** vs. budget target (current period and YTD)
- **Net Profit Margin** with trend indicator
- **Cost vs. Budget Variance** by department
- Revenue trend line: current year vs. prior year

### Page 2 — Revenue Breakdown
Drill into revenue sources:
- Revenue by category, product line, or business unit
- Month-over-month and year-over-year growth rates
- Top revenue contributors with % share of total
- Seasonal trend analysis

### Page 3 — Cost & Expense Analysis
Understand cost structure and identify overruns:
- Cost breakdown by category (OpEx / CapEx)
- Budget vs. actual variance per cost centre
- Expense trend analysis with anomaly highlighting
- Cumulative spend tracking

### Page 4 — Profitability & Margins
Margin analysis by segment:
- Gross and net margin by product/service line
- Contribution margin ranking
- Profitability vs. volume scatter view
- Period comparison with variance explanations

---

## Data Model

### Star Schema Structure
```
Fact Table: Financial Transactions
    ├── dim_date        — Fiscal and calendar date intelligence
    ├── dim_department  — Cost centre and business unit hierarchy
    ├── dim_category    — Revenue/expense type classification
    └── dim_account     — Chart of accounts mapping
```

### Key DAX Measures

```dax
Total Revenue = SUM(Financials[Revenue])

YoY Revenue Growth =
    DIVIDE(
        [Total Revenue] - CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dates[Date])),
        CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dates[Date]))
    )

Budget Variance =
    [Total Revenue] - SUM(Budget[Target])

Net Profit Margin =
    DIVIDE([Net Profit], [Total Revenue], 0)
```

---

## Technical Implementation

### Power Query Transformations
- Multi-source data consolidation (ERP / accounting system exports)
- Currency normalisation and period standardisation
- Null handling and data validation at source
- Calculated columns for fiscal period mapping

### Design Principles
- **Single version of truth** — all metrics derived from one governed data model
- **Self-service** — slicers for period, department, and category require no technical knowledge
- **Audit-ready** — all measure logic is documented and reproducible
- **Performance** — aggregation tables for large transaction datasets

---

## Getting Started

The `.pbix` file can be opened in Power BI Desktop. Connect to your data source by updating the parameters in Power Query:

1. Open Power BI Desktop → Open file: `finance-dashboard.pbix`
2. Navigate to **Transform Data** → **Data Source Settings**
3. Update connection strings to point to your data source
4. Refresh the dataset

**Requirements:** Power BI Desktop (latest version recommended)

---

## Author

**Ailton D'Alcântara** — Data Engineer & Analytics Engineer  
📍 Olten, Switzerland · [LinkedIn](https://linkedin.com/in/ailton-d-alcantara-3a4681195) · [Portfolio](https://succulent-warlock-c69.notion.site/Hey-there-I-m-Ailton-D-Alcantara-1d194e30fb42802991fed77a1de216d6)
