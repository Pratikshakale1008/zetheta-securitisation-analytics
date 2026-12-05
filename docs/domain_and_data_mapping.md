# Domain & Data Mapping Summary — ZAAUTO2024-1 Securitisation

## 1. Pool & Dataset Overview
* **Securitised Pool:** Auto Loan Pool (`ZAAUTO2024-1`)
* **`auto_loan_securitisation_data.csv` (500 rows × 58 columns):** Loan-level origination, borrower/credit profile, vehicle/collateral details, interest/pricing, and pool stratification attributes.
* **`dpd_snapshot_history.csv` (6,000 rows × 18 columns):** Monthly loan-level snapshot history (500 loans across 12 reporting snapshots) tracking delinquency / Days Past Due (DPD), balances, and status transitions.
* **`dynamic_loss_monthly.csv` (12 rows × 20 columns):** Monthly pool-level dynamic performance metrics (collections, prepayments/defaults/losses, delinquency roll rates, and monthly cash/loss indicators).
* **`static_pool_vintage_data.csv` (375 rows × 16 columns):** Vintage cohort performance across 15 quarterly vintages and Months on Book (MOB 0–45) to evaluate seasoning and cumulative loss curves.

## 2. Granularity & Keys (Star Schema Blueprint)
* **Loan Dimension / Attributes:** `auto_loan_securitisation_data.csv` (1 row per loan ID)
* **Loan Monthly Fact:** `dpd_snapshot_history.csv` (loan ID + snapshot/reporting period)
* **Pool Monthly Fact:** `dynamic_loss_monthly.csv` (reporting month / pool ID)
* **Vintage Cohort Fact:** `static_pool_vintage_data.csv` (vintage cohort + MOB)
* **Supporting Dimensions to Build:** Calendar/Date table and DPD/Risk bucket or vintage lookup tables so slicers and DAX time/cohort intelligence stay clean and unambiguous.

## 3. Regulatory & Rating Agency Context
* **RBI Securitisation Framework (Sept 2021):** Minimum Retention Requirement (MRR), Minimum Holding Period (MHP), and SMA / NPA classification alignment.
* **SEBI Guidelines:** Ongoing investor/exchange disclosure clarity, auditability, and standardized reporting definitions.
* **Rating Agency Frameworks (S&P LEVELS, Moody's MILAN, CRISIL/ICRA):** Pool granularity, LTV/credit quality concentration, seasoning/vintage loss behavior, stress assumptions, and credit enhancement sufficiency.