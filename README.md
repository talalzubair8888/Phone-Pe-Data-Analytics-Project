# PhonePe-Data-Analytics-Project
This project details the development and analysis of an interactive 5-page Power BI dashboard focusing on PhonePe digital transactions, failed payment monitoring, and multi-service performance across **Insurance**, **Loans**, **Money Transfers**, and **Recharge & Bills**. The dataset, covering January 1, 2024 to December 30, 2024 (**300K total transactions** totaling **3,333M** in transaction volume), was cleaned, modeled, and aggregated in Power BI to track key performance indicators such as total transaction amount, payment success rates, monthly volume trends, and failure root causes. The dashboard provides product managers, payment operations leads, and financial analysts with actionable insights to minimize payment failures and optimize high-performing digital financial services.

Insights and recommendations are provided on the following key areas:

* Category 1: Overall Platform Transaction Volume & Failure Analysis
* Category 2: Insurance Payments Performance
* Category 3: Loans & Credit Services Performance
* Category 4: Money Transfers & P2P Channel Adoption
* Category 5: Recharge & Utility Bills Performance

The dataset (`Data/Processed/Phonepe-Final-Dataset.xlsx`) was transformed using Power Query and DAX measures before being visualized in Power BI, featuring a custom PhonePe purple theme, interactive date-range slicers, and seamless page-navigation buttons across all five views.

## Dataset Description
The data model centers on the cleaned PhonePe transaction workbook (`Data/Processed/Phonepe-Final-Dataset.xlsx`), capturing user attributes, transaction statuses, failure reasons, and sub-category breakdowns across four core financial services.

### Tables & Fields
* **User Details:** `User_ID`, `Name`, `Age`, and `Join_Date` for tracking customer engagement across services.
* **Transaction Records:** `Transaction_ID`, `Date`, `Amount`, `Service_Type` (`Loans`, `Insurance`, `Money_Transfer`, `Recharge_Bills`), `Payment_Status` (`Successful`, `Failed`), and `Failed_Reason` (`Server error`, `Wrong PIN`, `Insufficient amount`, `Wrong info`, `Bank Denied`).
* **Service Sub-Categories:** Granular breakdowns for **Insurance** (`Bike`, `Car`, `Term Life`, `Health`), **Loans** (`Gold Loan`, `Auto Loan`, `Mutual Funds`, `Credit Score`), **Money Transfer** (`To UPI ID`, `To Self Account`, `To QR Code`, `To Mobile Number`), and **Recharge & Bills** (`Electricity`, `DTH`, `Mobile`, `Cable TV`).

### Calculated Measures
* **Total Transactions:** Count of all payment attempts (`300K` transactions between January 1, 2024 and December 30, 2024).
* **Total Amount:** Cumulative transaction value (`3,333M` across all services).
* **Successful vs. Failed Transactions:** Count and percentage split of completed payments (`288K` / `96.0%`) versus failed attempts (`12K` / `4.0%`).
* **Monthly & Sub-Category Amount:** Dynamic DAX aggregations tracking `Date VS Amount` trends and service-level contribution across interactive date slicers.

![PhonePe Home Overview](visuals/01_home_overview.png)

## Executive Summary

### Overview of Findings
Between January 1, 2024 and December 30, 2024, PhonePe processed **300K transactions** worth **3,333M** in total volume, maintaining a strong **96.0% overall payment success rate** (`288K` successful vs. `12K` failed transactions).

* **Loans Dominate Platform Volume:** **Loans** generated the largest service volume on the overview comparison (**102M**, and **2,532.51M** total across loan & credit sub-products), far outpacing **Insurance** (**512.92M** total), **Money Transfer** (**378M** total across **150K** transactions), and **Recharge & Bills** (**50.69M** total across **50K** transactions).
* **Consistent ~96% Success Rate Across Services:** Payment success rates remained highly consistent across individual verticals: **Recharge & Bills (96.16%)**, **Money Transfer (95.98%)**, **Loans (95.95%)**, and **Insurance (95.75%)**.
* **Technical & User-Input Errors Drive Failures:** Across all **12K failed transactions**, **Server error (33.76% / 4.05K)**, **Wrong PIN (27.61% / 3.32K)**, and **Insufficient amount (27.52% / 3.3K)** accounted for nearly **89%** of all payment failures, followed by **Wrong info (5.83% / 0.7K)** and **Bank Denied (5.29% / 0.64K)**.
* **Seasonal Peaks in March, July, and October:** Overall monthly transaction value peaked in **July (13.70M)** and **March (13.05M)**, with secondary surges in **October** across Insurance and Money Transfers.

### Insights Deep Dive

