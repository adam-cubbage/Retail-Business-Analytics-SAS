# Clothing Retail Business Analytics (SAS)

Graduate-level academic portfolio project for MIS543 — Enterprise Performance Management at Colorado State University Global, dated June 2, 2025.

## Overview

This project applies descriptive statistics, hypothesis testing and regression to transaction-level and customer-level clothing retail data to inform inventory, promotions and customer engagement decisions. The work was conducted in SAS OnDemand for Academics (SAS Studio).

- [Complete academic report](docs/Academic_Report.md) — original report in Markdown, with all 36 figure references and recovered images.
- [SAS results and code screenshots](results/) — historical evidence from the academic submission.

## Datasets

| Assignment-provided dataset | Observations | Variables |
|---|---:|---:|
| Clothing_Store_Orders | 254 | 12 |
| Clothing_Store_Sales | 28,799 | 29 |

## Business questions and methods

| Question | Method | Historical reported result |
|---|---|---|
| Do mean gross sales differ across categories? | One-way ANOVA, Levene's test, Welch's ANOVA, Tukey–Kramer comparisons | Welch F = 9.54, p < 0.0001 |
| Does discount percentage predict quantity ordered? | Simple linear regression | R² = 0.1414; positive slope; p < 0.0001 |
| Does mean spend per visit differ by credit card use? | Independent-samples t-test (including Satterthwaite unequal-variance test) | Mean spending 120.4 vs. 109.4; p < 0.0001 |
| Is credit card use associated with store visit frequency? | Spearman rank-order correlation | ρ = 0.41491; p < 0.0001 |

These results are reported in the original submission and are not newly reproduced. Associations do not establish causation; statistical significance is not equivalent to predictive accuracy or business impact.

## Selected original outputs

### Discount and order quantity

![SAS regression fit plot](results/figure_25.png)

### Visit frequency by credit card use

![SAS visit frequency bar chart](results/figure_36.png)

## Skills demonstrated

SAS Studio · Statistical analysis · Data visualization · Hypothesis testing · Regression · Business analytics · Research documentation

## Academic context and data availability

This repository presents historical academic work, not a commercial engagement or production deployment. The source datasets were provided with the course assignment; their redistribution rights have not been established, so no raw datasets are included. Standalone SAS scripts and source data were not supplied for this release; code is documented through screenshots. The original report is preserved in substance, including its original interpretations and references. No new statistical analysis or independent reproduction was performed.

The report contains the academic references, including SAS documentation and course assignment attribution. Instructor feedback and original annotated submission remain in the private archive.
