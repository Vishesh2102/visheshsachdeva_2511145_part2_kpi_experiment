# Hypothesis Framing

## Metric Being Tested

**30-Day Paid Conversion Rate**

The primary metric selected for hypothesis testing is the 30-Day Paid Conversion Rate, defined as the percentage of users who convert from trial users to paying customers within their first 30 days. This metric serves as the experiment's North Star because it directly measures the effectiveness of the new onboarding campaign in driving monetization and business growth.

---

## Null Hypothesis (H₀)

There is no statistically significant difference in the 30-Day Paid Conversion Rate between the Control group and the Treatment group.

**H₀: μControl = μTreatment**

---

## Alternative Hypothesis (H₁)

The Treatment group exhibits a higher 30-Day Paid Conversion Rate than the Control group.

**H₁: μTreatment > μControl**

---

## Type of Test

**One-Tailed Two-Sample t-Test Assuming Unequal Variances (Welch's t-test)**

Since the purpose of the experiment is to determine whether the new onboarding campaign improves conversion performance, only an increase in conversion rate is relevant. Therefore, a one-tailed test was selected.

---

## Significance Level

**α = 0.05 (5%)**

Results are considered statistically significant if the p-value is less than 0.05.

---

## Reason for Choosing this Metric

The objective of the onboarding campaign is to increase the number of users who become paying customers. Therefore, the 30-Day Paid Conversion Rate is the most appropriate metric because it directly measures the desired business outcome.

Supporting metrics such as engagement score, refund rate, support ticket rate, and revenue quality provide additional context but are not the primary measures of success.

---

## Decision Rule

* If **p-value < 0.05**, reject the null hypothesis and conclude that the Treatment group significantly improves the 30-Day Paid Conversion Rate.
* If **p-value ≥ 0.05**, fail to reject the null hypothesis and conclude that the observed difference may be due to random variation.

---

## Interpretation Logic

Statistical significance alone is insufficient for making a rollout decision. Even if the Treatment group demonstrates a significant increase in conversion, guardrail metrics such as refund rate, support ticket rate, engagement score, average days to convert, and revenue quality must also remain stable or improve before recommending a full rollout.

---

## Connection to the Business Decision

The objective of the experiment is to determine whether the new onboarding campaign should be deployed to all users. The hypothesis test provides statistical evidence regarding whether the observed improvement in paid conversion is genuine or simply the result of sampling variation.

A statistically significant increase in conversion, combined with acceptable guardrail performance, would support a recommendation to launch the Treatment experience.

---

# A/B Test Analysis

## Test Inputs

| Item                         | Value                                                   |
| ---------------------------- | ------------------------------------------------------- |
| Metric Tested                | 30-Day Paid Conversion Rate                             |
| Test Used                    | One-Tailed Two-Sample t-Test Assuming Unequal Variances |
| Significance Level           | 0.05                                                    |
| Control Group Size           | 690 users                                               |
| Treatment Group Size         | 710 users                                               |
| Hypothesized Mean Difference | 0                                                       |

---

## Test Output

| Statistic            |          Value |
| -------------------- | -------------: |
| Mean (Control)       | 0.0319 (3.19%) |
| Mean (Treatment)     | 0.0704 (7.04%) |
| Variance (Control)   | 0.0309 (3.09%) |
| Variance (Treatment) | 0.0656 (6.56%) |
| Degrees of Freedom   |           1259 |
| t Statistic          |           3.29 |
| One-Tail p-value     |        0.00051 |
| Critical Value       |           1.65 |

---

## Hypothesis Test Result

Since **0.00051 < 0.05**, the null hypothesis is rejected.

The analysis provides statistically significant evidence that the Treatment group achieved a higher 30-Day Paid Conversion Rate than the Control group.

---

## Business Interpretation

The average paid conversion rate increased from **3.19%** in the Control group to **7.04%** in the Treatment group, representing more than a two-fold increase.

Because the p-value is substantially below the significance threshold, the observed improvement is unlikely to be due to random variation.

However, statistical significance alone is insufficient for making a rollout decision. Guardrail metrics such as refund rate, support ticket rate, engagement score, average days to convert, and revenue quality must also be considered before recommending a full deployment.

---

## Screenshot Evidence

Evidence of the Excel Data Analysis ToolPak output has been saved as:

`screenshots/hypothesis_test_output.png`
