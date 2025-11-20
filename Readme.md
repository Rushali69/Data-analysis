Project Overview

The project uses a dataset containing 200 sales records. Each record includes the following fields:

OrderID

Product

Category

Region

Quantity

UnitPrice

Revenue

Discount

FinalPrice


Using Jupyter Notebook or Google Colab, the analysis includes:

Data loading

Data cleaning

Exploratory data analysis (EDA)

Groupby operations

Data filtering

Data visualization

Summary insights


Dataset

The dataset used in this project is:

sales.csv

This CSV file contains 200+ sales transactions generated for analysis.


---

Technologies Used

Python

Pandas

Matplotlib

Jupyter Notebook / Google Colab



---

Analysis Performed

1. Loading the Dataset

The dataset is loaded using:

df = pd.read_csv("sales.csv")

2. Basic Information

Displaying first five rows

Dataset structure and data types

Statistical summary

Missing value check


3. Revenue and Category Analysis

Total revenue by product

Revenue comparison across regions

Average discount per category


4. Data Filtering

Example filter: revenue greater than 20,000.

5. Visualizations

Bar charts created for:

Revenue by Product

Revenue by Region

Average Discount by Category

How to Run the Project

1. Download the dataset file: sales.csv


2. Open Jupyter Notebook or Google Colab


3. Upload the CSV file


4. Open and run the notebook to generate charts and insights