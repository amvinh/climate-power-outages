# Severe Weather and Power Outage Duration in the United States
## Introduction
This project analyzes power outage data on major power outages across the United States from 2000 to 2016. An outage is considered a major outage if at least 50,000 customers served in that area are impacted, or the outage caused an unplanned firm load loss of at least 300 MW (Mukherjee et al., 2018). This project explores the relationship between outage cause and outage duration, specifically: **Do power outages caused by severe weather last longer on average than outages caused by other factors?** 

One of the main causes of power outages is severe weather events. Climate change is a prominent issue and influences daily life. Extreme weather events such as storms, heavy winds, flooding, and more are becoming more frequent and intense. People heavily rely on electricity in their everyday lives from communications to transportation to infrastructure. It is important to understand the relationship between outage duration and cause to improve electrical infrastructure. This project also aims to create a model that can predict the length of a power outage using information about geographic location, cause, climate region, and time of year. Being able to predict the duration of outages can allow for better preparation for utility companies or emergency responders as well as help people allocate resources more effectively. 

The dataset used in this project was obtained from Purdue University’s Laboratory for Advancing Sustainable Critical Infrastructure. It contains information on geographic location, regional climate, land-use characteristics, electricity consumption patterns, economic characteristics, duration, intensity, date, and more. The dataset has 1,534 rows which represent 1,534 power outages, and 57 columns with the information stated previously. However, this project will only use the following columns for data analysis:

| Column | Description |
|---|---|
| `YEAR` | Year in which the power outage occurred (2000–2016) |
| `MONTH` | Month in which the outage occurred (1–12, representing January–December) |
| `U.S._STATE` | U.S. state in which the power outage occurred |
| `CLIMATE.REGION` | U.S. climate region where the outage occurred, based on NOAA's climate-region classifications |
| `CAUSE.CATEGORY` | General cause of a major power outage, such as severe weather, intentional attack, or equipment failure |
| `OUTAGE.DURATION` | Total duration of the outage in minutes |
| `OUTAGE.START.DATE` | Date on which the outage began |
| `OUTAGE.START.TIME` | Time at which the outage began |
| `OUTAGE.RESTORATION.DATE` | Date on which power was restored |
| `OUTAGE.RESTORATION.TIME` | Time at which power was restored |

## Data Cleaning and Exploratory Data Analysis
### Data Cleaning
The original dataset has 1,534 rows and 57 columns. For neater visualizations and easier analyses, I cleaned the data to customize it to my personal research question. 

First, I converted the original Excel file into a CSV file to load the data into a DataFrame defined as `outages`. I used the sixth row as the header and skipped the remaining non-data rows. Then, I removed the unnecessary columns and kept only the columns listed above.

Afterward, I combined the date and time columns, `OUTAGE.START.DATE` and `OUTAGE.START.TIME` into one column: `OUTAGE.START` that contained one timestamp. I did the same for the `OUTAGE.RESTORATION.DATE` and `OUTAGE.RESTORATION.TIME` columns, combining into the column: `OUTAGE.RESTORATION`. The original date and time columns for both the start and restoration were then removed.

Next, I created two new columns in the DataFrame: `SEVERE.WEATHER` and `DURATION.HOURS`. The first column is a Boolean column which identifies if the outage was caused by severe weather (True) or caused by another factor (False). The second column converts the outage duration from minutes to hours for easier interpretation.

Lastly, I removed rows with missing, zero, or negative outage durations as they cannot be used to compare positive outage durations and may skew some of the future calculations. The resulting DataFrame contained 1,398 rows, and the first few rows are displayed below:

