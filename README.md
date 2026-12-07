# 🏦 HDFC Bank – Deposit, Loan Portfolio & Branch Performance Analytics
### Enterprise Multi-Page Power BI Banking Intelligence & Operations Solution

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Financial_KPIs_%26_YoY-0078D4?logo=microsoft)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-M_Engine-2BA84A)](https://learn.microsoft.com/en-us/power-query/)
[![Schema](https://img.shields.io/badge/Data_Model-Banking_Star_Schema-7C3AED)](#%EF%B8%8F-banking-data-architecture--star-schema)
[![Author](https://img.shields.io/badge/Author-Rudhiyansh_Sandanshiv-blue)](#)
[![Institute](https://img.shields.io/badge/Institute-Red_%26_White_Skill_Education-darkred)](#)

---

## 🎥 Project Explanation Video (Google Drive & Local Recording)

> 💡 **Note:** Watch the walkthrough explaining the multi-fact Banking Star Schema, Power Query data profiling, wireframe layout guides, AI-generated canvas backgrounds, DAX financial KPIs, conditional formatting, and 3-page dashboard insights.

* 🔗 **Google Drive Video Link:** **[▶️ Click Here to Watch Project Explanation Video on Google Drive](https://drive.google.com/file/d/YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE/view?usp=sharing)**  
  *(Replace `YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE` with your uploaded Google Drive shareable link — set sharing permission to **Anyone with the link → Viewer**)*
* 📁 **Local Presentation Video:** [`Bank_Dashboard_Presentation.mp4`](Bank_Dashboard_Presentation.mp4) *(Edited & studio-mastered presentation in this repository — `8.1 MB`)*
* **Format & Quality:** MP4 (`1920×1016` clean borderless workspace · `60 FPS` · `H.264` + `AAC 48 kHz`)
* **Duration:** **1 Minute 58 Seconds (`118.05s`)** *(Tightly edited across 23 speech segments — zero dead air, zero taskbar, no off-topic screens)*
* **Audio & Voice Clarity:** Studio-mastered voice narration normalized to **-14.2 LUFS** (`EBU R128`, `LRA 2.2 LU`) with background noise gating and vocal clarity EQ.
* **Topic Coverage:**
  * Power Query ETL connection & strict column type validation across 7 banking CSV datasets
  * Wireframe layout guides (`Page_Guides\`) & custom AI canvas backgrounds (`Backgrounds\`)
  * Conditional formatting rules on `Top Branches Achievement Scorecard` & interactive slicers
  * Complete 3-page walkthrough: `Deposit vs Target`, `Loan Portfolio`, and `Branch Performance`

---

## 📌 Executive Summary

The **HDFC Bank – Deposit, Loan Portfolio & Branch Performance Analytics Dashboard** is a three-page enterprise Business Intelligence platform developed in Microsoft Power BI. Covering **500 bank branches** across **5 geographic Zones** (*North, South, East, West, Central*), **100,000 customer accounts**, and **10 retail & commercial banking products** from **2023 to 2025 (`1,096` days)**, it unifies three operational domains into one conformed Star Schema:

* **Deposit Mobilization vs Budget (`₹17.77 bn` vs `₹493.21 bn` Target):** Tracks **`71,021`** realized deposit transactions across monthly trends, product mix, and branch achievement variance (**`3.60%`** overall target realization).
* **Credit & Loan Repayment Portfolio (`₹375.67 bn` Book | `₹3.83 bn` EMI):** Monitors **`150,000`** loan repayment logs across **`77,775`** active loan accounts with an average loan ticket size of **`₹48.30 L`** (`4.83M`).
* **Pan-India Branch & Channel Throughput (`500,000` Transactions | `₹125.09 bn` Volume):** Benchmarks omnichannel transaction velocity (*EMI, ATM, RTGS, NEFT, UPI, Withdrawal, Deposit*) at an average transaction size of **`₹2.50 L`** (`250.17K`).

Built by **Rudhiyansh Sandanshiv**, the report combines a custom HDFC brand theme ([`HDFC_Theme.json`](HDFC_Theme.json)), exact `1920×1080` visual layout blueprints, three custom high-resolution canvas backgrounds, Indian numbering formats, conditional scorecard icons, and smooth three-way page navigation buttons.

---

## 📸 Executive Dashboard Showcase

### 1. 💰 Page 1: `Deposit vs Target` *(Deposits, Targets & Achievement Variance)*
*Focus: Actual deposit realization against budgeted branch targets, seasonal monthly trajectory, product share, and branch-level scorecard.*
* **Global Slicers:** `Financial Year`, `Zone`, `Region`, `ProductName`
* **Executive KPI Strip:** `Total Deposit` (**`18bn`** / `₹17.77 bn`) · `Deposit Target` (**`493bn`** / `₹493.21 bn`) · `Achievement %` (**`3.60%`**) · `YoY Deposit Growth %` (**`49.85%`**)
* **Analytical Visuals:**
  * *Monthly Deposit Trend: Actual vs Target* (Line & Clustered Column Combo Chart across `DimDate[MonthName]`)
  * *Deposit Share by Product Category* (Donut Chart across all `10` banking products)
  * *Zone & Region Performance Ranking* (Clustered Bar Chart — led by **East `₹3.99 bn`** & **North `₹3.98 bn`**)
  * *Top Branches Achievement Scorecard* (`Zone → BranchName` Matrix with `Total Deposit`, `Deposit Target`, `Achievement %` conditional triangles/bars, and `Target Variance` formatted in Indian numbering `17,77,43,05,007`)

![Page 1: Deposit vs Target](screenshots/page1_deposit_vs_target.jpg)

---

### 2. 💳 Page 2: `Loan Portfolio` *(Credit Risk Audit & EMI Recovery)*
*Focus: Loan book exposure across retail loan categories, monthly EMI recovery trajectory, and regional credit concentration.*
* **Global Slicers:** `Year`, `Zone`, `Region`, `ProductName`
* **Executive KPI Strip:** `Total Loan Book (Outstanding)` (**`376bn`** / `₹375.67 bn`) · `Active Loan Accounts` (**`78K`** / `77,775`) · `Total EMI Collected` (**`4bn`** / `₹3.83 bn`) · `Avg Loan Ticket Size` (**`4.83M`** / `₹48.30 L`)
* **Analytical Visuals:**
  * *Monthly EMI Collection & Recovery Trajectory* (Area Chart across `DimDate[MonthName]`)
  * *Loan Exposure by Product Type* (Donut Chart across `Business Loan`, `Vehicle Loan`, `Education Loan`, `Home Loan`, `Personal Loan`)
  * *Zone-Wise Loan Exposure & EMI Recovery* (Clustered Bar Chart — led by **North `₹85.42 bn`** & **East `₹84.03 bn`**)
  * *Branch Loan Portfolio & Risk Scorecard* (`Zone → BranchName` drill-down Matrix displaying Outstanding, EMI Collected, Active Accounts, and Avg Ticket Size)

![Page 2: Loan Portfolio](screenshots/page2_loan_portfolio.jpg)

---

### 3. 🏢 Page 3: `Branch Performance` *(Branch Network Reach & Channel Velocity)*
*Focus: End-to-end transaction throughput across all 500 branches, digital vs branch payment channel mix, and composite branch scorecard.*
* **Global Slicers:** `Year`, `Zone`, `Region`, `TransactionType` (*ATM, Deposit, EMI, NEFT, RTGS, UPI, Withdrawal*)
* **Executive KPI Strip:** `Total Branch Network` (**`500`**) · `Total Transactions` (**`500K`** / `500,000`) · `Total Transaction Volume` (**`125bn`** / `₹125.09 bn`) · `Avg Transaction Size` (**`250.17K`** / `₹2.50 L`)
* **Analytical Visuals:**
  * *Monthly Transaction Volume & Velocity Trajectory* (Line & Clustered Column Combo Chart)
  * *Transaction Share by Type & Channel* (Donut Chart comparing all 7 `TransactionType` channels)
  * *Zone-Wise Transaction Volume & Efficiency* (Clustered Bar Chart — led by **North `₹28.22 bn / 112,856 tx`** & **East `₹27.96 bn / 111,789 tx`**)
  * *Branch Master Operations Scorecard* (`Zone → BranchName` Matrix unifying `Total Loan Ountstanding`, `Total Transaction Volume`, `Avg Transaction Ticket Size`, and `Total Deposit`)

![Page 3: Branch Performance](screenshots/page3_branch_performance.jpg)

---

### 4. 🖥️ Full Power BI Desktop Workspace & Schema View
Complete authoring environment showing the `Key Measures` folder alongside the 7 conformed fact and dimension tables (`BranchDepositTargets`, `DimAccount`, `DimBranch`, `DimDate`, `DimProduct`, `FactLoanRepayments`, `FactTransactions`), interactive report canvas, and custom Visualizations pane.

![Full Power BI Workspace](screenshots/page5_powerbi_workspace.jpg)

---

## 🎨 UI Design Architecture: Layout Guides & AI Canvas Backgrounds

Every dashboard page in `Bank Dashboard.pbix` is engineered on a pixel-accurate `1920×1080` canvas grid before any Power BI visual is placed, paired with a corporate HDFC palette defined in [`HDFC_Theme.json`](HDFC_Theme.json) (**HDFC Navy `#004C8F`**, **Crimson Red `#ED1C24`**, **Gold `#E0A100`**, **Success Green `#16A34A`**):

### Three-Way Page Navigation Architecture
```text
+---------------------------------------------------------------------------------------------------+
|                             HDFC BANK THREE-WAY EXECUTIVE NAVIGATION                              |
+---------------------------------------------------------------------------------------------------+
|                                                                                                   |
|   [ 1. Deposits vs Targets ]  ◄───────►  [ 2. Loan Portfolio ]  ◄───────►  [ 3. Branch Perf ]     |
|     (Top-Right Action Pills highlight active page in Crimson #ED1C24 across every view)           |
+---------------------------------------------------------------------------------------------------+
```

### Visual Layout Guide & Custom Canvas Background (`Page 1` Blueprint → Final Theme)
* **Pixel Layout Guide (`Page_Guides\`):** Defines exact `X, Y, W, H` coordinates for header navigation (`H: 36`), 4 slicers (`Y: 97, W: 328, H: 44`), 4 KPI callout cards (`Y: 192, W: 295, H: 52`), upper chart cards (`Y: 348, H: 310`), and lower bar + matrix zones (`Y: 745, H: 305`).
* **AI-Crafted Canvas Background (`Backgrounds\`):** Wraps each visual zone in soft elevated cards, crisp HDFC tricolor header bars, and subtle financial vector watermarks.

| Layout Blueprint (`Page_Guides\Page1_Deposit_vs_Target_Guide.png`) | Branded AI Background (`Backgrounds\HDFC_Page1_Background.png`) |
| :---: | :---: |
| ![Page 1 Layout Guide](Page_Guides/Page1_Deposit_vs_Target_Guide.png) | ![Page 1 Canvas Background](Backgrounds/HDFC_Page1_Background.png) |

---

## 🏗️ Banking Data Architecture & Star Schema

To isolate three distinct transactional and budgeting granularities (`FactTransactions`, `FactLoanRepayments`, `BranchDepositTargets`) without circular filter paths or many-to-many ambiguity, the model connects all facts through four conformed dimension tables (`DimBranch`, `DimProduct`, `DimDate`, `DimAccount`):

```mermaid
erDiagram
    DimBranch ||--o{ FactTransactions : "BranchID (1 to *)"
    DimBranch ||--o{ FactLoanRepayments : "BranchID (1 to *)"
    DimBranch ||--o{ BranchDepositTargets : "BranchID (1 to *)"
    DimBranch ||--o{ DimAccount : "BranchID (1 to *)"
    DimProduct ||--o{ FactTransactions : "ProductCode (1 to *)"
    DimProduct ||--o{ FactLoanRepayments : "ProductCode (1 to *)"
    DimProduct ||--o{ DimAccount : "ProductCode (1 to *)"
    DimDate ||--o{ FactTransactions : "DateKey (1 to *)"
    DimDate ||--o{ FactLoanRepayments : "DateKey (1 to *)"
    DimAccount ||--o{ FactTransactions : "AccountID (1 to *)"
    DimAccount ||--o{ FactLoanRepayments : "AccountID (1 to *)"

    DimBranch {
        string BranchID PK
        string BranchName
        string City
        string Zone
        string Region
    }

    DimProduct {
        string ProductCode PK
        string ProductName
    }

    DimDate {
        int DateKey PK
        date Date
        int Year
        int Quarter
        int Month
        string MonthName
    }

    DimAccount {
        string AccountID PK
        string BranchID FK
        string ProductCode FK
        string CustomerName
    }

    FactTransactions {
        string TransactionID PK
        int DateKey FK
        string AccountID FK
        string BranchID FK
        string ProductCode FK
        string TransactionType
        decimal Amount
    }

    FactLoanRepayments {
        string RepaymentID PK
        int DateKey FK
        string AccountID FK
        string BranchID FK
        string ProductCode FK
        decimal EMIAmount
        decimal OutstandingBalance
    }

    BranchDepositTargets {
        string BranchID FK
        int Year
        int Month
        decimal DepositTarget
    }
```

### Dataset Grain & Coverage (`Dataset\`)
| Table | Source File | Rows | Key Attributes & Scope |
|---|---|---:|---|
| **`FactTransactions`** | `FactTransactions.csv` | 500,000 | `TransactionID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `TransactionType` (7 channels), `Amount` |
| **`FactLoanRepayments`** | `FactLoanRepayments.csv` | 150,000 | `RepaymentID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `EMIAmount`, `OutstandingBalance` |
| **`BranchDepositTargets`** | `BranchDepositTargets.csv` | 18,000 | `BranchID`, `Year`, `Month`, `DepositTarget` (`500` branches × `36` months) |
| **`DimAccount`** | `DimAccount.csv` | 100,000 | `AccountID`, `BranchID`, `ProductCode`, `CustomerName` |
| **`DimBranch`** | `DimBranch.csv` | 500 | `BranchID`, `BranchName`, `City`, `Zone` (5 zones), `Region` |
| **`DimDate`** | `DimDate.csv` | 1,096 | `DateKey` (`YYYYMMDD`), `Date`, `Year`, `Quarter`, `Month`, `MonthName` (`2023-01-01` – `2025-12-31`) |
| **`DimProduct`** | `DimProduct.csv` | 10 | `ProductCode`, `ProductName` (Savings, Current, Fixed Deposit, Salary, Credit Card & 5 Loan products) |

---

## ⚙️ Power Query (M Engine) Engineering & Data Profiling

1. **Multi-CSV Ingestion & Header Promotion:** Loaded all 7 banking tables via Power Query Editor, promoting header rows cleanly (`Table.PromoteHeaders`) across both Dimension and Fact queries.
2. **Strict Schema & Type Enforcement (`Table.TransformColumnTypes`):** Standardized text identifiers (`TransactionID`, `RepaymentID`, `AccountID`, `BranchID`, `ProductCode`, `Zone`, `TransactionType`) as `type text` and numerical/key metrics (`DateKey`, `Year`, `Month`, `EMIAmount`, `OutstandingBalance`, `Amount`, `DepositTarget`) as `Int64.Type` / `type number`.
3. **100% Data Quality Verification:** Enabled **Column Quality**, **Column Distribution**, and **Column Profile** diagnostics across every query (`View → Data Preview`), confirming **100% Valid / 0% Error / 0% Empty** across all `668,000+` fact rows and `101,606` dimension rows before running **Home → Close & Apply**.
4. **Dedicated Measures Container:** Created an empty disconnected **`Key Measures`** table to organize all 13 analytical DAX measures cleanly above the Star Schema tables.

![Power Query Data Profiling & ETL](screenshots/page4_power_query_etl.jpg)

---

## 🧮 DAX Measures & Financial Calculations (`Key Measures`)

All 13 KPI and analytical calculations live inside the `Key Measures` container:

| Measure Name | Calculation Logic | Audited Result |
|---|---|---:|
| **`Total Deposit`** | `CALCULATE(SUM('FactTransactions'[Amount]), 'FactTransactions'[TransactionType] = "Deposit")` | **₹17.77 bn** (`71,021` tx) |
| **`Deposit Target`** | `SUM('BranchDepositTargets'[DepositTarget])` | **₹493.21 bn** |
| **`Achievement %`** | `DIVIDE([Total Deposit], [Deposit Target], 0)` | **3.60%** |
| **`Target Variance`** | `[Total Deposit] - [Deposit Target]` | **-₹475.44 bn** |
| **`YoY Deposit Growth %`** | Year-over-Year Period Deposit Variance `%` (`CALCULATE` time comparison) | **49.85%** *(Dashboard Card)* |
| **`Total Loan Ountstanding`** | `SUM('FactLoanRepayments'[OutstandingBalance])` | **₹375.67 bn** *(Cumulative Logs)* |
| **`Active Loan Accounts`** | `DISTINCTCOUNT('FactLoanRepayments'[AccountID])` | **77,775** (`78K`) |
| **`Total EMI Collected`** | `SUM('FactLoanRepayments'[EMIAmount])` | **₹3.83 bn** (`4bn`) |
| **`Average Loan Ticket Size`** | `DIVIDE([Total Loan Ountstanding], [Active Loan Accounts], 0)` | **₹48.30 L** (`4.83M`) |
| **`Total Branch`** | `DISTINCTCOUNT('DimBranch'[BranchID])` | **500** |
| **`Total Transactions`** | `COUNTROWS('FactTransactions')` / `DISTINCTCOUNT('FactTransactions'[TransactionID])` | **500,000** (`500K`) |
| **`Total Transaction Volume`** | `SUM('FactTransactions'[Amount])` | **₹125.09 bn** (`125bn`) |
| **`Avg Transaction Ticket Size`** | `DIVIDE([Total Transaction Volume], [Total Transactions], 0)` | **₹2.50 L** (`250.17K`) |

---

## 🎯 Interactivity & Governance Checklist

* ✅ **Three-Way Page Navigation:** Custom rounded top-right navigation buttons (`Deposits vs Targets`, `Loan Portfolio`, `Branch Performance`) synced visually with active crimson pill styling.
* ✅ **Multi-Dimensional Slicers:** 4 clean top-bar dropdown slicers per page (`Year`/`Financial Year`, `Zone`, `Region`, plus `ProductName` or `TransactionType`).
* ✅ **Hierarchical Matrix Drill-Down:** Interactive `Zone → BranchName` expand/collapse hierarchy across all 3 scorecards (`5` Zones drilling down into `500` individual HDFC branches).
* ✅ **Conditional Formatting Alerts:** Configured color-gradient & icon rules on `Achievement %` and `Target Variance` inside `Top Branches Achievement Scorecard` (Red triangles / Amber bars highlighting lagging branches immediately).
* ✅ **Indian Currency & Comma Formatting:** Custom number display (`17,77,43,05,007`, `3,75,66,79,03,140`, `₹ / bn / M / K / L`) aligned with Indian banking reporting conventions.

---

## 💡 Strategic Banking Insights & Executive Recommendations

```text
====================================================================================================
1. DEPOSIT TARGET REALIZATION GAP (3.60% OVERALL ACHIEVEMENT):
   Actual realized deposits stand at ₹17.77 bn against ₹493.21 bn in cumulative branch targets
   (-₹475.44 bn variance). East (₹3.99 bn) and North (₹3.98 bn) lead national deposit mobilization,
   while West (₹3.00 bn) trails by nearly ₹1 bn vs top zones.
   Recommendation: Recalibrate FY branch target quotas by historical zone velocity and prioritize
   high-value Salary & Fixed Deposit acquisition drives in West and Central branches.

2. REGIONAL CREDIT EXPOSURE & EMI RECOVERY (₹375.67 bn BOOK | 77,775 ACCOUNTS):
   North (₹85.42 bn across 28,822 accounts) and East (₹84.03 bn across 28,490 accounts) hold
   over 45% of loan exposure, while all 5 retail loan products (Business, Vehicle, Education, Home,
   Personal) maintain evenly diversified ~₹75 bn portfolio weights.
   Recommendation: Strengthen automated EMI reminder workflows in high-ticket zones to protect
   quarterly recovery consistency (notably addressing the February seasonal dip seen on Page 2).

3. OMNICHANNEL TRANSACTION BALANCING (500,000 TX | ₹125.09 bn VOLUME):
   Transaction throughput averages ₹2.50 L per transaction across near-uniform channel shares:
   EMI (₹18.04 bn), ATM (₹17.95 bn), RTGS (₹17.91 bn), NEFT (₹17.85 bn), UPI (₹17.79 bn),
   Withdrawal (₹17.77 bn), and Deposit (₹17.77 bn).
   Recommendation: Migrate recurring ATM cash deposits/withdrawals toward UPI & Digital RTGS rails
   to lower branch servicing cost across the 500-branch network.
====================================================================================================
```

---

## 📁 Project Directory Structure

```text
C:\Power BI Projects\Project 3\
├── Bank Dashboard.pbix                     # Master Power BI Report (3 Complete Pages)
├── Bank_Dashboard_Presentation.mp4         # Edited & Studio-Mastered Walkthrough Video (8.1 MB)
├── README.md                               # Comprehensive Portfolio Documentation & Media Showcase
├── HDFC_Theme.json                         # Custom HDFC Theme Palette JSON (#004C8F & #ED1C24)
├── Backgrounds\                            # Custom AI-Crafted Canvas Backgrounds used in PBIX
│   ├── HDFC_Page1_Background.png
│   ├── HDFC_Page2_Background.png
│   └── HDFC_Page3_Background.png
├── Page_Guides\                            # Pixel Layout Blueprints (X, Y, W, H coordinates)
│   ├── Page1_Deposit_vs_Target_Guide.png
│   ├── Page2_Loan_Portfolio_Guide.png
│   └── Page3_Branch_Performance_Guide.png
├── screenshots\                            # Live Dashboard, Workspace & Power Query Screenshots
│   ├── page1_deposit_vs_target.jpg         # Page 1 Live Canvas Screenshot
│   ├── page2_loan_portfolio.jpg            # Page 2 Live Canvas Screenshot
│   ├── page3_branch_performance.jpg        # Page 3 Live Canvas Screenshot
│   ├── page4_power_query_etl.jpg           # Power Query Data Profiling (100% Valid / 0% Empty)
│   └── page5_powerbi_workspace.jpg         # Full Power BI Desktop Workspace & Schema View
└── Dataset\                                # Raw Banking Fact & Dimension CSVs
    ├── BranchDepositTargets.csv            # 18,000 Monthly Branch Deposit Target Rows
    ├── DimAccount.csv                      # 100,000 Customer Account Dimension Rows
    ├── DimBranch.csv                       # 500 HDFC Branch Dimension Rows
    ├── DimDate.csv                         # 1,096 Calendar Dimension Rows (2023–2025)
    ├── DimProduct.csv                      # 10 Banking Product Category Rows
    ├── FactLoanRepayments.csv              # 150,000 Loan EMI Repayment Fact Rows
    └── FactTransactions.csv                # 500,000 Multi-Channel Transaction Fact Rows
```

---

## 👨‍💻 Author & Project Credits

* **Author:** **Rudhiyansh Sandanshiv**
* **Institute:** Red & White Skill Education
* **Tools & Stack:** Microsoft Power BI Desktop, Power Query (M), DAX, Banking Star Schema Modeling, Custom JSON Report Theming, FFmpeg Video & Audio Mastering
