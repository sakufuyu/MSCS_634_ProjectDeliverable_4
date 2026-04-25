# MSCS_634_ProjectDeliverable_4
# Final Project: Student Performance Data Mining Analysis

## Dataset
I used the `student-por.csv` file from the Student Performance dataset.

This dataset includes student background information, family information, study habits, and academic grades.

I selected this dataset because it meets the project requirements, includes both numeric and categorical features, and supports regression, classification, clustering, and association rule mining.

## Project Steps
This final project combined all earlier deliverables into one workflow:

1. Data preparation and cleaning
2. Exploratory data analysis (EDA)
3. Feature engineering
4. Regression modeling
5. Classification modeling and hyperparameter tuning
6. Clustering
7. Association rule mining
8. Final insights, recommendations, and ethical considerations

## Data Preparation
I checked the dataset for missing values, duplicate rows, invalid values, and possible outliers.

The dataset was already fairly clean, so only light preprocessing was needed.
I also converted selected columns to numeric type and reviewed high absence values as possible outliers.

## Exploratory Data Analysis and Feature Engineering
The EDA showed that:
- `G1` and `G2` were strongly related to `G3`
- study time may have a positive relationship with final grade
- failures and absences may be linked to lower final grades

I also created a new feature called `avg_grade`, which is the average of `G1` and `G2`.

## Regression Results
I compared:
- Linear Regression
- Ridge Regression

### Test Results
- **Linear Regression**
  - R² = 1.000000
  - MSE = 0.000000
  - RMSE = 0.000000

- **Ridge Regression**
  - R² = 0.999510
  - MSE = 0.005659
  - RMSE = 0.075230

### Cross-Validation Results
- **Linear Regression**
  - Mean R² = 1.000000
  - Std R² = 0.000000

- **Ridge Regression**
  - Mean R² = 0.999395
  - Std R² = 0.000204

Linear Regression performed best in this final notebook.

## Classification Results
I converted final grade into a binary target:
- pass = 1 if `G3 >= 10`
- fail = 0 if `G3 < 10`

I compared:
- Logistic Regression
- Decision Tree
- Tuned Decision Tree

### Results
- **Logistic Regression**
  - Accuracy = 0.930769
  - F1 Score = 0.959641

- **Decision Tree**
  - Accuracy = 0.961538
  - F1 Score = 0.977169

- **Tuned Decision Tree**
  - Accuracy = 0.976923
  - F1 Score = 0.986175

The tuned Decision Tree performed best overall.

## Hyperparameter Tuning
I tuned the Decision Tree model using GridSearchCV.

### Best Parameters
- max_depth = 5
- min_samples_leaf = 1
- min_samples_split = 10

### Best CV F1 Score
- 0.990803

Hyperparameter tuning improved the Decision Tree and produced the best classification performance.

## Clustering Results
I used K-Means with 3 clusters.

### Silhouette Score
- 0.262383

The cluster profiles suggested:
- one lower-performing group
- one middle-performing group
- one higher-performing group

This clustering may help identify which students need different levels of academic support.

## Association Rule Mining
I used Apriori to identify common patterns in categorized student data.

The rules suggested that higher study time, internet access, no past failures, and family support often appeared together with pass outcomes.

These patterns may help educators understand common success factors and support early intervention planning.

## Practical Recommendations
Based on the project findings, the following recommendations can be made:

- Monitor early grades because they are strong indicators of final performance
- Provide extra support for students with repeated failures or high absences
- Use student grouping strategies for targeted interventions
- Use discovered rule patterns to identify common combinations of academic risk and support factors

## Ethical Considerations
This project uses student-related data, so ethical issues are important.

- Student privacy should be protected
- Model results may reflect bias in family background or access to resources
- The models should be used as support tools, not as final decision tools
- Human judgment should always be included when interpreting results

## Final Summary
This project showed that student performance can be analyzed effectively using multiple data mining methods.

The final notebook found that:
- earlier grades were the strongest predictors of final performance
- Linear Regression performed best for regression in this notebook
- Tuned Decision Tree performed best for classification
- clustering revealed meaningful student groups
- association rules identified common patterns linked to pass outcomes