|   YEAR |   MONTH | U.S._STATE   | CLIMATE.REGION     | CAUSE.CATEGORY     |   OUTAGE.DURATION | OUTAGE.START        | OUTAGE.RESTORATION   | SEVERE.WEATHER   |   DURATION.HOURS |
|-------:|--------:|:-------------|:-------------------|:-------------------|------------------:|:--------------------|:---------------------|:-----------------|-----------------:|
|   2011 |       7 | Minnesota    | East North Central | severe weather     |              3060 | 2011-07-01 17:00:00 | 2011-07-03 20:00:00  | True             |       51         |
|   2014 |       5 | Minnesota    | East North Central | intentional attack |                 1 | 2014-05-11 18:38:00 | 2014-05-11 18:39:00  | False            |        0.0166667 |
|   2010 |      10 | Minnesota    | East North Central | severe weather     |              3000 | 2010-10-26 20:00:00 | 2010-10-28 22:00:00  | True             |       50         |
|   2012 |       6 | Minnesota    | East North Central | severe weather     |              2550 | 2012-06-19 04:30:00 | 2012-06-20 23:00:00  | True             |       42.5       |
|   2015 |       7 | Minnesota    | East North Central | severe weather     |              1740 | 2015-07-18 02:00:00 | 2015-07-19 07:00:00  | True             |       29         |

### Univariate Analysis
This univariate plot shows the distribution of power outage durations. I log-transformed the outage duration data since the data was heavily skewed right. The distribution is easier to visualize with a log scale, allowing viewers to better observe the large range of durations. Most outages had log values between 2 and 4 (approximately 100 and 10,000 minutes). There is a smaller peak at 0, indicating a large number of outages lasted only around a minute.

<div style="text-align: center; width: 100%;">
  <iframe
    src="/climate-power-outages/duration_distribution.html"
    width="900"
    height="550"
    style="display: block; margin: 0 auto; border: none; max-width: 100%;">
  </iframe>
</div>

### Bivariate Analysis
The first bivariate plot shows a line graph of outage duration each year for both severe-weather outages and outages caused by other factors. Average outage durations fluctuated from year to year for both cause groups. This graph displays how average outage duration has varied over time for both groups.

<div style="text-align: center; width: 100%;">
  <iframe
    src="/climate-power-outages/average_duration_by_year.html"
    width="900"
    height="550"
    style="display: block; margin: 0 auto; border: none; max-width: 100%;">
  </iframe>
</div>

The second bar chart compares the average duration of power outages caused by severe weather and outages caused by other factors. This is most relevant to the research question, to determine if the larger average for severe-weather outages is significantly greater than for outages caused by other factors.

<div style="text-align: center; width: 100%;">
  <iframe
    src="/climate-power-outages/average_duration_by_cause.html"
    width="900"
    height="550"
    style="display: block; margin: 0 auto; border: none; max-width: 100%;">
  </iframe>
</div>

### Interesting Aggregates
To further explore the relationship between outage cause and duration, I grouped outages into cause groups and calculated the mean and median duration, as well as the number of outages in each group. This table helps compare the typical outage duration by cause.

| SEVERE.WEATHER | Mean (minutes) | Median (minutes) | Count |
|---|---:|---:|---:|
| False | 1499.85 | 195 | 657 |
| True | 3899.71 | 2464 | 741 |

## Assessment of Missingness
### NMAR Analysis
The original dataset contains missing values in several columns. For example, in `OUTAGE.DURATION` there are 58 missing values. I believe this column is NMAR (Not Missing At Random) because the duration of an outage may influence whether or not that information is recorded. An example may be a longer power outage has difficulty documenting the restoration time because of the intense damage to the infrastructure. This can lead to longer outages having a higher chance of having missing data for durations. However, there is not enough information to determine whether the missingness is truly NMAR. More information about the process of recording outage durations, such as whether restoration times were estimated or confirmed, could help explain the missing data and potentially suggest that the data is MAR (Missing At Random). 
### Missingness Dependency
To investigate whether missing values in the `OUTAGE.DURATION` column were related to other variables, I conducted two permutation tests. The first test explores the `CAUSE.CATEGORY` column, and the second examines the `YEAR` column. For both the permutation tests, a significance level of 0.05 was used.

#### Missingness and Cause Category
**Null Hypothesis:** The distribution of power outage causes is the same for outages with missing durations and for outages without missing durations.

**Alternative Hypothesis:** The distribution of power outage causes differs between outages with missing durations and outages without missing durations.

