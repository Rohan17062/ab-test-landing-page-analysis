# A/B Test Analysis:Landing Page Conversion Impact

## Project Overview
This project analyzes the impact of a newly designed landing page on user conversion rate using A/B testing methodology.
The objective was to determine whether the new landing page leads to a statistically and practically significant improvement
in conversion rate compared to the existing landing page.This project simulates a real-world product experiment and 
demonstrates how statistical inference is applied in business decision-making.
Dataset Link : https://www.kaggle.com/datasets/marwandiab/ecommerce-website-analyze-ab-test-project?resource=download

## Business Problem
The company introduced a new landing page and wanted to answer the following question:
Should the new landing page replace the existing one based on its impact on user conversion rate?
The decision required statistical validation rather than relying on raw conversion differences.

## Tools & Technologies
SQL – Data cleaning and aggregation
Python (Statsmodels,NumPy) – Hypothesis testing and statistical analysis
Matplotlib – Data visualization
Google Colab – Analysis environment

## Methodology

1.) Data Preparation
Removed mismatched control-treatment assignments
Eliminated duplicate user entries
Validated experimental integrity

2.) KPI Calculation
Computed conversion rates for control and treatment groups
Measured absolute and relative lift

3.) Hypothesis Testing
Conducted a two-proportion z-test
Null Hypothesis (H₀) : Conversion rates are equal
Alternative Hypothesis (H₁) : Conversion rates are different

4.) Confidence Interval
Calculated 95% confidence interval for the difference in conversion rates
Assessed statistical uncertainty and plausible effect range

5.) Country-Level Segmentation
Analyzed conversion performance across US,CA and UK
Conducted separate hypothesis tests per country
Applied Bonferroni correction for multiple comparisons

6.) Statistical Power & Minimum Detectable Effect (MDE)
Calculated MDE to evaluate experiment sensitivity
Assessed whether the experiment was capable of detecting small effects

## Key Results
Observed difference in conversion rate : 0.16%
P-value : 0.19 (not statistically significant)
95% Confidence Interval : Included 0
Country-level analysis : No statistically significant differences
Minimum Detectable Effect (MDE) : ~0.34%

## Interpretation
The observed difference between the control and treatment groups was small and not statistically significant.
The experiment was powered to detect differences of approximately 0.34% or larger.Since the observed effect (0.16%) was 
below this threshold,any true impact of the new landing page is likely very small.
Country-level segmentation also did not reveal statistically significant differences.

## Final Conclusion
Based on the statistical analysis:
There is insufficient evidence to conclude that the new landing page significantly improves conversion rate.
The observed effect size is small and within the range of sampling variability.
From a conversion rate perspective,there is no strong justification to replace the existing landing page.

## Skills Demonstrated
Experimental design validation
Hypothesis testing (two-proportion z-test)
Confidence interval estimation
Multiple testing correction
Statistical power and MDE analysis
Business interpretation of statistical results

## Project Significance
This project demonstrates how statistical methods are applied in real-world A/B testing to guide product decisions.
It highlights the importance of distinguishing between statistical significance and practical significance 
when evaluating experimental results.
