# Final Recommendation
## Business Regression Analysis — Store Performance

**Prepared for:** Leadership / Operations & Strategy Teams  
**Analysis:** Multiple Linear Regression on monthly_sales  
**Dataset:** business_regression_data.xlsx (320 records, 80 stores × ~4 months)  
**Final Model:** Model 4 — Full Multiple Regression (R² = 0.83)

---

## Executive Summary

Regression analysis of store performance data reveals that **footfall (customer traffic), inventory availability, and marketing spend** are the three most consistently significant and actionable drivers of monthly sales. Store format and geography also play a systematic role. Leadership should prioritize footfall-driving initiatives and inventory management, while treating marketing spend as a supporting amplifier rather than a primary revenue lever.

---

## 1. Factors Most Strongly Associated with Monthly Sales

Based on Model 4 (the final multiple regression model with R² = 0.83):

### High Confidence — Strong, Significant Relationships

| Factor | Impact | Evidence |
|--------|--------|---------|
| **Footfall (customer traffic)** | +$27.97 per additional visitor | p < 0.001, strongest predictor |
| **Inventory Availability** | +$2,786 per 1pp improvement | p < 0.001 |
| **Marketing Spend** | +$1.17 per $1 spent | p < 0.001 |
| **Airport vs Residential format** | +$36,750 advantage for Airport stores | p < 0.001 |
| **West / South region vs East** | +$22,000–$23,000 regional premium | p < 0.001 / 0.005 |
| **Holiday months** | +$15,215 during holiday periods | p = 0.022 |
| **Staff count** | +$3,065 per additional staff member | p = 0.017 |

### Weaker or Uncertain Relationships

| Factor | Finding |
|--------|---------|
| **Discount rate (avg_discount_pct)** | Negative but not statistically significant (p=0.30). Cannot confirm discounting impacts sales at 5% significance. |
| **Mall vs Airport store type** | Not significant (p=0.33). Mall stores do not systematically differ from Airport stores after controlling for footfall. |
| **North region vs East** | Trending positive but not significant (p=0.14). North may perform similarly to East on average. |

---

## 2. Which Variables Should Leadership Focus On?

### Priority 1: Footfall — The #1 lever

Footfall alone explains 73% of monthly sales variation (simple regression R² = 0.73) and remains the strongest predictor in the multiple model ($27.97 per visitor). **Every initiative that increases store visits pays dividends.**

Recommended actions:
- Invest in location-based marketing and local SEO for each store
- Optimize store placement decisions for new sites (footfall data should be the primary criterion)
- Run footfall-targeted promotions (event-based, seasonal) for underperforming stores

### Priority 2: Inventory Availability — Hidden Revenue Risk

Inventory availability (percentage of SKUs in stock) has a coefficient of +$2,786 per percentage point. A store at 85% availability vs 95% availability is losing approximately $27,860 per month — a material impact that is entirely controllable.

Recommended actions:
- Implement real-time inventory monitoring with reorder triggers
- Prioritize stock replenishment for high-footfall stores
- Review supply chain resilience for Airport and high-volume stores

### Priority 3: Marketing Spend — Amplifier, Not Primary Driver

Marketing spend contributes +$1.17 in sales for every $1 spent, controlling for other factors. This is a positive ROI signal, but the effect is modest compared to footfall. Marketing is best used to drive footfall (which then drives sales) rather than expected to generate revenue independently.

Recommended actions:
- Allocate marketing budget toward footfall-driving channels (local digital, OOH near stores)
- Do not rely on marketing spend increases to compensate for inventory shortfalls or low-footfall locations

### Priority 4: Store Format Strategy

Airport stores generate ~$36,750 more per month than comparable Residential stores. This is a structural difference that should inform capital allocation:
- New store openings should prioritize Airport and High Street formats over Residential where viable
- Residential stores need particularly strong operational execution to close the format gap

### Priority 5: Seasonal Planning

Holiday months add ~$15,215 to average monthly sales. This should be factored into:
- Inventory pre-loading before holiday periods
- Staffing increases ahead of holiday months
- Marketing campaigns timed to coincide with holiday uplift

---

## 3. Variables That Should NOT Be Over-Interpreted