**Category 1: Overall Platform Transaction Volume & Failure Analysis**
* **High Transaction Reliability:** Out of **300K total transactions**, **288K (96.0%)** succeeded while **12K (4.0%)** failed, demonstrating strong platform throughput across all four service lines.
* **Primary Failure Bottlenecks:** Server errors (`4.05K`), incorrect PIN entries (`3.32K`), and insufficient account balances (`3.30K`) represent the top three actionable friction points on the checkout funnel.

**Category 2: Insurance Payments Performance**
* **Balanced Policy Adoption (`512.92M` Total Amount):** Transaction volume was evenly distributed across **Bike** (**128.10M** / **5.9M** slice), **Car** (**129.35M** / **5.7M**), **Term Life** (**128.86M** / **5.5M**), and **Health Insurance** (**126.61M** / **5.1M**).
* **Payment & Failure Split:** Insurance recorded a **95.75% success rate** (`47.88K` successful vs. `2.12K` failed), with failures split nearly evenly among **Wrong PIN (33.76% / 717)**, **Server error (33.66% / 715)**, and **Insufficient amount (32.58% / 692)**, peaking in **October (2.12M)** and **March (2.02M)**.

![Insurance Dashboard](visuals/02_insurance.png)

**Category 3: Loans & Credit Services Performance**
* **High-Ticket Financial Volume (`2,532.51M` Total Amount):** **Auto Loan (643.64M)**, **Mutual Funds (634.21M)**, **Gold Loan (632.41M)**, and **Credit Score (622.24M)** each drove massive transaction volume, peaking sharply in **July (10.26M)**, **October (9.62M)**, and **March (9.42M)**.
* **Failure Drivers:** Loans achieved a **95.95% success rate** (`47.97K` successful vs. `2.03K` failed), with failures driven by **Wrong info (34.53% / 700)**, **Server error (34.14% / 692)**, and **Bank Denied (31.33% / 635)**.

![Loans Dashboard](visuals/03_loans.png)

**Category 4: Money Transfers & P2P Channel Adoption**
* **Uniform Channel Usage (`378M` Total Amount across `150K` Transactions):** Transfers were split almost equally across **To UPI ID (95M)**, **To Self Account (94M)**, **To QR Code (94M)**, and **To Mobile Number (94M)**, peaking in **March (1,393K)** and **October (1,368K)**.
* **Failure Drivers:** Money Transfers recorded a **95.98% success rate** (`143.96K` successful vs. `6.04K` failed), led by **Insufficient amount (34.44% / 2.08K)**, **Server error (33.15% / 2.00K)**, and **Wrong PIN (32.42% / 1.96K)**.

![Money Transfer Dashboard](visuals/04_money_transfer.png)

**Category 5: Recharge & Utility Bills Performance**
* **Essential Utility Stability (`50.69M` Total Amount across `50K` Transactions):** **Electricity (12.82M)**, **DTH (12.64M)**, **Mobile (12.63M)**, and **Cable TV (12.61M)** showed steady recurring volume with a strong **July surge (198K)**.
* **Highest Service Success Rate:** Recharge & Bills led all verticals with a **96.16% success rate** (`48.08K` successful vs. `1.92K` failed), with failures split across **Server error (34.41% / 661)**, **Wrong PIN (33.42% / 642)**, and **Insufficient amount (32.17% / 618)**.

![Recharge and Bills Dashboard](visuals/05_recharge_bills.png)

### Recommendations

Based on these insights, the following recommendations are put forth:

* **Payment Gateway Resilience & Auto-Retry Logic:** Prioritize server infrastructure scaling during peak months (**March**, **July**, and **October**) and implement instant background retry prompts to recover the **4.05K (33.76%)** transactions lost to **Server errors**.
* **In-App PIN Recovery & Balance Pre-Checks:** Introduce one-tap UPI PIN reset prompts after a first failed attempt and display low-balance warnings before checkout to reduce **Wrong PIN (27.61%)** and **Insufficient amount (27.52%)** failures—especially on **Money Transfers**.
* **Automated Form Validation for Loan & Credit Applications:** Add real-time KYC/account number validation on the **Loans** workflow to eliminate the **34.53% (700)** failures caused by **Wrong info** and **31.33% (635)** caused by **Bank Denied** errors.
* **Seasonal Cross-Sell Campaigns:** Leverage peak transaction windows in **July** and **October** to cross-promote high-margin **Insurance** (`Bike`, `Car`, `Term Life`, `Health`) and **Loan** products to active **Money Transfer** (`150K` txns) and **Recharge & Bills** (`50K` txns) users.

### Assumptions

* Data completeness and accuracy from the cleaned dataset (`Data/Processed/Phonepe-Final-Dataset.xlsx`) are assumed post-preprocessing.
* All Key Performance Indicators (KPIs) and DAX measures reflect the **January 1, 2024 – December 30, 2024** reporting window selected in the dashboard slicer without external imputation.
* Failure reason percentages on individual service tabs reflect the share of failed transactions within each specific vertical rather than total platform transactions.
