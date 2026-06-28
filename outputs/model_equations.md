# Model Equations
## Business Regression Analysis — Store Performance Dataset

---

## 1. Simple Regression Models

Simple regression tests the relationship between monthly_sales and a single predictor, one at a time.

### Model 1: Footfall

**Equation:**
```
monthly_sales = 447,699 + 35.64 × footfall
```

| Parameter | Value |
|-----------|-------|
| Intercept | $447,699 |
| Coefficient (footfall) | $35.64 per visitor |
| R-Squared | 0.7348 |
| P-Value | < 0.001 *** |

**Interpretation:**  
Every additional visitor per month is associated with approximately $35.64 more in monthly sales, after accounting for the baseline. Footfall alone explains 73.5% of the variation in monthly sales — making it the strongest single predictor by far.

**Business meaning:** Stores with higher customer traffic consistently generate more revenue. Driving footfall (through location, promotions, or marketing) is the single most impactful lever at the individual variable level.

---

### Model 2: Staff Count

**Equation:**
```
monthly_sales = 400,921 + 16,994.55 × staff_count
```

| Parameter | Value |
|-----------|-------|
| Intercept | $400,921 |
| Coefficient (staff_count) | $16,994.55 per staff member |
| R-Squared | 0.6464 |
| P-Value | < 0.001 *** |

**Interpretation:**  
Each additional staff member is associated with ~$16,995 more in monthly sales. This likely reflects that larger stores (with more staff) serve more customers and generate higher revenue. R² = 0.65 means staff count explains 64.6% of sales variation.

**Business meaning:** Staff count is a proxy for store scale and operational capacity. This is useful for workforce planning, but be aware that the relationship may be driven by store size rather than the staff members themselves.

---

### Model 3: Marketing Spend

**Equation:**
```
monthly_sales = 567,464 + 2.05 × marketing_spend
```

| Parameter | Value |
|-----------|-------|
| Intercept | $567,464 |
| Coefficient (marketing_spend) | $2.05 per $1 spent |
| R-Squared | 0.1574 |
| P-Value | < 0.001 *** |

**Interpretation:**  
Each additional $1 in marketing spend is associated with $2.05 more in monthly sales — a 2× implied ROI. However, marketing spend alone explains only 15.7% of sales variation. This is statistically significant but operationally weak as a standalone predictor.

**Business meaning:** Marketing contributes to sales, but is not the dominant driver in isolation. When controlling for other factors (see Model 4), the return is approximately $1.17 per $1 spent. Marketing should be evaluated alongside footfall and store characteristics.

---

## 2. Multiple Regression Model

### Model 4: Full Multiple Regression (Final Model)

**Equation:**
```
monthly_sales = 146,100
  + 27.97  × footfall
  +  1.17  × marketing_spend
  + 3,065  × staff_count
  − 38,720 × avg_discount_pct
  + 2,786  × inventory_availability_pct
  + 15,215 × holiday_flag
  + 10,690 × region_North
  + 22,800 × region_South
  + 22,650 × region_West
  − 21,120 × store_HS
  −  9,415 × store_Mall
  − 36,750 × store_Residential
```

**Model Performance:**

| Metric | Value |
|--------|-------|
| R-Squared | 0.8302 |
| Adjusted R-Squared | 0.8232 |
| F-Statistic | 119.3 |
| P(F-statistic) | < 0.001 |
| Observations | 306 |

---

## 3. Coefficient Explanations

### Numerical Variables

| Variable | Coefficient | Significance | Interpretation |
|----------|-------------|-------------|----------------|
| Intercept | $146,100 | *** | Baseline sales for an Airport store in the East region, with all numeric vars = 0 |
| footfall | +$27.97 | *** | Each 1 additional monthly visitor → +$27.97 in sales (holding everything else equal) |
| marketing_spend | +$1.17 | *** | Each $1 more in marketing → +$1.17 in sales (strong ROI signal) |
| staff_count | +$3,065 | * | Each extra staff member → +$3,065 in sales (capacity/service quality effect) |
| avg_discount_pct | −$38,720 | Not sig | Higher discount rates slightly reduce sales, but not statistically significant at α=0.05 |
| inventory_availability_pct | +$2,786 | *** | Each 1pp higher product availability → +$2,786 in monthly sales |
| holiday_flag | +$15,215 | * | Holiday months generate ~$15,215 more than non-holiday months on average |

### Dummy Variables

Dummy variables represent categorical groupings. The interpretation is always **relative to the reference category**.

#### Region Dummies (Reference: East)

| Dummy Variable | Coefficient | Significance | Interpretation |
|----------------|-------------|-------------|----------------|
| region_North | +$10,690 | Not sig (p=0.14) | North stores trend higher than East but not statistically confirmed |
| region_South | +$22,800 | ** | South stores generate ~$22,800 more per month than East stores |
| region_West | +$22,650 | *** | West stores generate ~$22,650 more per month than East stores |

**Why East is the reference category:** East was selected as the reference because it is the most common region in the dataset, making comparisons intuitive. The East dummy is dropped to avoid the "dummy variable trap" (perfect multicollinearity).

#### Store Type Dummies (Reference: Airport)

| Dummy Variable | Coefficient | Significance | Interpretation |
|----------------|-------------|-------------|----------------|
| store_HS (High Street) | −$21,120 | * | High Street stores generate ~$21,120 less per month than Airport stores |
| store_Mall | −$9,415 | Not sig (p=0.33) | Mall stores are similar to Airport stores; difference not confirmed |
| store_Residential | −$36,750 | *** | Residential stores generate ~$36,750 less per month than Airport stores |

**Why Airport is the reference category:** Airport stores were selected as the reference because they tend to be the highest-revenue format, making all other store type comparisons directionally clear (and almost universally negative relative to Airport).

---

## 4. Final Model Selected

**Model 4 (Multiple Regression)** is the final recommended model.

**Reasons:**
1. **Highest explanatory power:** R² = 0.83 vs. 0.73 (Model 1), 0.65 (Model 2), 0.16 (Model 3)
2. **Controls for confounders:** Footfall and staff count are correlated with store size — the multiple model separates their effects
3. **Business actionability:** Provides coefficients for operational variables (marketing, inventory, holiday) and structural variables (region, store type) simultaneously
4. **Statistical robustness:** F-statistic of 119.3 (p < 0.001) confirms the model fits significantly better than a null model
5. **Includes categorical structure:** Dummy variables for region and store type capture systematic differences the simple models miss entirely
