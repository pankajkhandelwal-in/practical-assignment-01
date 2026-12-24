# Analysis of Coupon Acceptance Behavior

This project analyzes the coupon acceptance behavior of drivers
who receive promotional offers on their mobile phones while driving.

The analysis focuses on two coupon categories: **Bar** and
**Coffee House**. The objective is to identify factors associated with coupon
acceptance and understand the key differences between drivers
who accept and reject these offers.

The analysis was conducted using Python, with Pandas and NumPy
for data processing and analysis, and Matplotlib, Seaborn, and
Plotly for data visualization.

The Python notebook used for this analysis is available here:
[Python Analysis Notebook](prompt.ipynb).

## Summary

The objective of this analysis was to identify behavioral,
demographic, and situational characteristics associated with
coupon acceptance among drivers.

Across all observations, the overall coupon acceptance rate
was **56.84%**, while 43.16% of the coupons were rejected.

![Overall Acceptance Rate](images/overall_acceptance.png)


The analysis focused primarily on Bar and Coffee House coupons
to understand the characteristics that differentiate customers
who accept coupons from those who reject them.

## Bar Coupon Acceptance Analysis

The overall acceptance rate among drivers receiving Bar coupons
was approximately **59%**.

![Bar Coupon Acceptance Rate](images/bar_coupon_acceptance.png )

### Summary of Key Findings

| Driver Characteristics | Target Acceptance Rate | Others | Difference |
|---|---:|---:|---:|
| Bar visits more than 3 times per month | 77% | 37% | 40 pp |
| Bar visits more than once a month and age above 25 | 69% | 33% | 36 pp |
| Bar visits more than once a month, no children as passengers, and occupations other than farming, fishing, or forestry | 71% | 30% | 41 pp |
| Combined behavioral and demographic conditions involving visit frequency, passenger type, marital status, age, restaurant visits, and income | 59% | 30% | 29 pp |

*pp = percentage points*

### Interpretation

The highest observed acceptance rate was among frequent bar
visitors who visit bars more than three times per month.
Their acceptance rate of 77%, compared to 37% among infrequent
visitors, suggests that existing consumer behavior is an
important indicator of coupon acceptance.

![Acceptance Rate by Monthly visit](images/freq_visitor_bar_coupon_acceptance.png)

Drivers who already incorporate bar visits into their lifestyle
may perceive greater relevance and value in Bar coupons, whereas
infrequent visitors may have less interest in such offers.

The combined analyses also suggest that demographic and
situational characteristics, including age, passenger type,
occupation, marital status, and income, may help identify
customers who are more receptive to Bar coupons.

However, bar visit frequency remains the clearest individual
indicator identified in this analysis.

## Coffee House Coupon Acceptance Analysis

The overall Coffee House coupon acceptance rate was
approximately **50%**.

The analysis examined whether passenger type, annual income,
and age were associated with coupon acceptance.

![Coffee Coupon Acceptance Rate with Kids](images/coffee_house_acceptance_kids.png )

### Summary of Key Findings

| Driver Characteristics | Observed Findings |
|---|---|
| Travelling with or without children | Nearly identical acceptance rates |
| Annual income below $50,000 and age below 30 | Acceptance rate approximately 7 percentage points higher than all other drivers |

![Coffee Coupon Acceptance Rate with Kids](images/coffee_house_acceptance_inc_and_age.png )

### Interpretation

The presence of children as passengers showed little observed
association with Coffee House coupon acceptance.

However, drivers under the age of 30 with an annual income
below $50,000 demonstrated a moderately higher acceptance
rate than other drivers.

One possible explanation is that younger customers with lower
incomes may perceive greater value in discounted Coffee House
offers, making them more receptive to such promotions.

The observed difference is relatively modest compared to
the differences identified in the Bar coupon analysis.

## Recommendations

Based on the exploratory data analysis, the following
recommendations can be considered:

- **Behavior-Based Targeting:** Prioritize customers whose
  existing consumption habits align with the type of coupon
  being offered.

- **Bar Coupon Campaigns:** Focus on frequent bar visitors,
  as this group demonstrated the highest observed acceptance
  rate.

- **Coffee House Coupon Campaigns:** Consider targeting younger
  customers with lower annual incomes and evaluate whether
  this improves campaign performance.

- **Campaign Optimization:** Avoid relying heavily on
  characteristics that demonstrate little observed association
  with coupon acceptance, such as the presence of children
  for Coffee House coupons.
  
  ## Limitations

The following limitations should be considered when
interpreting the findings:

- Missing values in selected columns were imputed during
  data cleaning, which may influence the observed results.
- The `1~3` bar visit frequency category was used as an
  approximation for visiting bars more than once a month.
- Passenger conditions excluding children also include
  drivers travelling alone.


## Conclusion

The analysis suggests that customers are more likely to accept
coupons when the promotional offers align with their existing
consumer behavior and lifestyle preferences.

Bar visit frequency emerged as the clearest individual
indicator of Bar coupon acceptance, while a combination of
younger age and lower annual income showed a modest positive
association with Coffee House coupon acceptance.

Overall, a targeted coupon distribution strategy based on
existing consumer behavior, supplemented by demographic and
situational characteristics, may improve coupon acceptance
rates and promotional campaign effectiveness.
