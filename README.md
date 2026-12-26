[README.md](https://github.com/user-attachments/files/36868385/README.3.md)
# Purchase Bill vs Vendor Invoice Reconciliation: MIS Report (Excel)

An Excel MIS dashboard that matches purchase bills against vendor invoices, flags discrepancies, and summarises billing and payment status for management.

> **Note:** All data in this project is **synthetic**, created for portfolio purposes to simulate the reconciliation workflow of a handicraft accessories business (clutches, bags and jewelry). It is not real company data.

---

## Dashboard

![Dashboard Preview](Dashboard.png)



---

## Quick Summary

![Summary Preview](Summary.png)



---

## Business Problem

Finance and operations teams need to know:

1. Do our **purchase bills match the vendor invoices**?
2. Where are the **discrepancies** (missing invoices, wrong amounts, invoices without bills), and how much money is involved?
3. How much is **paid, partially paid and pending**, by department, vendor and month?

This project was built around the responsibilities of an MIS role: daily, weekly and monthly reporting, bill and invoice matching, data verification, cleaning and reconciliation.

---

## Data

| Table | Description |
|---|---|
| `Purchase_Bills` | 142 bills after cleaning (bill number, date, vendor, item, quantity, unit price, amount, GST, department, payment status) |
| `Vendor_Invoices` | 136 vendor invoices linked to bills by Bill_No |
| `Vendor_Master` | 20 vendors with city, GSTIN and category |

Period: April to November 2026. Raw data is in the `data_raw/` folder.

---

## What I Did

**1. Data cleaning**
- Found and removed **8 duplicate bill entries** (same Bill_No repeated)
- Filled **missing unit prices** using Bill_Amount ÷ Quantity
- Cleaned extra spaces and standardised vendor names using Vendor_ID
- Fixed inconsistent date formats

**2. Reconciliation**
Each bill was classified using lookups and counts:
- **Matched:** invoice exists and the amount agrees
- **Amount Mismatch:** invoice exists but the amount differs
- **Missing Invoice:** bill has no invoice
- **Orphan Invoice:** invoice has no matching bill

**3. Reporting**
Built a one-page dashboard (KPI cards, pivot charts and slicers) and a Quick Summary sheet.

---

## Key Findings

| Metric | Value |
|---|---|
| Total billed | ₹23,19,044 (142 bills) |
| Total invoiced | ₹22,50,824 (136 invoices) |
| **Match rate** | **84.5%** (120 of 142 bills) |
| Missing invoices | 12 bills, ₹1,94,235 |
| Amount mismatches | 10 bills, ₹22,901 difference |
| Orphan invoices | 6 invoices, ₹1,13,901 |
| Payment status | 89 paid, 33 partially paid, 20 pending |
| Pending payments | ₹3,52,832 |

- About **₹1.94 lakh of billed value has no invoice** against it and needs follow-up.
- **₹1.14 lakh of invoices have no matching bill**, which should be verified before payment.
- Total billed is **₹68,220 higher** than total invoiced.
- Billing peaks in **October**.

### Suggestions
- Follow up on the 12 bills without invoices and the 6 invoices without bills.
- Resolve the 10 amount mismatches with the vendors.
- Run a **monthly vendor-wise reconciliation** before payments are released.
- Review the vendors with the highest bill volumes for repeated discrepancies.

---

## Tools & Skills

Microsoft Excel, Pivot Tables and Slicers, XLOOKUP, COUNTIF and COUNTIFS, SUMIFS, IF and IFERROR, TRIM, data cleaning, reconciliation, dashboard design.

---

## Files

```
├── data_raw/                            # Raw synthetic data
├── MIS_Reconciliation_Dashboard.xlsx    # Excel workbook with the full dashboard
├── MIS_Reconciliation_Project.pdf       # Pdf with project summary
├── Dashboard.png
├── Summary.png
└── README.md
```

Download the workbook and open it in Excel to explore the slicers and pivot charts.

---

## Author

**Aryan A.**
Aspiring Data Analyst | Excel, SQL, Python, Power BI

[LinkedIn](https://www.linkedin.com/in/aryan-a-data-analyst) | [GitHub](https://github.com/aryan-a-89-eng)