### Discount Rate (avg_discount_pct)

The discount rate was not statistically significant in the full model (p = 0.30). This does not mean discounting is irrelevant — it means the data does not provide strong evidence of a consistent directional effect after controlling for other factors. The coefficient is negative (-$38,720 per unit of discount rate), but this cannot be relied upon for decision-making.

**Risk of over-interpretation:** Using this result to argue "discounting hurts sales" would be a misreading. The absence of significance means the data is inconclusive, not that discounting is harmful.

### Customer Rating

Customer rating showed virtually no correlation with monthly sales (r = -0.026) and was not included in the final model as a predictor. This is surprising and likely reflects measurement issues — ratings may vary for reasons unrelated to sales volume (e.g., online reviews dominated by specific incidents).

### Competitor Distance

Competitor proximity (competitor_distance_km) showed weak negative correlation with sales but was excluded due to missing data. It should be re-evaluated in a future model with complete data.

---

## 4. Business Action Recommendations

| Priority | Action | Expected Impact |
|----------|--------|----------------|
| 1 | Launch footfall improvement program for bottom quartile stores | High — footfall drives $27.97/visitor |
| 2 | Implement inventory availability SLA at 92%+ for all stores | ~$19,502/month per store (from 85% → 92%) |
| 3 | Reallocate marketing budget to footfall-driving channels | Improve marketing ROI beyond $1.17/$1 |
| 4 | Investigate STR-1017 (−$172k residual) — operational deep-dive | Recover potential $100k+ monthly shortfall |
| 5 | Use best-practice learnings from top residual stores (STR-1028, STR-1026) | Replicate high-performance patterns |
| 6 | Pre-stock and pre-staff for holiday months using holiday_flag uplift data | +$15,215 per store per holiday month |

---

## 5. Risks and Limitations

1. **Correlation ≠ Causation:** This regression identifies associations, not causal mechanisms. For example, the relationship between marketing spend and sales may be partly because high-revenue stores have larger marketing budgets — not because marketing creates sales. Controlled experiments (A/B tests on specific interventions) are needed to confirm causal relationships.

2. **Omitted Variable Bias:** The model explains 83% of variance, meaning 17% is unexplained. Factors not in the data — store manager quality, catchment area demographics, local economic conditions, product mix, store layout — may be driving important differences that the model cannot capture.

3. **Multicollinearity:** Footfall and staff_count are correlated with each other and with store size. This means their individual coefficients should be interpreted with some caution — the model cannot perfectly separate their independent effects.

4. **Time Span Limitation:** With only ~4 months of data per store, the model may not capture long-term trends, seasonal cycles, or store lifecycle effects (new vs mature stores).

5. **Missing Data:** 14 rows (4.4%) were excluded due to missing customer_rating or competitor_distance_km. If these missing values are not random, the model results may be slightly biased.

6. **Normality Assumption:** The Jarque-Bera test (p=0.001) suggests mild non-normality in residuals. Coefficient estimates remain unbiased under OLS, but confidence intervals may be slightly imprecise.

---

## 6. Why Regression Shows Association, Not Causation

Regression measures the statistical relationship between variables in the observed data. It answers: *"When footfall is higher, how much higher is sales on average?"* — but it cannot answer *"If we artificially increase footfall by 1,000 visitors, will sales rise by $27,970?"*

The reasons are:

- **Selection effects:** Stores in premium locations attract both more visitors and higher-spending customers. The footfall effect in the model may partly reflect location quality, not footfall per se.
- **Reverse causality:** High-performing stores may increase their marketing spend, making marketing appear to drive sales when the causality runs partly in the other direction.
- **Confounding:** An unobserved variable (e.g., local economic prosperity) could simultaneously cause high footfall AND high sales, creating a spurious correlation.

**To establish causation:** Randomized controlled experiments are needed — e.g., randomly assigning marketing budget increases to a subset of stores and measuring the result, while keeping everything else equal. This is the gold standard for causal inference in business settings.

---

*Analysis conducted using OLS regression. Dataset: 306 complete observations after cleaning. Final model: R² = 0.83, Adj R² = 0.82, F(12, 293) = 119.3, p < 0.001.*