The test statistic used for this permutation test was the Total Variation Distance (TVD) as the `CAUSE.CATEGORY` column contains categorical variables. I ran 10,000 simulations that shuffled the missingness labels and compared the simulated TVDs to the observed TVD. The observed TVD was **~0.252**. I then calculated the p-value by finding the proportion of simulated TVDs that were the same or more extreme than the observed TVD, yielding a p-value of **~0.001**. Since the p-value was less than the significance level, I rejected the null hypothesis. There was statistically significant evidence that the distributions between missing and nonmissing outages are different. This suggested that missing outage durations were related to the cause of the power outage, and that the data were not MCAR (Missing Completely At Random). The following graph compares the distribution of outage causes between outages with missing durations and those without missing durations.

<div style="text-align: center; width: 100%;">
  <iframe
    src="/climate-power-outages/dist_missing_by_cause.html"
    width="900"
    height="550"
    style="display: block; margin: 0 auto; border: none; max-width: 100%;">
  </iframe>
</div>

#### Missingness and Year
**Null Hypothesis:** The average year is the same for outages with missing durations and outages without missing durations.

**Alternative Hypothesis:** The average year is different for outages with missing durations and outages without missing durations.

After running the permutation test, simulated differences in means for the year 10,000 times, I calculated the p-value. The proportion of simulated differences that were the same or more extreme than the observed difference (p-value) was **0.6366**. The observed difference in means was **~0.249**. Since the p-value was greater than the significance level, I failed to reject the null hypothesis. There was not enough statistically significant evidence to conclude that the average year differed between outages with missing durations and outages without missing durations. 

## Hypothesis Testing
To explore my research question, I conducted another permutation test to determine whether power outages caused by severe weather lasted longer on average than outages caused by other factors. Since the power outage durations were heavily skewed, a permutation test allows for comparison of two groups without a normal distribution assumption.

**Null Hypothesis:** The distribution of outage durations is the same for power outages caused by severe weather and outages caused by other factors.

**Alternative Hypothesis:** The outages caused by severe weather have a higher mean duration than outages caused by other factors.

**Test Statistic:** Difference in mean duration (severe weather - other causes)

**Significance Level:** 0.05

I chose difference in means as the test statistic as the research question focuses on average duration between the two types of outages to see if severe-weather outages last longer. I conducted a permutation test by shuffling the cause labels 10,000 times and simulating differences in means. Calculating the proportion of simulated mean differences that were the same or more extreme than the observed, the resulting p-value was less than **0.0001**. The observed difference in mean durations was **~2399.86** minutes (~40 hours). Since the p-value was less than the significance level, I rejected the null hypothesis in favor of the alternative hypothesis: there was statistically significant evidence that the outages caused by severe weather last longer on average than outages caused by other factors. However, this does not support causality between severe weather and longer outages.

## Framing a Prediction Problem
For the prediction section of this project, I wanted to create a model that predicts power outage duration using information about the outage. This is a regression problem as I am predicting a numerical value. The response variable is `OUTAGE.DURATION` which is measured in minutes. The goal of the model is to predict the duration of an outage at the beginning of the outage using information such as the cause, geographic location, climate region, and time of year. A general assumption is that the cause of the outage has already been identified. I chose Root Mean Squared Error (RMSE) as my evaluation metric because it measures the differences between predicted and actual outage durations. I chose it over Mean Absolute Error (MAE) because RMSE penalizes large prediction errors more heavily, which is a good metric to ensure that the model doesn't significantly overestimate or underestimate duration times.

## Baseline Model
For the baseline model, I used multiple linear regression to predict the duration of a power outage. I selected three features from the original dataset that could impact an outage duration: 
- `CAUSE.CATEGORY`: A nominal categorical variable representing the general cause of the outage
- `CLIMATE.REGION`: A nominal categorical variable representing the climate region where the outage occurred
- `MONTH`: A numerical variable representing the month in which the outage occurred (1-12 representing January-December)
The model contains two nominal categorical features and one numerical feature. I used one-hot encoding for the categorical variables as the categories do not have a natural order/hierarchy. Additionally, I used imputation to replace missing categories with the most frequent category. For numerical values, I used imputation to replace the missing data with the median value. Then, I combined the preprocessing steps and linear regression model into a single scikit-learn Pipeline, training the model with 80% of the dataset and evaluating it on the remaining 20% of the data. The baseline model produced the following results:

