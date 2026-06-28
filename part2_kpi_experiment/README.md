# KPI Framework, Experiment Analysis and Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign to improve early user engagement and increase paid conversions.

Users were randomly assigned into two groups:

* **Control Group:** Existing onboarding experience.
* **Treatment Group:** New onboarding campaign.

The objective of this analysis was to determine whether the Treatment experience should be rolled out to all users based on experimental evidence and business guardrails.

---

## Dataset Description

The analysis uses the file:

`data/campaign_experiment_data.xlsx`

The dataset contains user-level observations for both Control and Treatment groups and includes information such as:

* Experiment group
* Landing page visits
* Trial starts
* Onboarding completion
* Paid conversions
* Revenue
* Refund requests
* Support tickets
* Engagement scores
* Days to convert
* Region
* Device type
* Traffic source
* Plan type

After removing duplicate user IDs, the final dataset contained **1,400 unique users**.

---

## North Star Metric

### Selected Metric

**30-Day Paid Conversion Rate**

This metric was selected because it directly measures whether the onboarding experience successfully converts users into paying customers and therefore has the strongest connection to business growth.

Supporting metrics were used to diagnose funnel performance and monitor operational risks.

---

## KPI Tree Summary

The North Star metric was decomposed into three primary drivers:

### 1. Top-of-Funnel Conversion Velocity

* Landing Page Visit Rate
* Trial Registration Rate

### 2. Product Engagement and Onboarding Quality

* Onboarding Completion Rate
* Engagement Score

### 3. Commercial Intent and Value Realization

* Paywall Exposure
* Average Days to Convert

Three guardrail metrics were used to monitor business risk:

* Refund Rate
* Support Ticket Rate
* Average Revenue Per User (ARPU)

The complete KPI tree is available in:

* `outputs/kpi_tree.png`
* `screenshots/kpi_tree_preview.png`

---

## Data Cleaning and Preparation

Data quality checks and preparation were performed using **Microsoft Excel** before conducting the experiment analysis.

### Missing Value Handling

Missing values were identified in the **Device Type** and **Traffic Source** columns. Instead of deleting records, an **Unknown** category was created to preserve all observations.

The following formula was used:

```excel
=IF(E2="","Unknown",E2)
```

The same approach was applied to the Traffic Source column.

Blank values in numerical columns such as **engagement_score** and **days_to_convert** were retained because they represent valid business situations and excluding them prevented distortion of averages.

### Group Count Validation

The number of users in each experiment group was verified using:

```excel
=COUNTIF(group_range,"Control")
=COUNTIF(group_range,"Treatment")
```

The resulting counts showed a balanced distribution between Control and Treatment groups, indicating that the random assignment process functioned correctly.

### Duplicate User Validation

Duplicate user IDs were identified and removed using Excel's **Remove Duplicates** feature.

A total of **8 duplicate records** were removed, resulting in a final dataset containing **1,400 unique users**.

### Binary Variable Validation

The binary columns **converted_to_paid** and **refund_requested** were validated to ensure they contained only 0 and 1 values.

The following formula was used:

```excel
=COUNTIFS(range,"<>0",range,"<>1")
```

No invalid values were detected.

### Revenue Validation

Revenue values were reviewed using:

```excel
=MIN(revenue_range)
=MAX(revenue_range)
```

No unrealistic values were observed, therefore all revenue records were retained.

### Segment Distribution Check

Region, Device Type, and Traffic Source distributions were compared across Control and Treatment groups using `COUNTIFS()` formulas and PivotTables.

No major imbalance was observed, suggesting that the experiment groups were reasonably comparable.

Overall, no material data quality issues were identified, and the dataset was considered suitable for statistical analysis.

---

## Experiment Analysis Approach

Analysis was performed in **Microsoft Excel** and summarized in `outputs/experiment_summary.xlsx`.

The analysis was performed in Microsoft Excel using:

- COUNTIF()
- COUNTIFS()
- AVERAGEIFS()
- Pivot Tables
- Excel Data Analysis ToolPak
- Two-Sample t-Test Assuming Unequal Variances

Control and Treatment groups were compared across the following metrics:

