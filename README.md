# HDFC Bank – Performance & Portfolio Portal

## 1. Project Overview
This Power BI project tracks deposits against targets, the loan portfolio and branch performance. It has one Home page and three dashboards.

## 2. Project Objectives
1. Compare actual deposits with targets.
2. Measure year-on-year deposit growth.
3. Analyse the loan book, loan status, EMI collection and NPA.
4. Compare branches by deposits, transactions and loans.
5. Let users filter by time, location, branch and product.


## ▶ Demo Video

<a href="https://drive.google.com/file/d/1LDilmkqKFndMyLSQtDTTRMTtQNkHaCi2/view?usp=sharing" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/▶-Watch%20Demo%20Video-181717?style=for-the-badge&logo=github&logoColor=white" alt="Watch Demo Video" />
</a>

## 3. Tools Used
| Tool | Use |
|---|---|
| Excel / CSV | Source data |
| Power Query | Cleaning and transformation |
| Power BI Desktop | Data model and visuals |
| DAX | KPIs and dynamic notes |

## 4. Step-by-Step Development

### Step 1: Collect Data
**Objective:** Gather branch, deposit, target, loan, transaction and date data.

### Step 2: Clean Data
**Objective:** Make the data reliable. In Power Query, remove duplicates, handle blanks, set data types and check that every branch has a unique Branch ID.

### Step 3: Build the Data Model
**Objective:** Connect the tables so filters work correctly. Link fact tables (Deposits, Targets, Loans, Transactions) to dimension tables (Date, Branch, Product).

### Step 4: Create DAX Measures
**Objective:** Calculate KPIs that respond to filters. Change table and column names to match your dataset.

```dax
Total Deposits = SUM(Deposits[Amount])
Deposit Target = SUM(Targets[Target_Amount])
Target Achievement % = DIVIDE([Total Deposits], [Deposit Target])

YoY Deposit Growth % =
VAR PreviousYear =
    CALCULATE([Total Deposits], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN DIVIDE([Total Deposits] - PreviousYear, PreviousYear)

Total Loan Book = SUM(Loans[Loan_Amount])
NPA % =
DIVIDE(
    CALCULATE([Total Loan Book], Loans[Status] = "NPA"),
    [Total Loan Book]
)

Total Transactions = COUNTROWS(Transactions)
Avg Transaction Value = AVERAGE(Transactions[Amount])
```

`SAMEPERIODLASTYEAR` needs a complete Date table marked as a date table. For an April–March year, build the Financial Year and Quarter columns in that table.

### Step 5: Design the Home Page
**Objective:** Give one starting point for all reports. Add the logo, title and three cards. Set each **View Dashboard** button to Page Navigation.

<img width="1322" height="742" alt="Screenshot 2026-12-24 105202" src="https://github.com/user-attachments/assets/56b6ef01-3e05-4af7-9b5c-085ed3fab173" /> <br> <br>

**Note:** Ctrl+click tests a button in Power BI Desktop; a single click works in the published report.

### Step 6: Deposits vs Target Dashboard
**Objective:** See whether deposits are meeting targets, and where.

1. Add slicers: Financial Year, Quarter, Month, Zone, Region, Branch, Product Type.
2. Add KPI cards: Total Deposits, Target, Achievement %, YoY Growth %.
3. Add a map, product donut, trend line, branch column chart and detail table.

<img width="1331" height="752" alt="Screenshot 2026-12-24 105304" src="https://github.com/user-attachments/assets/e6836ee0-3d71-4151-903f-1967849fc973" /> <br> <br>

**Screenshot reading (FY 2024-25):** Target Achievement is 75.96% and YoY Growth is 49.86%. The table and donut show deposits of about ₹12,509 Cr.

**Dynamic note:**
```dax
Deposit Note =
VAR A = [Target Achievement %]
RETURN
IF(
    ISBLANK(A), "No data for this selection",
    "Target achievement is " & FORMAT(A, "0.00%") &
    IF(A >= 1, ". Target met.", ". Below target.")
)
```

