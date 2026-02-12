# A/B Testing Analysis: New Page vs Old Page

Notebook Link: https://www.kaggle.com/code/surajtheanalyst/hypothesis-testing-a-b-testing-case-study
Dataset Link: https://www.kaggle.com/datasets/zhangluyuan/ab-testing

## Project Overview
This project analyzes whether a new website landing page improves conversion rate compared to the old page using:

- **A/B Testing Framework**
- **Two-Proportion Z-Test**
- **95% Confidence Intervals**
- **Confidence Interval for Difference in Proportions**

The goal is to make both a **statistical decision** and a **business decision** based on real data.

---

## Problem Statement
A company launched a new landing page and wants to determine:

> Does the new page increase conversion rate compared to the old page?

---

## Dataset
The dataset contains:

- `user_id`
- `group` (control / treatment)
- `landing_page` (old_page / new_page)
- `converted` (0 or 1)

Each row represents one visitor and whether they converted.

---

## Step 1: Calculate Conversion Rates
Conversion rate formula:

p = Number of Conversions/  Total Visitors

Observed conversion rates:

- New page: **0.1189**
- Old page: **0.1204**

Observed difference: -0.00148

The new page converts slightly lower than the old page.

---

## Step 2: Two-Proportion Z-Test

### Hypotheses
- Null hypothesis H_0: p_{new} = p_{old}  
- Alternative hypothesis H_a: p_{new} > p_{old}  

### Z-Test

### Results
- **z-statistic = -1.2369**
- **p-value = 0.8919**

#### Interpretation
Since \(p = 0.8919 > 0.05\), we **fail to reject the null hypothesis**.  
There is no statistical evidence that the new page improves conversion.

---

## Step 3: 95% Confidence Intervals (Individual Pages)

p +- 1.96 * SE

- New Page CI: **(0.1173, 0.1206)**  
- Old Page CI: **(0.1187, 0.1221)**

The intervals overlap significantly.

---

## Step 4: Confidence Interval for Difference in Proportions

### Standard Error for Difference (Unpooled)

SE_{diff} = sqrt{(SE_{new})^2 + (SE_{old})^2}

p +- 1.96 * SE

**Result**: **(-0.00382 , 0.00086)**

#### Interpretation
The interval contains 0 → no statistically significant difference.  
The new page could slightly decrease, slightly increase, or have no effect on conversion.

---

## Relationship Between Z-Test and Confidence Interval
- Z-test checks whether the standardized difference exceeds the critical value (1.96 for 95% confidence).  
- Confidence interval checks whether 0 lies within the plausible range.  
- Both methods are mathematically equivalent and give the same conclusion.

---

## Statistical vs Business Decision

| Type | Conclusion |
|------|------------|
| Statistical | No significant improvement in conversion rate. |
| Business | The effect size is extremely small (~0.15%), not worth redesign costs. |

---

## Key Learnings

- How to conduct **A/B testing**  
- How to perform **two-proportion Z-test**  
- Difference between **pooled vs unpooled standard error**  
- How to calculate **confidence intervals manually**  
- How to interpret **p-values**  
- How to translate **statistics into business decisions**  

---

## Final Conclusion
> Based on hypothesis testing and confidence intervals, the new landing page **does not improve conversion rate**.  
> Recommendation: **Do not deploy the new page**.
