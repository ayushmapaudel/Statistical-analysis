⚕️ Healthcare Statistical Analysis Project: Foundational Tests
This repository contains Python code demonstrating the application of fundamental statistical tests on a synthetic healthcare dataset.

The project's primary goal is to practice using T-Test, ANOVA, and Chi-Square to derive actionable insights from patient data.

🛠️ Project Libraries
This analysis was performed in Python using the following key libraries:

pandas for data manipulation and creating contingency tables.

scipy.stats for running all inferential statistical tests.

seaborn / matplotlib for data visualization.

📊 Summary of Statistical Tests Performed
The project focused on three distinct types of statistical questions, each requiring a different test:

1. Independent Samples T-Test (Comparing 2 Group Means)
Feature	Description
Purpose	Compare the mean of a continuous variable between two groups.
Example Question	Is the Mean Billing Amount significantly different for Male vs. Female patients?
Variables	Continuous (Billing_Amount) vs. Categorical (2 Levels: Gender).

Export to Sheets
2. One-Way Analysis of Variance (ANOVA) (Comparing 3+ Group Means)
Feature	Description
Purpose	Compare the mean of a continuous variable across three or more groups.
Example Question	Is the Mean Billing Amount significantly different across the four types of Medical Conditions?
Variables	Continuous (Billing_Amount) vs. Categorical (3+ Levels: Medical_Condition).

Export to Sheets
3. Chi-Square Test of Independence (Association between Categorical Variables)
Feature	Description
Purpose	Determine if there is a statistically significant association between two categorical variables.
Example Question	Is a patient's Gender associated with (dependent on) their Chronic Condition status (Yes/No)?
Variables	Categorical (Gender) vs. Categorical (Chronic_Condition).

