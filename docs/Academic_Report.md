# Enterprise Performance Management Port Proj

**Module 8: Portfolio Project**

Adam S. Cubbage  
Colorado State University-Global  
25SB-MIS543-1: Enterprise Performance Management  
Dr. Morse  
June 2, 2025

> Original academic report converted from PDF to Markdown. Wording and reported results are retained; formatting and image placement are adapted for GitHub. Instructor annotations are excluded, and code screenshots are cropped to omit account/session information. No new statistical analysis was performed.

## Contents

- [0.0 Executive Summary](#00-executive-summary)
- [1.0 Introduction](#10-introduction)
  - [1.1 Project Overview](#11-project-overview)
- [2.0 Dataset Summaries](#20-dataset-summaries)
- [3.0 Descriptive Statistics](#30-descriptive-statistics)
- [4.0 Business Questions and Analysis Overview](#40-business-questions-and-analysis-overview)
  - [4.1 Q1: Product Categories – Store Orders](#41-q1-product-categories--store-orders)
  - [4.2 Q2: Discounts – Store Orders](#42-q2-discounts--store-orders)
  - [4.3 Q3: Credit Card Spend – Store Sales](#43-q3-credit-card-spend--store-sales)
  - [4.4 Q4: Credit Card Visits – Store Sales](#44-q4-credit-card-visits--store-sales)
- [5.0 Statistical Analysis](#50-statistical-analysis)
  - [5.1 Q1: Test Results – Product Categories (ANOVA)](#51-q1-test-results--product-categories-anova)
  - [5.2 Q2: Test Results – Discounts (Regression)](#52-q2-test-results--discounts-regression)
  - [5.3 Q3: Test Results – Credit Card Spend (t-test)](#53-q3-test-results--credit-card-spend-t-test)
  - [5.4 Q4: Test Results – Credit Card Visits (Spearman Rank-Order Correlation)](#54-q4-test-results--credit-card-visits-spearman-rank-order-correlation)
- [6.0 Recommendations](#60-recommendations)
- [7.0 Lessons Learned](#70-lessons-learned)
- [References](#references)
- [Appendix A: Dataset Summaries](#appendix-a-dataset-summaries)
- [Appendix B: Descriptive Statistics](#appendix-b-descriptive-statistics)
- [Appendix C: Store Orders – Test Results and Visuals](#appendix-c-store-orders--test-results-and-visuals)
- [Appendix D: Store Sales – Test Results and Visuals](#appendix-d-store-sales--test-results-and-visuals)

## 0.0 Executive Summary

This report presents the culmination of the Portfolio Milestone exercises, integrating business questions, hypotheses, and analytical results to support data-driven decision-making for a clothing retail outlet. The analysis was conducted using two datasets provided in the assignment (Morse, 2025):

- Clothing_Store_Orders: Transaction-level data comprising 254 observations across 12 variables.
- Clothing_Store_Sales: Customer-level data comprising 28,799 observations across 29 variables.

All analyses were performed in SAS OnDemand for Academics (SAS Institute, n.d.-a), following best practices from A Gentle Introduction to Statistics Using SAS Studio in the Cloud (Cody, n.d.), SAS Essentials: Mastering SAS for Data Analytics (Elliott & Woodward, n.d.), and official SAS programming documentation (SAS Institute, n.d.-b).

Key findings:

- Store Orders Q1: There is a statistically significant difference in average gross sales across at least one product category (H₁ supported).
- Store Orders Q2: Discount percentage is a statistically significant predictor of quantity ordered (H₁ supported).
- Store Sales Q3: There is a statistically significant difference in average spending per visit between credit card users and non-users (H₁ supported).
- Store Sales Q4: Credit card use is significantly associated with higher frequency of store visits (H₁ supported).

These results offer valuable insights into product category performance, the impact of discount strategies, and the purchasing behaviors of credit card users—informing strategic initiatives to improve profitability, customer engagement, and promotional effectiveness.

## 1.0 Introduction

This project applies enterprise performance management (EPM) techniques to analyze both transactional and customer-level data for a clothing retail outlet. The objective is to support data-driven decision-making through a structured, iterative process. Over the course of the Portfolio Milestones, the analysis evolved as follows:

- In Milestone 3, initial business questions were developed following a structural review of the datasets.
- In Milestone 5, those questions were refined, and appropriate statistical tests and visualization strategies were selected.
- In Milestone 7, descriptive and predictive analyses were conducted in SAS Studio, incorporating visualizations to support interpretation.

At each stage, instructor feedback was integrated to improve analytical rigor and alignment with business objectives. This final iteration synthesizes the entire process, presenting refined business questions, hypotheses, statistical results, and actionable insights in a cohesive report.

### 1.1 Project Overview

Throughout this project, screenshots have been captured to document each phase of the analytical process. Summary statistics for both datasets, initially explored in Module 3, are presented in Figures 1–4 of Appendix A. Descriptive statistics generated during the Module 7 analysis are shown in Figures 5–12 of Appendix B.

Screenshots related to the analysis of the Store Orders dataset, performed in both Module 7 and this final Portfolio Project, are included in Figures 13–25 of Appendix C. Similarly, analysis related to the Store Sales dataset is documented in Figures 26–34 of Appendix D.

The following sections present dataset summaries, descriptive and predictive statistics, business questions and hypotheses, test results, recommendations, and lessons learned throughout the project.

## 2.0 Dataset Summaries

Exploration of the transaction-level dataset named Clothing_Store_Orders (see Appendix A) revealed it contained 254 observations across 12 variables. The variables included in this analysis are as follows:

- gross_sale (continuous numeric): representing total sales amounts.
- category_id (categorical): identifies product category.
- discount (continuous numeric): record of the applied discount percentage.
- quantity (discrete numeric): indicates the number of units sold

Exploration of the customer-level dataset named Clothing_Store_Sales revealed it contained 28,799 observations across 29 variables. The variables used in this analysis were as follows:

- AVRG (continuous numeric): average spending per visit.
- CC_CARD (binary categorical): indicates credit card use (1 = Yes, 0 = No).
- FRE (discrete numeric): store visit frequency

The variables listed were selected for their relevance in answering the business questions that were initially developed in Module 3 Milestone.

## 3.0 Descriptive Statistics

Descriptive analysis of both datasets (see Appendix B) revealed patterns of strong right skewness and high kurtosis, indicating the presence of extreme values or outliers across multiple variables.

- Transaction quantities were generally small, with most orders containing low unit counts; however, some transactions involved significantly larger quantities.
- Gross sales values showed high variability. While most customers spent modest amounts per transaction, a few made exceptionally large purchases.
- Customer visit frequency was also highly skewed: most customers visited only a few times, while a small subset exhibited very high visit frequency.
- Discounts were typically low or not applied, but a few transactions featured high discount rates, up to 25%, contributing to distribution skew.
- Product category usage varied widely. The most common categories were Category 1 (20.08%) and Category 4 (17.32%), while Categories 2 (7.87%), 5 (8.66%), and 6 (8.66%) were underrepresented.
- In terms of credit card usage, non-credit card users made up 61.70% of the customer base, while credit card users represented 38.30%.

These findings highlight important data characteristics and provide foundational insight into the statistical tests conducted in later sections of the project.

## 4.0 Business Questions and Analysis Overview

This section presents the refined business questions and associated analytical methods. Questions 1 (Q1) and 2 (Q2), focused on product category performance and discount impact, were developed using the Clothing_Store_Orders dataset. Questions 3 (Q3) and 4 (Q4), which explore credit card usage in relation to spending and visit frequency, were derived from the Clothing_Store_Sales dataset. Each question aligns with the organization’s strategic goals and is supported by hypotheses tested using appropriate statistical techniques.

### 4.1 Q1: Product Categories – Store Orders

- Dataset: Clothing_Store_Orders
    - Variables:
        - gross_sale (dependent variable – continuous)
        - category_id (independent variable – categorical)
- Business Question:
    - Is there a significant difference in average gross sales across product categories?
- Null Hypothesis (H₀):
    - There is no statistically significant difference in average gross sales across product categories.
- Alternate Hypothesis (H₁):
    - There is a statistically significant difference in average. gross sales across at least one product category.
- Test Type: One-Way ANOVA
    - Rationale: Comparing the mean gross sales across multiple product categories to determine if significant differences exist.
- Visualization: LS-Means Plot and Tukey-Kramer Comparisons Plot
    - Rationale: Displays least squares means of gross sales by category and highlight statistically significant differences across categories.

### 4.2 Q2: Discounts – Store Orders

- Dataset: Clothing_Store_Orders
    - Variables:
        - quantity (dependent variable – discrete numeric)
        - Discount (independent variable – continuous)
- Business Question:
    - Can discount percentage be used to predict quantity ordered?
- Null Hypothesis (H₀):
    - Discount percentage is not a statistically significant predictor of quantity ordered.
- Alternate Hypothesis (H₁):
    - Discount percentage is a statistically significant predictor of quantity ordered.
- Test Type: Simple Linear Regression
    - Rationale: Determine if Discount percentage (independent) can be used to predict Quantity (dependent).
- Visualization: Scatterplot
    - Rationale: Display the direction and strength of the linear relationship between Discount percentage and Quantity ordered.

### 4.3 Q3: Credit Card Spend – Store Sales

- Dataset: Clothing_Store_Sales
    - Variables:
        - AVRG (dependent variable – continuous, average spending per visit)
        - CC_CARD (independent variable – binary categorical: 1 = Yes, 0 = No)
- Business Question:
    - Are credit card users associated with a statistically significant difference in average spending per visit compared to non-users?
- Null Hypothesis (H₀):
    - There is no statistically significant difference in average spending per visit between credit card users and non-users.
- Alternate Hypothesis (H₁):
    - There is a statistically significant difference in average spending per visit between credit card users and non-users.
- Test Type: Independent Samples t-test
    - Rationale: Compare mean spending per visit and distribution between credit card users and non-users to determine statistical significance.
- Visualization: Confidence Interval Plot and Normal Q-Q Plots
    - Rationale: Display the positive monotonic relationship between credit card use and visit frequency using a scatter plot with prediction ellipse. Use boxplot to compare visit distributions between user groups.

### 4.4 Q4: Credit Card Visits – Store Sales

- Dataset: Clothing_Store_Sales
    - Variables:
        - FRE (dependent variable – discrete numeric, visit frequency
        - CC_CARD ((independent variable – binary categorical: 1 = Yes, 0 = No)
- Business Question:
    - Is credit card usage associated with more frequent store visits?
- Null Hypothesis (H₀):
    - No statistically significant correlation between credit card use and frequency of store visits.
- Alternate Hypothesis (H₁):
    - There is a statistically significant correlation between credit card use and frequency of store visits.
- Test Type: Correlation Analysis (Spearman’s Rank-Order)
    - Determine the strength and direction of a relationship (monotonic) between a credit card use (binary) variable (credit card usage) and store visit frequency (continuous with non-normal distribution).
- Visualization: Boxplot and Barchart
    - Rationale: Display scatter plot with prediction ellipse to illustrate positive monotonic relationship between credit card use and visit frequency and Boxplot to compare visit distributions between user groups.

## 5.0 Statistical Analysis

This section summarizes the results of the statistical tests conducted to evaluate each business question, using the methods described in the previous section. Analyses for Questions 1 and 2, based on the Clothing_Store_Orders dataset, are documented in Appendix C, while analyses for Questions 3 and 4, based on the Clothing_Store_Sales dataset, are provided in Appendix D. Each test includes relevant visualizations and interpretations aligned with the stated hypotheses.

### 5.1 Q1: Test Results – Product Categories (ANOVA)

The results of the One-Way ANOVA conducted to evaluate differences in average gross sales across product categories are summarized in Figures 13–19 of Appendix C. The findings are as follows:

- Hypothesis Supported:
    - There is a statistically significant difference in average gross sales across at least one product category (H₁ supported).
- Supporting Results:
    - ANOVA Table Summary (Figure 14):
        - F = 4.72, p &lt; 0.0001
        - R² = 0.1183
        - Interpretation: Product category explains approximately 11.83% of the variation in gross sales.
    - Levene’s Test for Homogeneity of Variance (Figure 16):
        - p = 0.0020
        - Interpretation: Variances are unequal across groups; assumption of homogeneity violated
    - Welche’s ANOVA
        - F = 9.54, p &lt; 0.0001
        - Interpretation: Even after correcting for unequal variances, gross sales differ significantly across product categories.
        - Highest Mean Gross Sales (Figure 17-18): Category 3 (748.64), Category 6 (677.56), Category 4 (620.44), Category 7 (593.59), Category 8 (489.82)
        - Lowest Mean Gross Sales: Category 5 (209.47), Category 1 (274.86), Category 2 (304.66)
    - Tukey-Kramer Pairwise Comparison (Figure 19):
        - Statistically Significant Differences:
            - 1 vs 3 = 0.0014
            - 1 vs 4 = 0.0287
            - 1 vs 6 = 0.0509 (close to threshold)
            - 3 vs 5 = 0.0047
    - Visual Interpretations (Figure 15):
        - LS-Means for category_id:
            - Confirms that Categories 3, 4, 6, 7, and 8 consistently outperform Categories 1, 2, and 5 in terms of gross sales.
        - Gross_sale Comparisons for category_id
            - Visualizes significant differences between:
                - 1 vs 3
                - 1 vs 4
                - 3 vs 5
- Recommendations:
    - Focusing inventory and promotional efforts on high-performing product categories (3, 4, 6, 7, and 8).
    - Reevaluating or restructuring underperforming categories (1, 2, and 5) to optimize profitability.

### 5.2 Q2: Test Results – Discounts (Regression)

This section presents the results of a simple linear regression used to evaluate whether discount percentage can be used to predict quantity ordered. The test results are documented in Figures 20–25 of Appendix C.

- Hypothesis Supported:
    - Discount percentage is a statistically significant predictor of quantity ordered (H₁ supported).
- Supporting Results:
    - Regression ANOVA TABLE (Figure 21):
        - F = 41.49, p &lt; 0.0001
        - R² = 0.1414, Adjusted R² = 0.1380
        - Interpretation: Discount percentage explains approximately 14.14% of the variance in quantity.
    - Parameter Estimates:
        - Intercept = 20.49888, p &lt; 0.0001
        - Discount = 64.67003, p &lt; 0.0001
        - Interpretation: For every unit increase in discount, quantity increases by approximately 64.67003 units. In practical terms, a 1% increase in discount predicts an increase of 0.6467003 in quantity.
    - Visual Interpretations (Figure 22-25):
        - Fit Diagnostics (Figure 23):
            - Most observed values cluster near the line of perfect prediction, indicating a generally positive linear relationship.
            - There is a visible vertical spread, showing some overprediction and underprediction.
            - Residuals appear approximately normally distributed, with slight left skewness.
            - No extreme outliers or overly influential observations were detected.
            - Conclusion: The regression model is stable and assumptions are reasonably met.
        - Residual for Quantity Plot (Figure 24):
            - Residuals are relatively balanced across discount values, with most clustering near 0% discount (i.e., many transactions occurred without any discount).
        - Fit Plot for Quantity Plot (Figure 25):
            - The regression line has a positive slope, indicating that higher discounts are associated with higher quantities ordered.
            - Many data points fall outside the 95% confidence interval, most lie within the 95% prediction interval, indicating that the model performs adequately in forecasting outcomes within expected variability.
    - Overall Model Assessment
        - The model demonstrates moderate explanatory power with an R² of 0.1414.
        - Assumptions of normality and homoscedasticity are reasonably satisfied.
        - No high-leverage or problematic outliers were detected.
        - The model confirms a statistically and practically meaningful relationship between discount percentage and quantity ordered.
- Recommendation:
    - Consider strategic use of discounts to increase order volumes.

### 5.3 Q3: Test Results – Credit Card Spend (t-test)

This section presents the results of an independent samples t-test conducted to determine if average spending per visit (AVRG) differs significantly between credit card users (CC_CARD = 1) and non-users (CC_CARD = 0). Results are documented in Figures 26–30 of Appendix D.

- Hypothesis Supported:
    - There is a statistically significant difference in average spending per visit between credit card users and non-users (H₁ supported).
- Supporting Results
    - Tests for Normality (Figure 27)
        - p &lt; 0.01 for both groups (Kolmogorov-Smirnov, Cramer-von Mises, and Anderson-Darling tests)
        - Interpretation: AVRG is not normally distributed for either group. However, the large sample sizes (n &gt; 11,000 for both groups) support the use of the t-test based on the Central Limit Theorem.
    - T-test Output
        - Credit card users (CC_CARD = 1): Mean = 120.4, N = 11,031
        - Non-users (CC_CARD = 0): Mean = 109.4, N = 17,768
        - Mean Difference: -10.9943
        - t-values: –10.45 (Pooled), –10.23 (Satterthwaite)
        - p &lt; 0.0001 for both tests
        - Interpretation: Customers who use credit cards spend significantly more per visit than those who do not. In practical terms, credit card users spend approximately $11 more per visit.
    - 95% Confidence Intervals (Figure 28)
        - Pooled: –13.0570 to –8.9316
        - Satterthwaite: –13.1002 to –8.8884
        - Interpretation: Both confidence intervals fall entirely below zero, reinforcing that the difference is statistically significant.
    - Equality of Variances Test:
        - F = 1.19, p &lt; 0.0001
        - Interpretation: Variances between groups are unequal, validating the use of the Satterthwaite method.
    - Visual Interpretation:
        - Distribution and Boxplots of AVRG (Figure 29)
            - Both distributions are right-skewed.
            - Boxplots show the presence of outliers in both groups, which is typical of spending data.
        - Confidence Interval Plot of Mean AVRG Difference (Figure 30)
            - The confidence intervals do not include zero, visually confirming statistical significance of the mean difference.
        - Q-Q Plots of AVRG
            - Both groups show positive skew, with deviations from the normal line at the upper ends.
            - Interpretation: The data is not perfectly normal, but the pattern is expected and manageable with large samples.
- Recommendations:
    - Consider developing a store-branded credit card or forming partnerships with existing credit card providers to encourage usage. Additionally, explore exclusive in-store promotions or loyalty incentives for cardholders to capitalize on their higher spending behavior.

### 5.4 Q4: Test Results – Credit Card Visits (Spearman Rank-Order Correlation)

This section presents the results of a correlation analysis and visual inspection to evaluate whether credit card usage is associated with a higher frequency of store visits. Results are documented in Figures 31–36 of Appendix D.

- Hypothesis Supported:
    - There is a statistically significant correlation between credit card use and frequency of store visits.
- Supporting Results:
    - Spearman Correlation Output (Figure 32)
        - Spearman Correlation Coefficient = 0.41491
        - p-value &lt; 0.0001
        - Interpretation: A moderate, positive monotonic relationship exists between credit card use and visit frequency. Customers who use credit cards tend to visit the store more frequently than those who do not.
        - Note: The scatter plot in Figure 32 includes Pearson correlation inset statistics by default; while this does not invalidate the plot, it does not fully reflect the rank-based monotonic nature of Spearman’s method.
- Visual Interpretations (Figure 33-36)
    - Boxplot of Frequency of Store Visits by Credit Card Use (Figure 34)
        - Credit card users show a higher interquartile range (IQR) and median compared to non-users.
        - Greater variability and more extreme outliers are observed among credit card users.
    - Frequency of Store Visits by Credit Card Use Barchart
        - Credit card users average 7.9498685523 visits, while non-users average 3.2318775326 visits.
        - Interpretation: The notable difference in group means further supports the existence of a statistically significant association, consistent with the correlation analysis.
- Reccomendations:
    - These findings support the business case for implementing an in-store credit card program or partnering with a credit provider. Customers who use credit cards tend to be more engaged and visit more frequently.
    - Consider pairing this strategy with loyalty incentives or targeted promotions to further encourage visit frequency and customer retention.

## 6.0 Recommendations

- Focus on Top-Selling Categories:
    - Prioritize inventory and promotions for categories 3, 6, 4, 7, and 8, which showed significantly higher gross sales.
- Use Discounts Strategically:
    - Discounts were linked to increased quantity sold. Apply targeted discounts to boost volume without undermining profit margins.
- Introduce a Branded Credit Card:
    - Credit card users spent ~$11 more per visit and visited the store 4.72 times more on average than non-users. Launching a branded card with exclusive offers could drive both sales and customer retention.

## 7.0 Lessons Learned

This project and its preceding milestones emphasized the importance of crafting clear business questions and aligning hypotheses accordingly. It also underscored the need to select statistical tests and visualizations that match the data types, ensuring valid, interpretable results that support actionable, data-driven decision-making.

## References

Cody, R. (n.d.). A gentle introduction to statistics using SAS Studio in the cloud. SAS Institute. https://platform.virdocs.com/read/1951169

Morse, R. (2025, June). Module 8: Portfolio Project. 25SB-MIS543. Canvas Student.

SAS Institute. (n.d.-a). SAS 9.4 programming documentation. SAS Documentation. https://documentation.sas.com/doc/en/pgmsascdc/9.4_3.5/pgmsaswlcm/home.htm

SAS Institute. (n.d.-b). SAS OnDemand for Academics. https://welcome.oda.sas.com/

# Appendices

## Appendix A: Dataset Summaries

![Figure 1](../results/figure_01.png)

Figure 1. Dataset Summary – Clothing_Store_Orders Part I. Overview of dataset including number of observations and variables.

![Figure 2](../results/figure_02.png)

Figure 2. Dataset Summary – Clothing_Store_Orders Part II. Variable listing with names, types, lengths, and formats.

![Figure 3](../results/figure_03.png)

Figure 3. Dataset Summary – Clothing_Store_Sales Part I. Overview of dataset including number of observations and variables.

![Figure 4](../results/figure_04.png)

Figure 4. Dataset Summary – Clothing_Store_Sales Part II. Variable listing with names, types, lengths, and formats.

## Appendix B: Descriptive Statistics

![Figure 5](../results/figure_05.png)

Figure 5. Descriptive Statistics Code – Clothing_Store_Orders Part I. Code to compute summary statistics for Quantity, Gross_Sale, and Discount.

*Code screenshot cropped to omit account/session information.*

![Figure 6](../results/figure_06.png)

Figure 6. Descriptive Statistics Results – Clothing_Store_Orders Part I. Summary statistics output for Quantity, Gross_Sale, and Discount.

![Figure 7](../results/figure_07.png)

Figure 7. Descriptive Statistics Code – Clothing_Store_Orders Part II. Code to generate frequency table for Category_ID.

*Code screenshot cropped to omit account/session information.*

![Figure 8](../results/figure_08.png)

Figure 8. Descriptive Statistics Results – Clothing_Store_Orders Part III. Frequency distribution Category_ID.

![Figure 9](../results/figure_09.png)

Figure 9. Descriptive Statistics Code – Clothing_Store_Sales Part I. Code for computing AVRG and FRE by CC_CARD value.

*Code screenshot cropped to omit account/session information.*

![Figure 10](../results/figure_10.png)

Figure 10. Descriptive Statistics Results – Clothing_Store_Sales Part I. Summary statistics for AVRG and FRE by credit card usage.

![Figure 11](../results/figure_11.png)

Figure 11. Descriptive Statistics Code – Clothing_Store_Sales Part II. Code for one-way frequency table for CC_CARD.

*Code screenshot cropped to omit account/session information.*

![Figure 12](../results/figure_12.png)

Figure 12. Descriptive Statistics Results – Clothing_Store_Sales Part II. Frequency distribution of customers using vs. not using credit cards.

## Appendix C: Store Orders – Test Results and Visuals

![Figure 13](../results/figure_13.png)

Figure 13. Q1 Statistical Test Code – One-Way ANOVA. Code for ANOVA testing Gross_Sale differences across Category_ID.

*Code screenshot cropped to omit account/session information.*

![Figure 14](../results/figure_14.png)

Figure 14. Q1 Results Part I – One-Way ANOVA Output. Model summary including R- squared and F-test results.

![Figure 15](../results/figure_15.png)

Figure 15. Q1 Visual – Tukey-Kramer and LS-Means Plots. Plots showing statistically significant differences in Gross_Sale across product categories.

![Figure 16](../results/figure_16.png)

Figure 16. Q1 Results Part II – Levene’s Test and Welch’s ANOVA. Output for tests assessing variance equality and robust ANOVA.

![Figure 17](../results/figure_17.png)

Figure 17. Q1 Results Part III – Group Means Table. Means and standard deviations of Gross_Sale by Category_ID.

![Figure 18](../results/figure_18.png)

Figure 18. Q1 Results Part IV – Tukey-Kramer LS Means Table. Post hoc pairwise comparison of Gross_Sale across categories.

![Figure 19](../results/figure_19.png)

Figure 19. Q1 Results Part V – LS Means by Category_ID. Least Squares Means table summarizing category effects.

![Figure 20](../results/figure_20.png)

Figure 20. Q2 Regression Code – Predicting Quantity from Discount. Code to fit simple linear regression model with Discount as predictor.

*Code screenshot cropped to omit account/session information.*

![Figure 21](../results/figure_21.png)

Figure 21. Q2 Results Part I – Regression Model Summary. R-squared, ANOVA table, and parameter estimates for regression model.

![Figure 22](../results/figure_22.png)

Figure 22. Q2 Visual Part I – Observed vs. Predicted Plot. Graph comparing observed and predicted Quantity values.

![Figure 23](../results/figure_23.png)

Figure 23. Q2 Visual Part II – Regression Diagnostics Panel. Panel including residual plots, Q-Q plot, leverage, and Cook’s Distance.

![Figure 24](../results/figure_24.png)

Figure 24. Q2 Visual Part III – Residual Plot. Residuals plotted against Discount values.

![Figure 25](../results/figure_25.png)

Figure 25. Q2 Visual Part IV – Regression Fit Plot. Plot displaying regression line with confidence and prediction intervals.

## Appendix D: Store Sales – Test Results and Visuals

![Figure 26](../results/figure_26.png)

Figure 26. Q3 Test Code – Normality and T-Test for AVRG. Code to assess normality and perform t-test comparing AVRG by CC_CARD.

*Code screenshot cropped to omit account/session information.*

![Figure 27](../results/figure_27.png)

Figure 27. Q3 Results Part I – Normality Test Output. Kolmogorov-Smirnov, Cramer-von Mises, and Anderson-Darling test results.

![Figure 28](../results/figure_28.png)

Figure 28. Q3 Results Part II – Two-Sample T-Test. T-test results (Pooled and Satterthwaite) for AVRG by CC_CARD.

![Figure 29](../results/figure_29.png)

Figure 29. Q3 Visual Part I – Distribution and Boxplot of AVRG. Boxplot and histogram comparing AVRG across CC_CARD groups.

![Figure 30](../results/figure_30.png)

Figure 30. Q3 Visual Part II – Confidence Interval and Q-Q Plots for AVRG. Top: 95% confidence intervals for mean AVRG difference (Satterthwaite & Pooled). Bottom: Q-Q plots for AVRG by credit card use group.

![Figure 31](../results/figure_31.png)

Figure 31. Q4 Correlation Code – FRE and CC_CARD. Code for Spearman correlation test between FRE and CC_CARD.

*Code screenshot cropped to omit account/session information.*

![Figure 32](../results/figure_32.png)

Figure 32. Q4 Correlation Results – FRE and CC_CARD. Spearman correlation between CC_CARD and FRE with 95% prediction ellipse showing a positive monotonic trend.

![Figure 33](../results/figure_33.png)

Figure 33. Q4 Boxplot Code – FRE by CC_CARD. Code to generate boxplot for FRE by CC_CARD.

*Code screenshot cropped to omit account/session information.*

![Figure 34](../results/figure_34.png)

Figure 34. Q4 Visual – Boxplot of FRE by CC_CARD. Boxplot showing FRE differences between CC_CARD groups.

![Figure 35](../results/figure_35.png)

Figure 35. Q4 Barchart Code – FRE by CC_CARD. Code to generate barchart for FRE by CC_CARD.

*Code screenshot cropped to omit account/session information.*

![Figure 36](../results/figure_36.png)

Figure 36. Q4 Visual – Barchart of FRE by CC_CARD. Boxplot showing FRE differences between CC_CARD groups.
