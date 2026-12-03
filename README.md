# Zomato Data Analysis Project

## Project Overview
This project explores a Zomato restaurant dataset using Python. The exploratory data analysis (EDA) examines restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate cost for two people.

## Objectives
* Inspect the dataset structure and summary statistics.
* Prepare the rating field and column names for analysis.
* Check for missing values and duplicate records.
* Compare restaurant types by customer votes, record count, average rating, and estimated cost.
* Explore ratings against customer votes and online-ordering availability.

## Tools & Libraries
* **Language & Environment:** Python, Jupyter Notebook
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn

## Dataset Overview
The dataset (`zomato_data(1).csv`) contains **148 rows** and **7 columns** examined at the restaurant-record level:

| Field | Description |
| :--- | :--- |
| `Restaurant Name` | Restaurant name |
| `Online_Order` | Online order availability (`Yes` / `No`) |
| `Book_Table` | Table booking availability (`Yes` / `No`) |
| `Rate` | Rating in `x/5` format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two |
| `Listed_In(Type)` | Restaurant category (`Buffet`, `Cafes`, `Dining`, `other`) |

## Data Cleaning & Preparation
1. **Numeric Rating Conversion:** Extracted the numeric score before `/5` in the `Rate` column and converted it from text to `float`.
2. **Column Standardization:** Converted all column names to lowercase and renamed `approx_cost(for two people)` to `approx_cost`.
3. **Data Quality Checks:** Verified that the dataset contains **0 missing values** and **0 duplicate rows**.

## Exploratory Data Analysis (EDA) Questions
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
* **Most Common Category:** `Dining` is the largest category, representing **74.3%** (110 of 148) of all records.
* **Total Votes by Category:** `Dining` received the highest total votes (**20,363**), followed by `other` (**9,367**), `Cafes` (**6,434**), and `Buffet` (**3,028**).
* **Top-Voted Restaurants:** **Empire Restaurant** leads with **4,884** votes, followed by **Meghana Foods** (**4,401** votes). **Onesta** appears twice in the top five records (**2,556** votes each), followed by **Kabab Magic** (**1,720** votes).
* **Table Booking:** Only **8 restaurants (5.4%)** offer table booking, while **140 (94.6%)** do not.
* **Ratings vs. Votes:** Ratings and customer votes show a moderate positive correlation (**r ≈ 0.49**).
* **Ratings Distribution:** Observed ratings range from **2.6 to 4.6**, with a mean of **3.63**, a median of **3.7**, and a mode of **3.8**.
* **Average Rating by Category:** `other` has the highest mean rating (**3.91**), followed by `Buffet` (**3.84**), `Cafes` (**3.77**), and `Dining` (**3.57**).
* **Average Cost for Two:** `Buffet` has the highest mean cost (**671.43**), followed by `other` (**668.75**), `Cafes` (**545.65**), and `Dining` (**357.27**).
* **Online Ordering Impact:** Restaurants offering online ordering have a higher average rating (**3.86**, median **3.9**) than those without online ordering (**3.49**, median **3.4**).
* **Online Ordering Gaps:** `Dining` has the highest count of records without online ordering (**77** `No` vs. **33** `Yes`).

## Conclusion
In this sample of 148 records, `Dining` is the most common restaurant category and accumulates the highest total customer votes, whereas `Buffet` has the highest average approximate cost for two. While the `other` category achieves the highest mean rating, it represents a small number of records. Overall, table booking is rare, and restaurants that support online ordering tend to have higher ratings. *Note: These insights reflect the 148 supplied records and should not be generalized to all Zomato restaurants.*


## Project Previews
![Zomato-EDA-Project-Python](img1.png)
![Zomato-EDA-Project-Python](img2.png)
