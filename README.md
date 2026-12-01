# Zomato-Exploratory-Data-Analysis-Project-using-Python

## Zomato Exploratory Data Analysis (EDA)
## Project Overview
This project explores a Zomato restaurant dataset using Python to analyze restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people. Data analysis and visualization techniques were used to identify patterns and insights across restaurant records.

## Objectives
- Understand the dataset structure and summary statistics.
- Clean and prepare the data for analysis.
- Explore restaurant categories, ratings, votes, and costs.
- Analyze online ordering and table booking availability.
- Identify trends through data visualization.

## Tools & Technologies
- **Python**
- **Jupyter Notebook**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**

## Dataset
The dataset contains **148 restaurant records and 7 columns**:

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
- Converted restaurant ratings from string format (e.g., `4.1/5`) into numeric values.
- Standardized column names to lowercase.
- Renamed the cost column to `approx_cost`.
- Checked for missing values and duplicate records.
- Confirmed that the dataset contained no missing values or fully duplicated rows.

## Exploratory Data Analysis
The project explored the following questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings
- **Dining** accounts for 74.3% of the dataset, making it the most common restaurant category.
- Dining restaurants received the highest total votes, with **20,363 votes**.
- Only **5.4%** of restaurants offer table booking.
- Empire Restaurant received the highest number of votes (4,884), followed by Meghana Foods (4,401).
- Restaurant ratings and customer votes show a moderate positive correlation (**approximately 0.49**).
- The **Other** category has the highest average rating at approximately **3.91**.
- The overall average rating is approximately **3.63**, with 3.8 being the most frequent rating.
- Buffet restaurants have the highest average cost for two, at approximately **671.43**.
- Restaurants offering online ordering have a higher average rating (**3.86**) than those without online ordering (**3.49**).
- Dining restaurants have the highest number of records without online ordering (77).

## Conclusion
The analysis highlights Dining as the dominant restaurant category in the dataset, while Buffet restaurants have the highest average cost for two. The Other category has the highest average rating, although it contains fewer records. Table booking is uncommon, and online-ordering availability is associated with higher average ratings in this sample.

These findings describe the 148 records analyzed and should not be generalized to all Zomato restaurants.

---
**Project Focus:** Data Cleaning | Exploratory Data Analysis | Data Visualization | Python | Data Insights