| Evaluation Metric   |   RMSE (minutes) |
|:--------------------|-----------------:|
| Training RMSE       |          5137.35 |
| Testing RMSE        |          6934.03 |

These RMSE values show the performance of the model on the data it was trained on compared to new data. The higher testing RMSE indicates that the model performed better on the training data than on the unseen testing data. Overall, the baseline had relatively large prediction errors. This may be because power outage duration can be difficult to predict using only three features and more variables can influence the length of an outage. I would say this provides a moderately good baseline model for predicting but may be improved by adding more influential features.

## Final Model
To improve the baseline model, I used a Random Forest Regressor instead of multiple linear regression. I chose this model because it can better capture more complex relationships between power outage duration and other variables. I added two more features from the original dataset: `U.S._STATE` and `YEAR` for more specific information on location and timing of the outage. Additionally, I engineered two new features:
- **Summer:** A binary variable indicating whether an outage occurred in the summer (in the months June-August)
- **Winter:** A binary variable indicating whether an outage occurred in the winter (in the months December-February)
I chose these features because weather conditions and electricity demand can vary depending on the season, which can impact the duration of a power outage.

### Hyperparameter Tuning
I used `GridSearchCV` with 5-fold cross-validation to tune two hyperparameters:
- `max_depth`: Controls the maximum depth of each decision tree
- `min_samples_leaf`: Controls the minimum number of observations required in each leaf
I chose these particular hyperparameters because they are able to control the complexity of the model and can help minimize overfitting of the training data.

The best hyperparameters were `max_depth = 15` and `min_samples_leaf = 5`.

### Model Performance
I evaluated the final model using the same training and testing observations as the baseline model. The performance can be seen in the table below:

| Evaluation Metric   |   Baseline Model |   Final Model |
|:--------------------|-----------------:|--------------:|
| Training RMSE       |          5137.35 |       4460.2  |
| Testing RMSE        |          6934.03 |       6646.41 |

The final model had a training RMSE of 4,460.2 minutes and testing RMSE of 6,646.41 minutes. Compared to the baseline model, the final model improved its prediction accuracy by around 287.62 minutes (4.15%). However, the training RMSE was much lower than the testing RMSE, which indicates some overfitting of the training data. The high testing RMSE of the final model shows that the outage duration may still be difficult to predict even with the added features. However, the model did improve from the baseline.

## Fairness Analysis
For my fairness analysis, I wanted to determine if my final model predicts duration less accurately for outages caused by severe weather compared to outages caused by other factors. This is relevant to my original research question to determine the accuracy of the model for severe weather outages. 

I divided the testing data into two groups:
- **Group X:** Outages caused by severe weather
- **Group Y:** Outages caused by other factors

I used RMSE again as my evaluation metric as it works well for numerical values and penalizes larger errors more heavily.

**Null Hypothesis:** The prediction errors have the same distribution for outages caused by severe weather and outages caused by other factors.
**Alternative Hypothesis:** The model has a higher RMSE for outages caused by severe weather than outages caused by other factors.

**Test Statistic:** Difference in RMSE (severe weather - other causes)

**Significance Level:** 0.05

I conducted a permutation test by shuffling the severe-weather labels 10,000 times while keeping the actual and predicted durations the same. For each simulation, I calculated the difference inn RMSE between the two groups. I then calculated the p-value by finding the proportion of simulated differences that were at least as large as the observed difference. The results are shown below:

| Metric | Value |
|---|---:|
| Severe-weather RMSE (minutes) | 4279.04 |
| Other-causes RMSE (minutes) | 8220.47 |
| Observed difference (minutes) | -3941.43 |
| p-value | 0.8559 |

The model had a lower RMSE for outages caused by severe weather than for outages caused by other factors. Since the p-value was greater than the significance level, I failed to reject the null hypothesis. There was not enough statistical evidence to conclude that the model had a higher RMSE for outages caused by severe weather.

## References
Mukherjee, S., Nateghi, R., & Hastak, M. (2018). Data on major power outage events in the continental U.S. *Data in Brief, 19*, 2079-2083. https://www.sciencedirect.com/science/article/pii/S2352340918307182#metrics
