# 1. Exploratory Data Analysis
## 1. Data Sourcing
### 1. Introduction to EDA
* EDA is arguably the most important and revelatory step in any kind of data analysis.
### 2. Introduction
### 3. Public and Private Data
- A large amount of data collected by the government or other public agencies is made public for the purposes of research. Such data sets do not require special permission for access and are therefore called public data.
- private data is that which is sensitive to organisations and is thus not available in the public domain. Banking, telecom, retail, and media are some of the key private sectors that rely heavily on data to make decisions
### 4. Private Data
- While banks use data to make credit related decisions, telecoms use data to optimise plans for customers and predict customer churn. HR data analytics helps identify and predict employee behaviour.
- While retail data analytics helps drive decisions such as pricing and stocking, the media industry uses data extensively to target viewers better. Advertisers use data to identify best avenues for targeting customers, while journalists use data visualisation to aid information.
### 5. Public Data
- [Awesome Public Datasets on GitHub](https://github.com/caesar0301/awesome-public-datasets) contains a directory of sports data from tennis, cricket, football, basketball and other sports
### 6. Public Data Exercise
### 7. Summary
## 2. Data Cleaning
### 1. Introduction
### 2. Fixing Rows and Columns
- Checklist for Fixing Rows
  * Delete summary rows: Total, Subtotal rows
  * Delete incorrect rows: Header rows, Footer rows
  * Delete extra rows: Column number, indicators, Blank rows, Page No.
- Checklist for Fixing Columns
  * Merge columns for creating unique identifiers if needed: E.g. Merge State, City into Full address
  * Split columns for more data: Split address to get State and City to analyse each separately
  * Add column names: Add column names if missing
  * Rename columns consistently: Abbreviations, encoded columns
  * Delete columns: Delete unnecessary columns
  * Align misaligned columns: Dataset may have shifted columns
### 3. Missing Values
- **Set values as missing values**: Identify values that indicate missing data, and yet are not recognised by the software as such, e.g treat blank strings, "NA", "XX", "999", etc. as missing.
- **Adding is good, exaggerating is bad**: You should try to get information from reliable external sources as much as possible, but if you can’t, then it is better to keep missing values as such rather than exaggerating the existing rows/columns.
- **Delete rows, columns**: Rows could be deleted if the number of missing values are significant in number, as this would not impact the analysis. Columns could be removed if the missing values are quite significant in number.
- **Fill partial missing values using business judgement:** Missing time zone, century, etc. These values are easily identifiable.
### 4. Standardising Values
### 5. Invalid Values
### 6. Filtering Data
### 7. Summary
## 3. Univariate Analysis
### 1. Introduction
### 2. Data Description
### 3. Unordered Categorical Variables - Univariate Analysis
### 4. Ordered Categorical Variables - Univariate Analysis
### 5. Quantitative Variables - Univariate Analysis
### 6. Quantitative Variables - Summary Metrics
### 7. Summary
## 4. Segmented Univariate
### 1. Introduction
### 2. Introduction to Segmented Univariate Analysis
### 3. Basis of Segmentation
### 4. Quick way of Segmentation
### 5. Comparison of Averages
### 6. Comparison of Other Metrics
## 5. Bivariate Analysis
### 1. Introduction
### 2. Bivariate Analysis on Continuous Variables
### 3. Business Problems Involving Correlation
### 4. Bivariate Analysis on Categorical variables
### .5. Summary
## 6. Derived Metrics
### 1. Introduction
### 2. What are Derived Metrics ?
### 3. Types of Derived Metrics : Type Driven Metrics
### 4. Types of Derived Metrics: Business Driven Metrics
### 5. Types of Derived Metrics: Data Driven Metrics
### 6. Summary
# 2. Inferential Statistics
## 1. Basics of Probability
### 1. Introduction: Inferential Statistics
### 2. Introduction: Basics of Probability
### 3. Random Variables
### 4. Probability Distributions - I
### 5. Probability Distributions - II
### 6. Expected Value - I
### 7. Expected Value - II
### 8. Summary
## 2. Discrete Probability Distributions
### 1. Introduction: Discrete Probability Distributions
### 2. Probability Without Experiment - I
### 3. Probability Without Experiment - II
### 4. Binomial Distribution
### 5. Cumulative Probability
### 6. Summary
## 3. Continuous Probability Distributions
### 1. Introduction: Continuous Probability Distributions
### 2. Probability Density Functions - I
### 3. Probability Density Functions - II
### 4. Normal Distribution
### 5. Standard Normal Distribution
### 6. Summary
## 4. Central Limit Theorem
### 1. Introduction: Central Limit Theorem
### 2. Samples
### 3. Sampling Distributions
### 4. Properties of Sampling Distributions
### 5. Central Limit Theorem
### 6. Summary
### 7. Estimating Mean using CLT
### 8. Confident Interval - Example
### 9. Summary
## 5. Applications of Sampling Methods
### 1. Introduction
### 2. Types f Sampling Methods
### 3. Uses of Sampling in Market Research
### 4. Uses of Sampling in Marketing Campaigns
### 5. Uses of Sampling in Pilot Testing
### 6. Uses of Sampling in Quality Control
# 3. Hypothesis Testing
## 1. Concepts of Hypothesis Testing - I
### 1. Introduction
### 2. Understanding Hypothesis Testing
### 3. Null and Alternate Hypotheses
### 4. Making a Decision
### 5. Critical Value Method
### 6. Critical Value Method - Examples
### 7. Summary
## 2. Concepts of Hypothesis Testing - II
### 1. Introduction
### 2. P-value Method
### 3. P-value Method - Examples
### 4. Types of Errors
### 5. Summary
## 3. Industry Demonstration of Hypothesis Testing
### 1. Introduction
### 2. T Distribution
### 3. Two-Sample Mean Test
### 4. Two-Sample Proportion Test
### 5. A/B Testing Demonstration
### 6. Hypothesis testing in Python
### 7. Industry Relevance
### 8. Summary