### Step 7: Loan Portfolio Dashboard
**Objective:** Understand the size, mix and risk of the loan book.

1. Add KPI cards: Total Loan Book, Active Loans, EMI Collection, NPA %.
2. Add a treemap and bar chart by product.
3. Add a loan status donut, map and branch table.

<img width="1327" height="740" alt="Screenshot 2026-12-24 105318" src="https://github.com/user-attachments/assets/2f6a6d74-51bb-4cf6-a738-92e9754579cd" /> <br> <br>


**Screenshot reading (FY 2023-24):** Loan book is ₹37,567 Cr, active loans 77,775 and EMI collection ₹383 Cr. Business Loan (7.8) and Personal Loan (7.6) lead the product chart.

**Dynamic note:**
```dax
Loan Note =
"Loan book: ₹" & FORMAT([Total Loan Book] / 10000000, "#,##0") &
" Cr | NPA: " & FORMAT([NPA %], "0.00%")
```
This assumes loan amounts are stored in rupees.

### Step 8: Branch Performance Dashboard
**Objective:** Compare branches and study transaction behaviour.

1. Add KPI cards: Total Branches, Transactions, Average Value, Best Branch.
2. Add a map, transaction type donut, trend and branch comparison.
3. Add a Region → Zone → Branch hierarchy chart and detail table.

<img width="1326" height="722" alt="Screenshot 2026-12-24 105708" src="https://github.com/user-attachments/assets/f5ede96b-88fd-4b0e-9a66-80bf997f767a" />


**Screenshot reading (FY 2025-26):** There are 500 branches and the average transaction value is ₹2,50,994. North has the longest revenue bar.

**Dynamic note:**
```dax
Best Branch Note =
VAR TopBranch =
    TOPN(1, VALUES(Branch[Branch_Name]), [Target Achievement %], DESC)
RETURN
"Best branch: " & CONCATENATEX(TopBranch, Branch[Branch_Name], ", ")
```

To show any note, place its measure in a Card visual.

### Step 9: Add Interactivity
**Objective:** Make exploration easy. Sync common slicers, set visual interactions, enable drill-down and link **Clear all slicers** to a bookmark or the built-in button.

### Step 10: Test and Publish
**Objective:** Confirm totals against the source data, test every filter and button, then publish to Power BI Service.

## 5. Checks Before Publishing
| Screenshot shows | What to check |
|---|---|
| Total Deposits ₹1,777 Cr, but table total is about ₹12,509 Cr | Card measure and its filters |
| Target ₹1,64,66,72,89,652 Cr | The value appears to be in rupees; it equals about ₹16,467 Cr |
| Loan and Credit Card items under deposit product types | Product table relationship |
| NPA 99%, while the status donut shows NPA as about a quarter | NPA % formula |
| Product loan values add to 32.1, card shows ₹37,567 Cr | Units and measures |
| Outstanding Amount equals Total Loan Book | Outstanding should reflect repayments |
| Best branch is “Mumbai” with achievement 0.03 | Use branch name and verify the percentage |
| Branch ID BR0001 repeats across branches | Branch key |
| FY 2025-26 selected, trend shows August 2024 | Date relationship and slicer interaction |
| Percentages in tables appear as 0.76, 0.50 | Format as percentage |
| Loan map title mentions deposits | Rename to loan distribution |
| “Performancing”, “Oustanding” | Correct to “Performing”, “Outstanding” |

## 6. Future Enhancements
- Monthly target alerts
- NPA trend and ageing analysis
- Deposit forecasting
- Row-level security by region
- Scheduled data refresh

## 7. Conclusion
The portal brings deposits, loans and branch activity into one place. Resolve the checks in section 5 before using the figures for decisions.

*This is a portfolio/analytics project document; it is not an official HDFC Bank publication.*