* User Count
* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate
* Paid Conversion Rate
* Average Revenue Per User (ARPU)
* Average Revenue Per Converted User
* Refund Rate
* Support Ticket Rate
* Average Engagement Score
* Average Days to Convert

The calculations were performed using Excel functions such as:

```excel
=COUNTIFS()
=SUMIFS()
=AVERAGEIFS()
```
Conversion and rate metrics were calculated as:

```excel
Rate = Metric Count ÷ Total Users
```

Average Revenue Per User was calculated as:

```excel
Total Revenue ÷ Total Users
```

Average Revenue Per Converted User was calculated as:

```excel
Total Revenue ÷ Number of Converted Users
```

Segment-level analysis was also performed for:

* Region
* Device Type
* Traffic Source

PivotTables were used to compare the performance of Control and Treatment groups across these segments and identify whether the treatment effect remained consistent among different customer categories.

## Hypothesis Test Summary

A one-tailed two-sample t-test assuming unequal variances (Welch's t-test) was performed on the 30-Day Paid Conversion Rate.

### Hypotheses

**H₀:** There is no difference in paid conversion rates between the Control and Treatment groups.

**H₁:** The Treatment group achieves a higher paid conversion rate.

### Results

| Metric               | Control | Treatment |
| -------------------- | ------: | --------: |
| Paid Conversion Rate |   3.19% |     7.04% |

* t-statistic = 3.29
* One-tail p-value = 0.00051
* Significance level = 0.05

Since the p-value was below 0.05, the null hypothesis was rejected.

The Treatment group demonstrated a statistically significant improvement in conversion performance.

---

## Guardrail Metrics Considered

The following guardrail metrics were evaluated:

### Refund Rate

Increased slightly from 0.00% to 0.42%, but remained at a low level.

### Support Ticket Rate

Increased from 14.78% to 24.79%, indicating additional operational burden.

### Engagement Score

Improved from 57.03 to 62.94, indicating stronger product adoption.

### Average Days to Convert

Decreased from 8.86 days to 6.40 days, suggesting faster value realization.

### Revenue Quality

Average revenue per user increased slightly, although revenue per converted customer declined.

---

## Key Business Insights

1. The Treatment onboarding flow increased paid conversion from 3.19% to 7.04%.
2. User engagement improved significantly under the Treatment experience.
3. Users converted faster under the Treatment experience.
4. Support ticket volume increased and should be monitored post-launch.
5. Revenue quality remained broadly stable, although revenue per converted customer declined.
6. Treatment outperformed Control across regions and device types.

## Final Recommendation

### Launch with Continued Monitoring

The Treatment group delivered a statistically significant increase in the 30-Day Paid Conversion Rate and improved early user engagement.

Although support ticket volume increased and revenue per converted customer declined, the benefits of the new onboarding campaign outweigh the associated risks.

Continued monitoring of support tickets, refund rates, and revenue quality is recommended after deployment.

---

## Assumptions and Limitations

* The analysis is based on a single experiment.
* Results represent short-term behavior only.
* Long-term retention and customer lifetime value were not evaluated.
* Segment-level performance may change over time.
* The Unknown category was introduced for missing Device Type and Traffic Source values to preserve records.

---

## Screenshots Included

The repository includes the following screenshots:

| Screenshot                   | Purpose                            |
| ---------------------------- | ---------------------------------- |
| `summary_metrics.png`        | Control vs Treatment summary table |
| `hypothesis_test_output.png` | Evidence of hypothesis test output |
| `kpi_tree_preview.png`       | KPI tree visualization             |

---

## Repository Contents

* Dataset
* Experiment analysis workbook
* Hypothesis test notes
* KPI tree image
* Experiment summary workbook
* Recommendation memo
* Screenshots
* README documentation

## Conclusion

The new onboarding campaign generated a statistically significant increase in the 30-Day Paid Conversion Rate, improved user engagement, and reduced conversion time. Although support ticket volume increased and revenue per converted user declined, the overall business impact remains positive.

Based on the experimental evidence, the Treatment onboarding experience is recommended for production rollout with continued monitoring of support and revenue quality metrics.