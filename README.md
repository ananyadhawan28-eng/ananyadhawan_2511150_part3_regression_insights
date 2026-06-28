# Business Regression Analysis
## Store Performance Dataset — Regression Repository

---

## Business Problem Summary

A retail company operates stores across four regions (East, North, South, West) and four store formats (Airport, High Street, Mall, Residential). Leadership wants to understand **which factors drive monthly sales variation** across stores, so that operational and investment decisions can be prioritized based on evidence.

**Key questions:**
1. What are the most significant predictors of monthly sales?
2. How much of the sales variation can we explain through observable metrics?
3. Which stores are over- or under-performing relative to their characteristics?
4. What actions should leadership prioritize?

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Records:** 320 rows (80 stores × ~4 months)  
**Clean records used in regression:** 306 (14 rows dropped due to missing values)

| Column | Type | Role |
|--------|------|------|
| store_id | String | Store identifier (not used in regression) |
| month | Date | Month of observation (not directly used) |
| region | Categorical | East, North, South, West |
| store_type | Categorical | Airport, High Street, Mall, Residential |
| marketing_spend | Numerical | Monthly marketing budget ($) |
| footfall | Numerical | Monthly visitor count |
| avg_discount_pct | Numerical | Average discount rate applied |
| staff_count | Numerical | Number of staff |
| inventory_availability_pct | Numerical | % of SKUs in stock |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) |
| holiday_flag | Binary (0/1) | 1 = holiday month |
| customer_rating | Numerical | Average customer rating |
| **monthly_sales** | **Numerical** | **Dependent variable (Y)** |
| monthly_profit | Numerical | Excluded — derived from sales (would cause data leakage) |

---

## Dependent and Independent Variables

**Dependent Variable (Y):** `monthly_sales`

**Independent Variables (X):**

| Variable | Type | Included in Final Model? | Notes |
|----------|------|--------------------------|-------|
| footfall | Numerical | Yes *** | Strongest predictor |
| marketing_spend | Numerical | Yes *** | Significant positive effect |
| staff_count | Numerical | Yes * | Moderate effect after controls |
| avg_discount_pct | Numerical | Yes (not sig) | Not significant at 5% |
| inventory_availability_pct | Numerical | Yes *** | Strong operational driver |
| holiday_flag | Binary | Yes * | Seasonal uplift |
| region (dummies) | Categorical → Dummy | Yes (partial) | South & West significant |
| store_type (dummies) | Categorical → Dummy | Yes (partial) | Residential & HS significant |
| customer_rating | Numerical | Excluded | Near-zero correlation with sales |
| competitor_distance_km | Numerical | Excluded (14 missing) | Insufficient data |
| monthly_profit | Numerical | Excluded | Derived variable — data leakage |
| store_id | String | Excluded | Identifier, not a predictor |
| month | Date | Excluded | Captured by holiday_flag |

---

## Regression Approach

1. **Exploration:** Computed correlations between all numerical variables and monthly_sales. Footfall (r=0.86) and staff_count (r=0.80) emerged as top predictors.
2. **Data Cleaning:** Dropped 14 rows with missing customer_rating or competitor_distance_km. Retained revenue outliers (genuine high-value stores).
3. **Simple Regressions:** Tested footfall, staff_count, and marketing_spend individually.
4. **Multiple Regression:** Combined all significant numerical variables, holiday flag, and dummy-encoded categorical variables (region and store_type) into a full model.
5. **Residual Analysis:** Computed predicted vs actual sales, identified stores with largest unexplained gaps.

---

## Dummy Variable Approach

Two categorical variables were converted to dummy (binary indicator) variables:

### Region (Reference: East)
| Dummy Column | Meaning |
|-------------|---------|
| region_North | 1 = North region, 0 = other |
| region_South | 1 = South region, 0 = other |
| region_West | 1 = West region, 0 = other |
| *(East dropped — reference)* | All zeros = East region |

### Store Type (Reference: Airport)
| Dummy Column | Meaning |
|-------------|---------|
| store_HS | 1 = High Street, 0 = other |
| store_Mall | 1 = Mall, 0 = other |
| store_Residential | 1 = Residential, 0 = other |
| *(Airport dropped — reference)* | All zeros = Airport store |

