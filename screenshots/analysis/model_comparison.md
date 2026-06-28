# Model Comparison
## Business Regression Analysis — Store Performance Dataset

---

## Overview

Four regression models were built and evaluated to identify the best predictor of monthly_sales. Three simple models test individual predictors; one multiple regression model combines all significant variables and dummy variables.

---

## Model Comparison Table

| Item | Model 1: Footfall | Model 2: Staff Count | Model 3: Marketing | Model 4: Full Multiple |
|------|------------------|---------------------|-------------------|----------------------|
| **Type** | Simple OLS | Simple OLS | Simple OLS | Multiple OLS |
| **Dependent Variable** | monthly_sales | monthly_sales | monthly_sales | monthly_sales |
| **Independent Variables** | footfall | staff_count | marketing_spend | footfall, marketing_spend, staff_count, avg_discount_pct, inventory_availability_pct, holiday_flag, region dummies (North/South/West), store_type dummies (HS/Mall/Residential) |
| **N** | 306 | 306 | 306 | 306 |
| **R-Squared** | 0.7348 | 0.6464 | 0.1574 | **0.8302** |
| **Adj R-Squared** | — | — | — | **0.8232** |
| **F-Statistic** | 845.8 | 558.6 | 56.9 | 119.3 |
| **P(F-statistic)** | < 0.001 | < 0.001 | < 0.001 | < 0.001 |
| **Significant Variables** | footfall *** | staff_count *** | marketing_spend *** | footfall ***, marketing_spend ***, staff_count *, inventory_availability_pct ***, holiday_flag *, region_South **, region_West ***, store_Residential *** |
| **Recommended?** | Baseline only | Baseline only | No | **YES — Final Model** |

---

## Model 1: Footfall

**Variables Used:** monthly_sales ~ footfall  
**R-Squared:** 0.7348

**Business Usefulness:**  
Footfall is the strongest single predictor of monthly sales. A store with 1,000 more monthly visitors is expected to generate approximately $35,640 more in sales. This model is highly intuitive and actionable — management can target footfall improvement directly.

**Significant Variables:** footfall (p < 0.001)

**Limitations:**  
- Footfall is correlated with store size; larger stores naturally get more visitors and make more sales — so some of this effect is structural, not driven by footfall campaigns alone.
- Does not account for region, store format, marketing spend, or operational factors.
- May overfit to high-volume Airport and Mall stores.

---

## Model 2: Staff Count

**Variables Used:** monthly_sales ~ staff_count  
**R-Squared:** 0.6464

**Business Usefulness:**  
Strong predictor useful for workforce planning. Larger stores with more staff generate more revenue. R² = 0.65 makes this the second-best simple model.

**Significant Variables:** staff_count (p < 0.001)

**Limitations:**  
- Staff count is largely determined by store size, not independently controllable.
- Cannot separate the effect of additional staff from the effect of a naturally larger store.
- Provides limited marginal guidance without controls for other variables.

---

## Model 3: Marketing Spend

**Variables Used:** monthly_sales ~ marketing_spend  
**R-Squared:** 0.1574

**Business Usefulness:**  
Marketing spend is statistically significant (p < 0.001) but explains only 16% of sales variation. The implied ROI of $2.05 per $1 spent is directionally useful for budget planning, but this model should not be used in isolation.

**Significant Variables:** marketing_spend (p < 0.001)

**Limitations:**  
- R² = 0.16 means 84% of sales variation is unexplained.
- Larger stores tend to spend more on marketing AND have higher sales — this creates confounding that inflates the apparent marketing effect.
- Cannot distinguish marketing effectiveness from store size effects.

---

## Model 4: Full Multiple Regression (Final Model)

**Variables Used:** footfall, marketing_spend, staff_count, avg_discount_pct, inventory_availability_pct, holiday_flag + region dummies (East = reference) + store_type dummies (Airport = reference)  
**R-Squared:** 0.8302 | **Adj R-Squared:** 0.8232

**Business Usefulness:**  
This model explains 83% of monthly sales variation — far superior to any simple model. It separates the independent effects of each variable while controlling for store format and geography. Leadership can use this model to:
- Quantify the expected return on marketing spend ($1.17 per $1)
- Understand inventory availability's direct impact on revenue ($2,786 per 1pp improvement)
- Account for seasonal uplift during holiday months ($15,215 on average)
- Benchmark store performance by type and region

**Significant Variables:**  
footfall ***, marketing_spend ***, inventory_availability_pct ***, region_West ***, store_Residential ***, region_South **, store_HS *, staff_count *, holiday_flag *

**Variables Not Significant (at 5%):**  
avg_discount_pct (p=0.30), store_Mall (p=0.33), region_North (p=0.14)

**Limitations:**  
- Multicollinearity between footfall and staff_count (both correlate with store size) may inflate standard errors.
- avg_discount_pct does not reach significance — its effect may be obscured by other variables.
- 14 rows were dropped due to missing data (customer_rating and competitor_distance_km); this could introduce selection bias.
- The model explains association, not causation — regression cannot confirm that increasing marketing spend will cause proportional sales growth.
- No time-series controls; seasonal effects are only partially captured by the holiday flag.

---

## Summary Verdict

**Model 4 (Multiple Regression) is the clear winner** on all quantitative criteria. Models 1 and 2 are useful for individual variable understanding and quick diagnostics, but should not be used for multi-factor business decisions. Model 3 alone is too weak to be actionable.
