# Residual Analysis
## Business Regression Analysis — Model 4 (Multiple Regression)

---

## Overview

A residual is the difference between the actual monthly sales and the model's predicted monthly sales:

```
Residual = Actual Sales − Predicted Sales
```

- **Positive residual:** The store outperformed what the model expected based on its characteristics
- **Negative residual:** The store underperformed relative to model expectations
- **Large residuals** identify stores where the model has the most difficulty, pointing to unobserved factors

---

## Model Used

**Model 4 — Full Multiple Regression**  
Predictors: footfall, marketing_spend, staff_count, avg_discount_pct, inventory_availability_pct, holiday_flag, region dummies (ref: East), store_type dummies (ref: Airport)  
R-Squared: 0.8302

---

## Top 5 Positive Residuals (Model Under-Predicted)

These are stores that generated significantly more sales than the model expected.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|-----------|--------|-------------|----------------|---------|
| 1 | STR-1028 | Mall | East | $713,611 | $601,846 | **+$111,765** |
| 2 | STR-1026 | Mall | East | $625,514 | $516,725 | **+$108,789** |
| 3 | STR-1051 | Airport | East | $787,716 | $683,624 | **+$104,091** |
| 4 | STR-1030 | Residential | West | $820,519 | $721,445 | **+$99,074** |
| 5 | STR-1073 | Residential | East | $813,317 | $717,772 | **+$95,545** |

### Business Interpretation of Positive Residuals

These stores are **outperforming their predicted benchmark** — they generate more revenue than their observable characteristics (footfall, marketing, staffing, region, store type) would suggest.

Possible explanations:

1. **Superior store management or local execution:** A strong store manager, highly motivated staff, or local operational excellence that isn't captured in the data.
2. **Unobserved location advantages:** High pedestrian proximity, unique local demand drivers, or proximity to complementary businesses not measured by competitor_distance_km.
3. **Product mix or merchandising:** Premium product ranges or effective visual merchandising that drives higher basket sizes than peer stores.
4. **STR-1028 and STR-1026 (Mall, East):** East Mall stores appear to be systematically outperforming the model — the Mall dummy applied to East may need a more granular interaction term.
5. **STR-1030 and STR-1073 (Residential, West and East):** High-performing Residential stores despite the store type carrying a negative coefficient overall — these may serve affluent catchment areas.

**Business Action:** Investigate what these stores are doing right. They are natural candidates for best-practice case studies.

---

## Top 5 Negative Residuals (Model Over-Predicted)

These are stores that generated significantly less sales than the model expected.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|-----------|--------|-------------|----------------|---------|
| 1 | STR-1017 | High Street | West | $685,379 | $857,796 | **−$172,417** |
| 2 | STR-1012 | Residential | West | $595,468 | $733,271 | **−$137,803** |
| 3 | STR-1023 | Mall | South | $627,172 | $754,173 | **−$127,001** |
| 4 | STR-1007 | Mall | West | $800,452 | $912,183 | **−$111,731** |
| 5 | STR-1077 | Residential | South | $538,376 | $637,586 | **−$99,210** |

### Business Interpretation of Negative Residuals

These stores are **underperforming their predicted benchmark** — given their footfall, marketing spend, and other measured characteristics, the model expected more revenue than was actually achieved.

Possible explanations:

1. **Operational inefficiencies:** Poor inventory management, staff issues, or customer experience problems not captured in the model.
2. **STR-1017 (High Street, West) — Largest gap:** With a $172k shortfall, this store has the most serious unexplained underperformance. High Street is a weaker format in this model, but this store falls well below even that expectation. Potential causes: difficult access, local competition not captured by competitor_distance_km, or chronic understaffing.
3. **West region stores (STR-1012, STR-1007):** Despite the West region having a positive regional effect, these individual West stores dramatically underperform. This suggests the positive West coefficient is driven by other stores, and these specific stores have local disadvantages.
4. **Mall stores (STR-1023, STR-1007):** Mall format is not statistically significant in the model, meaning Mall stores vary widely. These under-performing Malls may be in declining shopping centres or face significant anchor tenant loss.
5. **Structural issues:** Lease constraints, local economic decline, or demographic shifts in the catchment area.

**Business Action:** These stores warrant a targeted operational review. STR-1017 in particular should be prioritized given the magnitude of its underperformance.

---

## Systematic Under/Over-Prediction Patterns

### Store Type Patterns

| Store Type | Avg Residual | Interpretation |
|-----------|-------------|---------------|
| Airport | ~$20,000 (positive) | Model slightly under-predicts Airport stores; Airport format advantages may be larger than the dummy captures |
| Mall | Mixed (wide variance) | High variability — Malls are highly context-dependent (shopping centre health, anchor tenants) |
| High Street | Negative trend | Model tends to over-predict High Street performance |
| Residential | Mixed | Widest variance; neighbourhood-specific factors dominate |

### Regional Patterns

- **West region** shows both the highest positive coefficients and some of the largest negative individual residuals — suggesting high inter-store variance within the West that the regional dummy cannot capture.
- **East region** (reference) shows balanced positive and negative residuals, suggesting the model is well-calibrated for East stores.

---

## Model Limitations Revealed by Residual Analysis

1. **Missing variables:** The residuals suggest unobserved factors — manager quality, catchment area demographics, product mix, and local competition are not in the dataset.
2. **Interaction effects:** Some store type × region combinations (e.g., Mall × East, High Street × West) may behave differently than their main effects suggest.
3. **Heteroscedasticity signal:** The Omnibus test (p=0.005) and Jarque-Bera test (p=0.001) suggest the residuals may not be perfectly normally distributed — slight non-normality that does not invalidate but does moderate the precision of coefficient estimates.
4. **Outlier stores:** STR-1017 (residual of −$172k) is a statistical outlier and may disproportionately influence the High Street coefficient. Sensitivity analysis excluding this store is recommended.