**Why these reference categories?** East is the most frequently observed region. Airport stores generate the highest average sales — making all comparisons directionally interpretable (other formats generally perform below Airport).

**Dummy variable trap avoided:** One category per group is always dropped. Using all K categories simultaneously creates perfect multicollinearity (the "dummy variable trap").

---

## Model Comparison Summary

| Model | R-Squared | Key Predictors | Recommended? |
|-------|-----------|---------------|-------------|
| Model 1: Footfall | 0.7348 | footfall *** | Baseline only |
| Model 2: Staff Count | 0.6464 | staff_count *** | Baseline only |
| Model 3: Marketing Spend | 0.1574 | marketing_spend *** | No |
| **Model 4: Full Multiple** | **0.8302** | footfall, marketing, inventory, holiday, region, store_type | **YES — Final** |

---

## Final Model Selected

**Model 4: Multiple Regression**

```
monthly_sales = 146,100
  + 27.97 × footfall
  +  1.17 × marketing_spend
  + 3,065 × staff_count
  − 38,720 × avg_discount_pct       (not sig)
  + 2,786 × inventory_availability_pct
  + 15,215 × holiday_flag
  + 10,690 × region_North            (not sig)
  + 22,800 × region_South
  + 22,650 × region_West
  − 21,120 × store_HS
  −  9,415 × store_Mall              (not sig)
  − 36,750 × store_Residential
```

R² = 0.8302 | Adj R² = 0.8232 | F(12, 293) = 119.3 | p < 0.001

---

## Business Recommendation

1. **Footfall is the #1 lever** — every additional visitor adds ~$27.97 in sales. Prioritize location quality and footfall-driving campaigns.
2. **Inventory availability** adds $2,786 per 1pp improvement. A store at 85% vs 95% availability loses ~$27,860/month. Fix supply chain gaps.
3. **Marketing spend** returns $1.17 per $1 invested (after controls). Redirect spend to footfall-driving channels.
4. **Airport format** generates the highest sales by store type. Prioritize Airport and High Street over Residential for new site investment.
5. **Holiday planning** — pre-stock and pre-staff for +$15,215/month seasonal uplift.
6. **Operational audit** for STR-1017 (High Street, West) — largest negative residual at −$172K.

See `outputs/final_recommendation.md` for full analysis.

---

## Assumptions and Limitations

1. **OLS assumptions:** Linearity, independence of errors, homoscedasticity, normality of residuals. Mild non-normality detected (JB test p=0.001) but does not invalidate OLS estimates.
2. **Correlation ≠ causation:** Regression shows associations; controlled experiments are needed to confirm causal effects.
3. **Missing data:** 14 rows dropped (~4.4%); if non-random, slight bias possible.
4. **Multicollinearity:** Footfall and staff_count are correlated (both reflect store size). Condition number = 1.12e+06 signals potential multicollinearity.
5. **Omitted variables:** Manager quality, catchment demographics, product mix not in dataset.
6. **monthly_profit excluded:** Derived from sales — including it would create data leakage.
7. **customer_rating excluded:** Near-zero correlation with monthly_sales; not a useful predictor.
8. **Time series effects:** Panel data (multiple months per store) may have serial correlation not fully addressed by cross-sectional OLS.

---

## Screenshots Included

| File | Contents |
|------|---------|
| `screenshots/simple_regression_output.png` | Model 1 scatter plot + coefficient table |
| `screenshots/multiple_regression_output.png` | Model 4 coefficient plot + significance table |
| `screenshots/residuals_preview.png` | Actual vs predicted scatter + top/bottom residual stores |
| `screenshots/model_comparison_preview.png` | Side-by-side comparison of all 4 models |

---

## File Structure

```
regression_project/
├── data/
│   └── business_regression_data.xlsx       # Original dataset
├── analysis/
│   ├── regression_workbook.xlsx            # Full 7-sheet analysis workbook
│   ├── model_comparison.md                 # Detailed model comparison
│   └── residual_analysis.md               # Residual deep-dive
├── outputs/
│   ├── regression_summary.xlsx            # Clean model comparison table
│   ├── model_equations.md                 # All regression equations + explanations
│   └── final_recommendation.md           # Business recommendation memo
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
