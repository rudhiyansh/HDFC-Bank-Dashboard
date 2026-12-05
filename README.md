# 🏦 HDFC Bank – Deposit, Loan Portfolio & Branch Performance Analytics
### Enterprise Multi-Page Power BI Banking Intelligence Solution

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Financial_KPIs_%26_YoY-0078D4?logo=microsoft)](https://learn.microsoft.com/en-us/dax/)
[![Schema](https://img.shields.io/badge/Data_Model-Banking_Star_Schema-7C3AED)](#%EF%B8%8F-banking-data-architecture--star-schema)
[![Author](https://img.shields.io/badge/Author-Rudhiyansh_Sandanshiv-blue)](#)
[![Institute](https://img.shields.io/badge/Institute-Red_%26_White_Skill_Education-darkred)](#)

---

## 🎥 Project Explanation Video (Google Drive)

> 💡 **Note:** Click the link below to watch the walkthrough covering the multi-fact Star Schema, Deposit vs Target tracking, Loan Repayment analytics, and Branch transaction diagnostics.

* 🔗 **Google Drive Video Link:** **[▶️ Click Here to Watch Project Explanation Video on Google Drive](https://drive.google.com/file/d/YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE/view?usp=sharing)**  
  *(Replace `YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE` with your uploaded Google Drive shareable link — set sharing permission to **Anyone with the link -> Viewer**)*

---

## 📌 Executive Summary

The **HDFC Bank Performance Analytics Dashboard** is a three-page Business Intelligence reporting system built in Microsoft Power BI. Covering **500 bank branches** across **5 Zones** (*North, South, East, West, Central*), **100,000 customer accounts**, and **10 banking products** over **2023–2025 (`1,096` days)**, it unifies:

* **500,000 Account Transactions** (`₹125.09B` total transaction volume, including `₹17.77B` across `71,021` Deposit transactions)
* **150,000 Loan Repayments** (`₹3.83B` total EMI collected across retail & business loan products)
* **18,000 Monthly Branch Deposit Targets** (`BranchDepositTargets`) for target-achievement monitoring

Built by **Rudhiyansh Sandanshiv**, the solution integrates custom page backgrounds (`HDFC_Theme.json` + custom `Page 1–3` canvases) and smooth **Page Navigation** buttons across all three analytical views.

---

## 🖥️ Report Pages & Visual Breakdown

### 1. 💰 Page 1: `Deposit vs Target`
* **Slicers:** `Financial Year`, `Zone`, `ProductName`, `Region`
* **KPI Cards:** `Total Deposit`, `Deposit Target`, `Achievement %`, `YoY Deposit Growth %`
* **Visuals Included:**
  * *Monthly Deposit vs Target Trend* (Line & Clustered Column Combo Chart)
  * *Deposit by Zone* (Clustered Bar Chart)
  * *Product Mix* (Donut Chart across `Savings`, `Current`, `Salary`, `Fixed Deposit`, etc.)
  * *Zone & Branch Target Achievement Matrix* (Pivot Table with `Total Deposit`, `Deposit Target`, `Achievement %`, and `Target Variance`)

### 2. 💳 Page 2: `Loan Portfolio`
* **Slicers:** `Year`, `Zone`, `Region`, `ProductName`
* **KPI Cards:** `Total Loan Ountstanding`, `Active Loan Accounts`, `Total EMI Collected`, `Average Loan Ticket Size`
* **Visuals Included:**
  * *Monthly EMI Collection Trend* (Area Chart across `DimDate[MonthName]`)
  * *Loan Portfolio by Product* (Donut Chart across `Home Loan`, `Personal Loan`, `Vehicle Loan`, `Education Loan`, `Business Loan`, `Credit Card`)
  * *Zone-Level Loan Outstanding vs EMI* (Clustered Bar Chart)
  * *Zone & Branch Loan Summary Matrix* (Pivot Table)

### 3. 🏢 Page 3: `Branch Performance`
* **Slicers:** `Year`, `Zone`, `Region`, `TransactionType` (*ATM, Deposit, EMI, NEFT, RTGS, UPI, Withdrawal*)
* **KPI Cards:** `Total Branch`, `Total Transactions`, `Total Transaction Volume`, `Avg Transaction Ticket Size`
* **Visuals Included:**
  * *Monthly Transaction Volume & Count* (Line & Clustered Column Combo Chart)
  * *Transaction Channel Split* (Donut Chart by `TransactionType`)
  * *Transaction Volume & Count by Zone* (Clustered Bar Chart)
  * *Zone & Branch Overall Performance Matrix* (Pivot Table combining Loan Outstanding, Transaction Volume, Avg Ticket Size, and Total Deposit)

---

## 🏗️ Banking Data Architecture & Star Schema

To avoid circular filtering across 3 separate fact tables (`FactTransactions`, `FactLoanRepayments`, `BranchDepositTargets`), conformed dimensions (`DimBranch`, `DimProduct`, `DimDate`, `DimAccount`) isolate grain cleanly:

```mermaid
erDiagram
    DimBranch ||--o{ FactTransactions : "BranchID"
    DimBranch ||--o{ FactLoanRepayments : "BranchID"
    DimBranch ||--o{ BranchDepositTargets : "BranchID"
    DimBranch ||--o{ DimAccount : "BranchID"
    DimProduct ||--o{ FactTransactions : "ProductCode"
    DimProduct ||--o{ FactLoanRepayments : "ProductCode"
    DimProduct ||--o{ DimAccount : "ProductCode"
    DimDate ||--o{ FactTransactions : "DateKey"
    DimDate ||--o{ FactLoanRepayments : "DateKey"
    DimAccount ||--o{ FactTransactions : "AccountID"
    DimAccount ||--o{ FactLoanRepayments : "AccountID"
```

### Dataset Inventory (`Dataset\`)
| Table | File | Rows | Key Attributes |
|---|---|---:|---|
| **`FactTransactions`** | `FactTransactions.csv` | 500,000 | `TransactionID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `TransactionType`, `Amount` |
| **`FactLoanRepayments`** | `FactLoanRepayments.csv` | 150,000 | `RepaymentID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `EMIAmount`, `OutstandingBalance` |
| **`BranchDepositTargets`** | `BranchDepositTargets.csv` | 18,000 | `BranchID`, `Year`, `Month`, `DepositTarget` |
| **`DimAccount`** | `DimAccount.csv` | 100,000 | `AccountID`, `BranchID`, `ProductCode`, `CustomerName` |
| **`DimBranch`** | `DimBranch.csv` | 500 | `BranchID`, `BranchName`, `City`, `Zone`, `Region` |
| **`DimDate`** | `DimDate.csv` | 1,096 | `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `MonthName` (`2023-01-01` – `2025-12-31`) |
| **`DimProduct`** | `DimProduct.csv` | 10 | `ProductCode`, `ProductName` (`SAV001`–`CC001`) |

---

## 📁 Project Directory Structure

```text
C:\Power BI Projects\Project 3\
├── Bank Dashboard.pbix                     # Master Power BI Report (3 Complete Pages)
├── README.md                               # Portfolio Documentation & Video Link
├── HDFC_Theme.json                         # Custom HDFC Theme Palette JSON
├── Backgrounds\                            # Exact Page Backgrounds used in PBIX
│   ├── HDFC_Page1_Background.png
│   ├── HDFC_Page2_Background.png
│   └── HDFC_Page3_Background.png
├── Page_Guides\                            # Visual Layout Guides (X, Y, W, H only)
│   ├── Page1_Deposit_vs_Target_Guide.png
│   ├── Page2_Loan_Portfolio_Guide.png
│   └── Page3_Branch_Performance_Guide.png
└── Dataset\                                # Raw Banking Fact & Dimension CSVs
    ├── FactTransactions.csv
    ├── FactLoanRepayments.csv
    ├── BranchDepositTargets.csv
    ├── DimAccount.csv
    ├── DimBranch.csv
    ├── DimDate.csv
    └── DimProduct.csv
```

---

## 👨‍💻 Author & Project Credits

* **Author:** **Rudhiyansh Sandanshiv**
* **Institute:** Red & White Skill Education
* **Tools & Stack:** Microsoft Power BI Desktop, Power Query, DAX, Banking Star Schema Modeling, JSON Theming
