# ZAAUTO2024-1 | DAX Measure & Model Documentation

Exported from `ZAAUTO2024_Securitisation_Analytics.pbix` using DAX Studio (`$SYSTEM.MDSCHEMA_MEASURES`).

## Exported Measures & Formulas






MEASUREGROUP_NAME	MEASURE_NAME	EXPRESSION
_Measures	Total Original Pool Balance	SUM(auto_loan_securitisation_data[OriginalLoanAmount])
_Measures	Total Current Pool Balance	SUM(auto_loan_securitisation_data[CurrentBalance])
_Measures	Active Loan Count	COUNTROWS(auto_loan_securitisation_data)
_Measures	Pool Factor (Static)	DIVIDE([Total Current Pool Balance], [Total Original Pool Balance], 0)
_Measures	Weighted Avg Interest Rate	"DIVIDE(
    SUMX(
        auto_loan_securitisation_data,
        auto_loan_securitisation_data[CurrentBalance] * (auto_loan_securitisation_data[InterestRate]/100)
    ),
    [Total Current Pool Balance],
    0
)"
_Measures	Weighted Avg Remaining Term	"DIVIDE(
    SUMX(
        auto_loan_securitisation_data,
        auto_loan_securitisation_data[CurrentBalance] * auto_loan_securitisation_data[RemainingTerm]
    ),
    [Total Current Pool Balance],
    0
)"
_Measures	Weighted Avg CIBIL Current	"DIVIDE(
    SUMX(
        auto_loan_securitisation_data,
        auto_loan_securitisation_data[CurrentBalance] * auto_loan_securitisation_data[CIBIL_Score_Current]
    ),
    [Total Current Pool Balance],
    0
)"
_Measures	Snapshot Outstanding Balance	SUM(dpd_snapshot_history[CurrentBalance])
_Measures	Snapshot Amount Overdue	SUM(dpd_snapshot_history[AmountOverdue])
_Measures	30+ DPD Balance	CALCULATE([Snapshot Outstanding Balance], dpd_snapshot_history[DPD_Days] > 30)
_Measures	30+ DPD Rate (%)	DIVIDE([30+ DPD Balance], [Snapshot Outstanding Balance], 0)
_Measures	90+ DPD (NPA) Balance	CALCULATE([Snapshot Outstanding Balance], dpd_snapshot_history[DPD_Days] > 90)
_Measures	90+ DPD (NPA) Rate (%)	DIVIDE([90+ DPD (NPA) Balance], [Snapshot Outstanding Balance], 0)
_Measures	Monthly BOP Balance	SUM(dynamic_loss_monthly[BOP_Balance])
_Measures	Monthly EOP Balance	SUM(dynamic_loss_monthly[EOP_Balance])
_Measures	Monthly Gross Loss	SUM(dynamic_loss_monthly[GrossLoss_ThisMonth])
_Measures	Monthly Recoveries	SUM(dynamic_loss_monthly[Recoveries_ThisMonth])
_Measures	Monthly Net Loss	SUM(dynamic_loss_monthly[NetLoss_ThisMonth])
_Measures	Monthly Prepayments	SUM(dynamic_loss_monthly[Prepayments_ThisMonth])
_Measures	Avg Collection Efficiency (%)	AVERAGE(dynamic_loss_monthly[CollectionEfficiency])
_Measures	Avg Monthly Default Rate (%)	AVERAGE(dynamic_loss_monthly[MonthlyDefaultRate])
_Measures	Avg Monthly Net Loss Rate (%)	AVERAGE(dynamic_loss_monthly[MonthlyNetLossRate])
_Measures	Avg SMM (%)	AVERAGE(dynamic_loss_monthly[SMM])
_Measures	Avg CPR Annualised (%)	AVERAGE(dynamic_loss_monthly[CPR_Annualised])
_Measures	Avg Monthly Excess Spread	AVERAGE(dynamic_loss_monthly[ExcessSpread_Monthly])
_Measures	Vintage Original Balance	SUM(static_pool_vintage_data[OriginalPoolBalance])
_Measures	Vintage Remaining Balance	SUM(static_pool_vintage_data[RemainingPoolBalance])
_Measures	Vintage Cumulative Net Loss	SUM(static_pool_vintage_data[CumulativeNetLoss])
_Measures	Vintage Cumulative Gross Loss	SUM(static_pool_vintage_data[CumulativeGrossLoss])
_Measures	Vintage Cumulative Recoveries	SUM(static_pool_vintage_data[CumulativeRecoveries])
_Measures	Vintage Cum Net Loss Rate (%)	DIVIDE([Vintage Cumulative Net Loss], [Vintage Original Balance], 0)
_Measures	Avg Vintage Pool Factor	AVERAGE(static_pool_vintage_data[PoolFactor])
_Measures	Avg Marginal Loss Rate (%)	AVERAGE(static_pool_vintage_data[MarginalLossRate])
_Measures	Total EAD	SUM(auto_loan_securitisation_data[EAD])
_Measures	Total ECL Provision	SUM(auto_loan_securitisation_data[ECL_Provision])
_Measures	ECL Coverage Ratio (%)	DIVIDE([Total ECL Provision], [Total EAD], 0)
_Measures	Weighted Avg PD (%)	"DIVIDE(
    SUMX(
        auto_loan_securitisation_data,
        auto_loan_securitisation_data[EAD] * auto_loan_securitisation_data[PD_Estimate]
    ),
    [Total EAD],
    0
)"
_Measures	Weighted Avg LGD (%)	"DIVIDE(
    SUMX(
        auto_loan_securitisation_data,
        auto_loan_securitisation_data[EAD] * auto_loan_securitisation_data[LGD_Estimate]
    ),
    [Total EAD],
    0
)"
_Measures	Stage 1 ECL	"CALCULATE(
    [Total ECL Provision],
    auto_loan_securitisation_data[IFRS9_Stage] = 1
)"
_Measures	Stage 2 ECL	"CALCULATE(
    [Total ECL Provision],
    auto_loan_securitisation_data[IFRS9_Stage] = 2
)"
_Measures	Stage 3 ECL	"CALCULATE(
    [Total ECL Provision],
    auto_loan_securitisation_data[IFRS9_Stage] = 3
)"
_Measures	Stressed PD (%)	AVERAGE(auto_loan_securitisation_data[PD_Estimate]) + SELECTEDVALUE('PD Shock (%)'[PD Shock (%)], 0)
_Measures	Stressed LGD (%)	AVERAGE(auto_loan_securitisation_data[LGD_Estimate]) + SELECTEDVALUE('LGD Shock (%)'[LGD Shock (%)], 0)
_Measures	Stressed ECL Provision	"SUMX(
    auto_loan_securitisation_data,
    auto_loan_securitisation_data[EAD]
        * MIN(1, auto_loan_securitisation_data[PD_Estimate] + SELECTEDVALUE('PD Shock (%)'[PD Shock (%)], 0))
        * MIN(1, auto_loan_securitisation_data[LGD_Estimate] + SELECTEDVALUE('LGD Shock (%)'[LGD Shock (%)], 0))
)"
_Measures	Incremental ECL Stress Impact	[Stressed ECL Provision] - [Total ECL Provision]
_Measures	Stressed CPR Annualised (%)	[Avg CPR Annualised (%)] + SELECTEDVALUE('CPR Shock (%)'[CPR Shock (%)], 0)
PD Shock (%)	PD Shock (%) Value	SELECTEDVALUE('PD Shock (%)'[PD Shock (%)], 0)
LGD Shock (%)	LGD Shock (%) Value	SELECTEDVALUE('LGD Shock (%)'[LGD Shock (%)], 0)
CPR Shock (%)	CPR Shock (%) Value	SELECTEDVALUE('CPR Shock (%)'[CPR Shock (%)], 0)
	__Default measure	1
