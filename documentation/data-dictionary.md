# Financial Dataset - Data Dictionary

## Dataset Overview

Source: FinanceDataset_W2026.xlsx

The academic financial dataset contains five related
worksheets supporting transaction analysis, customer
segmentation and financial scenario modeling.

## 1. Transactions

Total records: 500

| Column | Description |
|---|---|
| TransactionID | Transaction identifier |
| AccountID | Associated account identifier |
| TransactionType | Type of financial transaction |
| Amount | Transaction amount |
| TransactionDate | Date of transaction |
| MerchantID | Associated merchant identifier |
| Channel | Transaction delivery channel |

Channel categories:
- ATM
- Branch
- Mobile
- Online

## 2. Accounts

Total records: 99

| Column | Description |
|---|---|
| AccountID | Account identifier |
| CustomerID | Associated customer identifier |
| AccountType | Type of financial account |
| OpenDate | Account opening date |
| Status | Account status |

## 3. Merchants

Total records: 49

| Column | Description |
|---|---|
| MerchantID | Merchant identifier |
| MerchantName | Merchant name |
| Category | Merchant business category |

## 4. Calendar

Total records: 366

| Column | Description |
|---|---|
| Date | Calendar date |
| Year | Calendar year |
| Quarter | Calendar quarter |
| Month | Calendar month |
| Day | Day value |

## 5. CustomerDemographics

Total records: 99

| Column | Description |
|---|---|
| CustomerID | Customer identifier |
| Age | Customer age |
| AnnualIncome | Annual customer income |
| Region | Customer geographical region |

## Conceptual Data Relationships

- Transactions.AccountID -> Accounts.AccountID
- Accounts.CustomerID -> CustomerDemographics.CustomerID
- Transactions.MerchantID -> Merchants.MerchantID
- Transactions.TransactionDate -> Calendar.Date

These relationships describe the conceptual data model.
Join cardinality and relationship settings require further
validation.

## Data Availability

The dataset was supplied for academic purposes.

The original Excel workbook and embedded Tableau data
are excluded from public distribution pending approval.





