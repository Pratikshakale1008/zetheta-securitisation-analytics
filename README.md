# zetheta-securitisation-analytics
# ZAAUTO2024-1 | Auto Loan Securitisation Risk & Waterfall Analytics

An end-to-end **Structured Finance & Credit Risk Analytics** platform built in **Power BI, DAX, Power Query (M), and Microsoft Excel** for an auto loan securitisation pool (`ZAAUTO2024-1`, ₹546.07M original pool balance across 500 loans).

## Key Business & Regulatory Capabilities
- **Executive Pool Stratification:** Monitors Original vs. Current Pool Balance (₹546.07M / ₹317.79M), Static Pool Factor (58.19%), Weighted Average Interest Rate (10.95%), Remaining Term, CIBIL score bands, and vehicle segment concentration.
- **RBI SMA / NPA & Delinquency Surveillance:** Tracks chronological roll rates across `Current`, `1–29 DPD`, `30–59 DPD (SMA-0)`, `60–89 DPD (SMA-1)`, `90–119 DPD (SMA-2/NPA)`, `120+ DPD`, `Default`, and `Repossessed` buckets.
- **Dynamic Loss & Prepayment Modelling:** Calculates annualised Conditional Prepayment Rate (`CPR`), Single Monthly Mortality (`SMM`), Gross Default Rate, Recoveries, Net Loss Rate, Collection Efficiency (129.12%), and Monthly Excess Spread (₹899.64K).
- **Static Pool Vintage & MOB Curves:** Analyses cumulative gross/net loss curves, marginal loss rates, and pool factor decay across `MonthsOnBook (MOB)`.
- **IFRS 9 ECL & Interactive Stress Testing:** Implements Stage 1–3 `PD × LGD × EAD` Expected Credit Loss modelling (₹11.66M total provision, 3.58% coverage ratio) with dynamic `PD Shock (%)` and `LGD Shock (%)` What-If parameters.
- **Cash-Flow Waterfall & Governance:** Tracks monthly BOP-to-EOP principal/interest waterfalls, Row-Level Security (`Risk_Full_Access` vs. `Investor_Performing_View`), and full reconciliation against `ZAAUTO2024_Securitisation_Reconciliation.xlsx`.

## Report Architecture (8 Pages)
1. **Executive Pool Overview** — Pool KPIs, vehicle mix, IFRS 9 stage split, and CIBIL band yield curve
2. **Delinquency & SMA / NPA** — Bucket exposure, 30+/60+/90+ DPD trends, and segment delinquency
3. **Dynamic Loss & Prepayment** — Monthly CPR/SMM speeds, gross-to-net loss waterfall, and BOP/EOP balances
4. **Vintage & MOB Curves** — Cumulative & marginal loss curves and MOB seasoning schedule
5. **IFRS 9 ECL & Stress Testing** — Stage-level EAD, ECL provision, and coverage ratios
6. **Stress Testing & Shocks** — Interactive PD/LGD shock sensitivity across Stages 1–3
7. **Cash-Flow Waterfall & Tranche Protection** — Excess spread waterfall, collection efficiency, and monthly ledger
8. **Regulatory Compliance & Portfolio Governance** — Segment concentration, full DPD breakdown, and RBI/SEBI/IFRS 9 audit sign-off

## Tech Stack
- **BI & Data Modelling:** Microsoft Power BI Desktop (Star Schema, 6 organized DAX measure folders, What-If Parameters, Dynamic RLS)
- **ETL & Validation:** Power Query (M), DAX Studio, Microsoft Excel Reconciliation Workbook
- **Version Control:** Git & GitHub
## Crisis Scenario Playbook (Page 6 Stress Arena)
Use the interactive **PD Shock (%)** and **LGD Shock (%)** What-If slicers on **Stress Testing & Shocks** (Page 6) to evaluate portfolio resilience across these benchmark scenarios:

| Scenario Name | Economic Trigger | PD Shock (%) | LGD Shock (%) | Primary Risk Focus |
| :--- | :--- | :---: | :---: | :--- |
| **Base Case** | Normal macro & collection baseline | `0%` | `0%` | Baseline Stage 1–3 ECL (`₹11.66M`) & excess spread (`₹899.64K`) |
| **Moderate Stagflation** | Higher fuel/living costs & slower collections | `+15%` | `+10%` | Stage 2 migration (`30–89 DPD` / SMA roll) & prepayment drift |
| **Rate Hike & Prepayment Shock** | Tighter credit & faster loan payoffs/refinancing | `+10%` | `+5%` | CPR/SMM speed shifts & excess spread compression |
| **Severe Auto Credit Crisis** | Sharp employment/income stress & collateral dip | `+35%` | `+20%` | Stage 3 / `90+ DPD` NPA spike, LGD severity & tranche buffer |
