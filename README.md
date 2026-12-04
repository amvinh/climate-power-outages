# Severe Weather and Power Outage Duration in the United States
## Introduction
This project analyzes power outage data of major power outages across the United States from 2000 to 2016. An outage is considered a major outage if at least 50,000 customers served in that area are impacted, or the outage caused an unplanned firm load loss of at least 300MW (Mukherjee et al., 2018). This project explores the relationship between outage cause and outage duration, specifically: **Do power outages caused by severe weather last longer on average than outages caused by other factors?** 

One of the main causes of power outages are severe weather events. Climate change is a prominent issue and influences daily life. Extreme weather events such as storms, heavy winds, flooding, and more are becoming more frequent and intense. People heavily rely on electricity in their everyday lives from communications to transportation to infrastructure. It is important to understand the relationship between outage duration and cause to improve electrical infrastructure. This project also aims to create a model that can predict the length of a power outage using information about geographic location, cause, climate region, and time of year. Being able to predict the duration of outages can allow for better preparation for utility companies or emergency responders as well as help people allocate resources more effectively. 

The dataset used in this project was obtained from Purdue University’s Laboratory for Advancing Sustainable Critical Infrastructure. It contains information on geographic location, regional climate, land-use characteristics, electricity consumption patterns, economical characteristics, duration, intensity, date, and more. The dataset has 1,534 rows which correspond to 1,534 power outages, and 57 columns with the information stated previously. However, this project will only use the following columns for data analysis:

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

## Data Cleaning and Exploratory Analysis
### Data Cleaning
The original dataset has 1,534 rows and 57 columns. For neater visualizations and easier analyses, I cleaned the data to customize it to my personal research question. 

First, I converted the orginal Excel file into a CSV file to load the data into a DataFrame defined as `outages`. I skipped the first 7 empty rows and used the sixth row, which held the column names, as the headers for the columns. Then, I removed the unnecessary columns and kept only the columns listed above.

After, I combined the date and time columns, `OUTAGE.START.DATE` and `OUTAGE.START.TIME` into one column: `OUTAGE.START` that contained one timestamp. I did the same for the `OUTAGE.RESTORATION.DATE` and `OUTAGE.RESTORATION.TIME` columns, combining into the column: `OUTAGE.RESTORATION`. The original date and time columns for both the start and restoration were then removed.

Next, I created two new columns in the DataFrame: `SEVERE.WEATHER` and `DURATION.HOURS`. The first column is a Boolean column which identifies if the outage was caused by severe weather (True) or caused by another factor (False). The second column converts the outage duration from minutes to hours for easier interpretation.

Then, I removed rows with missing, zero, or negative outage durations as they cannot be used to compare positive outage durations and may skew some of the future calculations. Lastly, I also removed any duplicated rows. The resulting DataFrame contains 1,398 rows, and the first few rows displayed below:

|   YEAR |   MONTH | U.S._STATE   | CLIMATE.REGION     | CAUSE.CATEGORY     |   OUTAGE.DURATION | OUTAGE.START        | OUTAGE.RESTORATION   | SEVERE.WEATHER   |   DURATION.HOURS |
|-------:|--------:|:-------------|:-------------------|:-------------------|------------------:|:--------------------|:---------------------|:-----------------|-----------------:|
|   2011 |       7 | Minnesota    | East North Central | severe weather     |              3060 | 2011-07-01 17:00:00 | 2011-07-03 20:00:00  | True             |       51         |
|   2014 |       5 | Minnesota    | East North Central | intentional attack |                 1 | 2014-05-11 18:38:00 | 2014-05-11 18:39:00  | False            |        0.0166667 |
|   2010 |      10 | Minnesota    | East North Central | severe weather     |              3000 | 2010-10-26 20:00:00 | 2010-10-28 22:00:00  | True             |       50         |
|   2012 |       6 | Minnesota    | East North Central | severe weather     |              2550 | 2012-06-19 04:30:00 | 2012-06-20 23:00:00  | True             |       42.5       |
|   2015 |       7 | Minnesota    | East North Central | severe weather     |              1740 | 2015-07-18 02:00:00 | 2015-07-19 07:00:00  | True             |       29         |

## Univariate Analysis
This univariate plot shows the distribution of power outage durations. I log-transformed the outage duration data since the data was heavily skewed right. The distribution is easier to visualize with a log scale, allowing viewers to better observe the large range of durations. Most outages had log values between 2 and 4 with a smaller peak at 0, indicating a large number of outages lasted only around a few minutes.
<div style="width: 100%; overflow: hidden; text-align: center;">
  <iframe src="/climate-power-outages/duration_distribution.html"
    width="1200" height="550"
    style="border: none; width: 1200px; max-width: none; position: relative; left: 50%; transform: translateX(-50%);">
  </iframe>
</div>

## Bivariate Analysis
The first bivariate plot shows a line graph of outage duration each year for both severe-weather outages and outages caused by other factors. Overtime, the outage durations have decreased for both cause groups. This graph displays how outage duration has changed over time and the trends for both cause groups.
<div style="width: 100%; overflow: hidden; text-align: center;">
  <iframe src="/climate-power-outages/average_duration_by_year.html"
    width="1200" height="550"
    style="border: none; width: 1200px; max-width: none; position: relative; left: 50%; transform: translateX(-50%);">
  </iframe>
</div>

The second bar chart compares the average duration of power outages caused by severe weather and outages caused by other factors. This is most relevant to the research question, to determine if the larger average for severe-weather outages is significantly greater than for outages caused by other factors.
<div style="width: 100%; overflow: hidden; text-align: center;">
  <iframe src="/climate-power-outages/average_duration_by_cause.html"
    width="1200" height="550"
    style="border: none; width: 1200px; max-width: none; position: relative; left: 50%; transform: translateX(-50%);">
  </iframe>
</div>

## Interesting Aggregates
To further explore the relationship between outage cause and duration, I grouped outages into cause groups and calculated the mean and median duration, as well as the number of outages in each group. This table helps compare the typical outage duration by cause.

| SEVERE.WEATHER | Mean (minutes) | Median (minutes) | Count |
|---|---:|---:|---:|
| False | 1499.85 | 195 | 657 |
| True | 3899.71 | 2464 | 741 |
