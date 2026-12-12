# A/B Test Analysis: Landing Page

Statistical analysis of an A/B test to decide whether to launch a new landing page.

## Business problem
Does the new landing page convert better than the old one?

## Dataset
A/B Testing dataset from Kaggle (aadbutt), 294,478 rows.
Link: https://www.kaggle.com/datasets/aadbutt/ab-testing

## Tools
Python, pandas, statsmodels, Google Colab

## Method
1. Removed duplicate users and rows where group and landing page did not match.
2. Compared conversion rates between control and treatment.
3. Ran a two-proportion z-test.

## Results
- Control conversion rate: 11.81% (7,790 of 65,968 users)
- Treatment conversion rate: 18.03% (11,903 of 66,012 users)
- Absolute lift: +6.22 percentage points (95% CI approx. +5.8 to +6.6)
- Relative lift: +52.7%
- p-value: < 0.001

## Recommendation
The new landing page significantly outperforms the old one. I recommend launching it.

## Limitations
- The dataset appears to be simulated, so the effect size may be larger than in real-world tests.
- Only conversion rate was analysed; revenue per user and retention were not tested.
- Duplicate and mismatched rows were removed before analysis.

## Results
- Control conversion rate: 11.81% (7,790 of 65,968 users)
- Treatment conversion rate: 18.03% (11,903 of 66,012 users)
- Absolute lift: +6.22 percentage points (95% CI approx. +5.8 to +6.6)
- Relative lift: +52.7%
- p-value: < 0.001
- ![Conversion rate](conversion_chart.png)
